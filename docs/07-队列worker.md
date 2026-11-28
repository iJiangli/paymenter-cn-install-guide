# 第 7 章 队列 worker（最重要的一章）

> ⚠️ **不装 worker，用户付了钱服务不会开通。** 这是 Paymenter 部署里最常见的「隐性故障」——站点看起来一切正常，但每到真实下单就卡住。官方 README 没强调这一点，很多教程也漏了。

## 7.1 先搞清：为什么需要 worker

Paymenter 把「开通 / 挂起 / 续费 / 终止」这些**耗时且需要调用外部 API** 的动作全部丢进队列异步执行。

原因是：开通一台 VPS 可能要几十秒（调 PVE API、等 IP 分配、写配置），不能在用户结账的 HTTP 请求里同步等——否则浏览器超时。

### Paymenter 核心自带的 5 个 Job

全部在 `app/Jobs/Server/`，全部 `implements ShouldQueue`：

| Job | 触发时机 | 代码位置 |
|---|---|---|
| `CreateJob` | 结账下单 | `app/Livewire/Cart.php:237` |
| `CreateJob` / `UnsuspendJob` | 续费 | `app/Services/Service/RenewServiceService.php:20,22` |
| `UpgradeJob` | 升级套餐 | `app/Services/ServiceUpgrade/ServiceUpgradeService.php:79` |
| `TerminateJob` | 用户取消 | `app/Listeners/CancellationCreatedListener.php:19` |
| `SuspendJob` | 逾期挂起 | `app/Console/Commands/CronJob.php:174` |
| `TerminateJob` | 逾期终止 | `app/Console/Commands/CronJob.php:186` |

每个 Job 都有 `public $timeout = 120; public $tries = 1;`。

### 官方默认就是用队列

`.env.example:30` 官方示例本身就写：

```ini
QUEUE_CONNECTION=redis
```

**这不是我们配错了，是 Paymenter 出包时就假设你会跑 worker。**

### 不装 worker 会发生什么

| 场景 | 表象 |
|---|---|
| 用户下单付款 | 订单状态「已完成」，但服务状态一直「待处理」，永不开通 |
| 用户续费 | 付款成功，到期日不更新 |
| 服务逾期 | 计划任务把服务标成 `suspended`，但没真正调 API 停机 |
| 页面上 | **完全没有报错**。这是最难发现的 |

> 💡 队列任务堆积在 Redis 里，不消费不会报错，也不会自动清理。等你想起来的时候，里面已经躺了几百个待开通的订单。

## 7.2 本教程的方案：用 supervisor 在 PHP 容器内常驻

1Panel 的 PHP 运行环境**本身就是用 supervisor 管进程的**（容器 PID 1 = supervisord）。所以不需要新建容器，**加一个 supervisor 配置即可**。

### 好处

- 不加新容器，不占额外资源
- 跟着 PHP 容器一起启停
- supervisor 自带崩溃自动重启

### 前置检查（4 项，一定要做）

```bash
# ① 容器内 www-data 的 UID 与宿主文件属主是否一致
docker exec php83-paymenter id www-data
stat -c '%u:%g' /opt/1panel/www/sites/billing.example.com/index/storage

# ② 容器内 storage 与 bootstrap/cache 可写
docker exec -u www-data php83-paymenter sh -c 'touch /www/sites/billing.example.com/index/storage/logs/.t && echo WRITABLE && rm -f /www/sites/billing.example.com/index/storage/logs/.t'

# ③ supervisor 配置目录（在宿主上，会被挂载进容器）
ls -la /opt/1panel/runtime/php/php83-paymenter/supervisor/supervisor.d/

# ④ supervisorctl 可用
docker exec php83-paymenter supervisorctl status
```

期望：

```
① uid=1000(www-data) gid=1000(www-data)
   1000:1000
② WRITABLE
③ php-fpm.ini（只有这一个）
④ php-fpm:php-fpm_00  RUNNING  pid 7, ...
```

**如果 ② 失败**（`Permission denied`），先修属主：

```bash
chown -R 1000:1000 /opt/1panel/www/sites/billing.example.com/index/storage
chown -R 1000:1000 /opt/1panel/www/sites/billing.example.com/index/bootstrap/cache
```

> 🔴 **这个前置非常关键**。如果 `storage/logs/` 属主是 root，worker 一启动就 FATAL：
> ```
> The stream or file ".../storage/logs/laravel-xxxx.log" could not be opened
> in append mode: Failed to open stream: Permission denied
> ```
> 而且这个报错**只在 worker 日志里**，网页上看不出来。

## 7.3 写 supervisor 配置

```bash
D=/opt/1panel/runtime/php/php83-paymenter/supervisor/supervisor.d
cat > $D/queue-worker.ini <<'INI'
[program:queue-worker]
command=php /www/sites/billing.example.com/index/artisan queue:work redis --queue=default --sleep=3 --tries=1 --timeout=120 --max-time=3600
process_name=%(program_name)s_%(process_num)02d
user=www-data
numprocs=1
autostart=true
autorestart=true
startsecs=5
startretries=3
stopasgroup=true
killasgroup=true
redirect_stderr=true
stdout_logfile=/var/log/supervisor/queue-worker.log
stdout_logfile_maxbytes=0
INI
chmod 644 $D/queue-worker.ini
```

### 逐项解释

| 配置 | 值 | 为什么 |
|---|---|---|
| `command` | `php .../artisan queue:work redis --queue=default --sleep=3 --tries=1 --timeout=120 --max-time=3600` | 处理 redis 队列的 default 队列；空闲 3 秒轮询；失败不重试（`tries=1`，避免重复开通）；单个任务最多 120 秒；**worker 进程活 1 小时后正常退出，让 supervisor 拉新的**（防内存泄漏） |
| `user` | `www-data` | 与 PHP-FPM 同用户，权限一致 |
| `autostart` | `true` | 容器启动就拉起 |
| `autorestart` | `true` | 崩溃自动重启 |
| `startsecs` | `5` | 跑满 5 秒才算启动成功（避免「启动即崩溃」被判为成功） |
| `startretries` | `3` | 连续失败 3 次才标 FATAL |
| `stopasgroup` / `killasgroup` | `true` | 停止时连子进程一起收，避免残留 |
| `stdout_logfile` | `/var/log/supervisor/queue-worker.log` | 日志落在容器的 `/var/log/supervisor/`（已挂载到宿主 `/opt/1panel/runtime/php/php83-paymenter/supervisor/log/`） |
| `stdout_logfile_maxbytes` | `0` | 不轮转（避免日志被截断丢信息；生产可改 `10MB`） |

### 关于 `--max-time=3600`

Laravel 的 `queue:work` 常驻进程会逐渐累积内存。用 `--max-time` 让 worker **每小时自动退出一次**，supervisor 立刻拉新的，实现「滚动重启」。

这是生产环境的标准做法，比依赖 `--memory` 更可靠。

## 7.4 加载并启动

```bash
docker exec php83-paymenter supervisorctl reread
docker exec php83-paymenter supervisorctl update
sleep 5
docker exec php83-paymenter supervisorctl status
```

期望：

```
php-fpm:php-fpm_00               RUNNING   pid 7, uptime 1 day, 19:34:44
queue-worker:queue-worker_00     RUNNING   pid 19737, uptime 0:00:45
```

> 💡 **`reread` 只重新读配置文件**（提示 `queue-worker: available`），**`update` 才真正添加进 supervisor 管理**（提示 `queue-worker: added process group`）。两步都要。

### 如果显示 `STARTING` 然后转 `FATAL`

看日志：

```bash
docker exec php83-paymenter cat /var/log/supervisor/queue-worker.log
```

常见原因：

| 日志内容 | 原因 | 解法 |
|---|---|---|
| `could not be opened in append mode: Permission denied` | `storage/logs` 属主不对 | `chown -R 1000:1000 storage` |
| `Could not open input file: artisan` | 路径写错 | 检查 `command` 里的完整路径 |
| `SQLSTATE...Connection refused` | 数据库连不上 | 检查 `.env` 的 DB 配置 |
| `NOAUTH Authentication required` | Redis 密码没配 | 检查 `.env` 的 `REDIS_PASSWORD` |

## 7.5 端到端验证（关键，别跳过）

「supervisor 显示 RUNNING」不等于「真的能消费任务」。必须实测。

### 造一个真实 Job 测

```bash
cd /opt/1panel/www/sites/billing.example.com/index

cat > app/Jobs/QueueSmokeTest.php <<'PHP'
<?php
namespace App\Jobs;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;

class QueueSmokeTest implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public $timeout = 60;
    public $tries = 1;

    public function __construct(public string $marker = 'smoke') {}

    public function handle(): void
    {
        @file_put_contents('/tmp/queue_ok.txt', 'MARKER=' . $this->marker . ' AT=' . date('c') . ' PID=' . getmypid() . "\n");
    }
}
PHP

chown 1000:1000 app/Jobs/QueueSmokeTest.php
docker exec -w /www/sites/billing.example.com/index php83-paymenter php -l app/Jobs/QueueSmokeTest.php
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan optimize:clear
```

> ⚠️ **为什么不用闭包 `dispatch(function(){...})` 测试？**
>
> 在 `artisan tinker --execute` 里 dispatch 闭包会报：
> ```
> file_get_contents(eval()'d code): Failed to open stream
> ```
> 因为闭包来自 eval 上下文，`laravel/serializable-closure` 无法反射它的源码文件。**必须用真实 Job 类测。**

派发：

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan tinker --execute='
App\Jobs\QueueSmokeTest::dispatch("e2e-".date("His"));
echo "dispatched\n";
'
```

等 10 秒，检查执行结果：

```bash
docker exec php83-paymenter cat /tmp/queue_ok.txt
```

期望：

```
MARKER=e2e-192650 AT=2026-11-28T19:26:50+08:00 PID=20038
```

看 worker 日志：

```bash
docker exec php83-paymenter cat /var/log/supervisor/queue-worker.log | tail -5
```

期望：

```
2026-11-28 19:26:50 App\Jobs\QueueSmokeTest ........................ RUNNING
2026-11-28 19:26:50 App\Jobs\QueueSmokeTest .................... 3.78ms DONE
```

检查队列归零、无失败：

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan tinker --execute='
echo "q=".app("redis")->connection("default")->command("LLEN",["queues:default"])."\n";
echo "failed=".DB::table("failed_jobs")->count()."\n";
'
```

期望 `q=0`、`failed=0`。

### 清理测试代码

```bash
rm -f /opt/1panel/www/sites/billing.example.com/index/app/Jobs/QueueSmokeTest.php
docker exec php83-paymenter rm -f /tmp/queue_ok.txt
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan optimize:clear
```

## 7.6 retry_after 必须大于 timeout

Laravel 有个硬要求：**`retry_after` 必须大于 Job 的 `timeout`**。

不然会出现「任务还在跑，但队列以为它死了，又派了一个新的」→ **同一个服务被开通两次**。

本站默认：

| 配置 | 值 | 来源 |
|---|---|---|
| Job `$timeout` | `120` | `app/Jobs/Server/CreateJob.php` |
| `queue.connections.redis.retry_after` | **90** | `config/queue.php` 的 `env('REDIS_QUEUE_RETRY_AFTER', 90)` |

**90 < 120，有风险。** 改成 180：

```bash
cd /opt/1panel/www/sites/billing.example.com/index
grep -q '^REDIS_QUEUE_RETRY_AFTER=' .env || echo 'REDIS_QUEUE_RETRY_AFTER=180' >> .env
```

> ⚠️ **追加 `.env` 要注意文件末尾有没有换行**。如果 `.env` 最后一行没有换行符，`echo >>` 会拼成 `REDIS_PORT=6379REDIS_QUEUE_RETRY_AFTER=180`，导致：
> ```
> Redis::connect(): Argument #2 ($port) must be of type int, string given
> ```
> worker 直接 FATAL。
>
> **安全写法**：
> ```bash
> printf '\nREDIS_QUEUE_RETRY_AFTER=180\n' >> .env
> ```
> 或者在文件管理器里手工加一行。

改完确认：

```bash
tail -5 .env
```

然后重启 worker 让它读到新配置：

```bash
docker exec php83-paymenter supervisorctl restart queue-worker:*
```

验证配置生效：

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan tinker --execute='echo config("queue.connections.redis.retry_after");'
```

应输出 `180`。

## 7.7 崩溃自愈验证

```bash
# 记下当前 pid
docker exec php83-paymenter supervisorctl status queue-worker:*

# kill 掉
PID=$(docker exec php83-paymenter supervisorctl status queue-worker:* | sed 's/.*pid \([0-9]*\).*/\1/')
docker exec php83-paymenter sh -c "kill -9 $PID"
sleep 12

# 看是否自动拉起（pid 变了）
docker exec php83-paymenter supervisorctl status queue-worker:*
```

期望：`pid` 从 `20346` 变成 `20412` 之类，状态 `RUNNING`。

> 💡 **容器里没有 `ps` 和 `pgrep`**（精简镜像）。用 `supervisorctl status` 拿 pid，别用 `pgrep`。

## 7.8 持久性验证（最重要）

```bash
# 重启整个容器
docker restart php83-paymenter

# 等 20 秒
sleep 20

# worker 应该自动回来了
docker exec php83-paymenter supervisorctl status
```

期望：

```
php-fpm:php-fpm_00               RUNNING   pid 7, uptime 0:00:19
queue-worker:queue-worker_00     RUNNING   pid 8, uptime 0:00:19
```

**两个都在 RUNNING** → 持久化成功。以后服务器重启、容器重建，worker 都会自动起来。

## 7.9 其他部署方式（如果你想用独立容器）

| 方式 | 优点 | 缺点 |
|---|---|---|
| **supervisor 在 PHP 容器内**（本教程） | 简单、零额外资源、随容器启停 | 与 PHP-FPM 共享资源 |
| 独立 worker 容器 | 隔离、可独立扩缩 | 要多维护一个容器，要处理挂载 |
| Laravel Horizon | 有 Web 管理界面、指标 | 多装一个包，配置复杂 |

如果你要多 worker，改 `numprocs`：

```ini
numprocs=4
```

supervisor 会起 `queue-worker_00` ~ `queue-worker_03` 四个进程。

> ⚠️ **多 worker 时务必确认 Job 幂等**，否则可能重复开通。

## 7.10 本章验收

```bash
echo "=== supervisor 状态 ==="
docker exec php83-paymenter supervisorctl status
echo
echo "=== worker 配置 ==="
cat /opt/1panel/runtime/php/php83-paymenter/supervisor/supervisor.d/queue-worker.ini
echo
echo "=== 队列 / 失败 / retry_after ==="
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan tinker --execute='
echo "q=".app("redis")->connection("default")->command("LLEN",["queues:default"])."\n";
echo "failed=".DB::table("failed_jobs")->count()."\n";
echo "retry_after=".config("queue.connections.redis.retry_after")."\n";
'
echo
echo "=== worker 最近日志 ==="
docker exec php83-paymenter tail -5 /var/log/supervisor/queue-worker.log 2>/dev/null || echo "(空 = 正常空转)"
```

期望：

- supervisor 有 `queue-worker:queue-worker_00 RUNNING`
- 配置里 `command` 带 `queue:work redis`
- `q=0`、`failed=0`、`retry_after=180`
- 日志无 Permission denied

---

## 本章踩坑速记

| 现象 | 原因 | 解法 |
|---|---|---|
| worker 一启动就 FATAL | `storage/logs` 属主不对 | `chown -R 1000:1000 storage` |
| `Redis::connect(): Argument #2 must be int, string given` | `.env` 两行拼一起了 | 修 `.env`，检查换行 |
| 闭包 dispatch 报 `Failed to open stream` | eval 上下文无法序列化 | 用真实 Job 类测 |
| supervisor 显示 RUNNING 但不消费 | `reread` 了没 `update` | 两步都做 |
| 同一服务被开通两次 | `retry_after` < `timeout` | 设 180 |
| 容器里没有 `ps` / `pgrep` | 精简镜像 | 用 `supervisorctl status` |
| `queue:clear` 提示 cancelled | 命令要确认 | 用 `queue:flush` 清 failed |

---

← 上一章：[06 计划任务](06-计划任务.md) ｜ 下一章：[08 验收清单](08-验收清单.md) →
