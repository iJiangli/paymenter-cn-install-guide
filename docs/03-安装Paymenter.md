# 第 3 章 安装 Paymenter

这一章把程序文件放上去、配好 `.env`、跑迁移、建管理员账号。

## 3.1 下载核心包

先在面板终端里进入站点根目录：

```bash
cd /opt/1panel/www/sites/billing.example.com/index
```

下载官方最新版（v1.5.9）：

```bash
curl -L -o paymenter.tar.gz https://github.com/Paymenter/Paymenter/releases/latest/download/paymenter.tar.gz
ls -lh paymenter.tar.gz
```

> 💡 如果你的网络访问 GitHub 慢，可以先用浏览器下载，再用 1Panel 的「文件管理」上传到该目录。

解压：

```bash
tar -xzf paymenter.tar.gz
ls -la | head -20
```

应该看到 `artisan`、`app`、`config`、`public`、`vendor` 等目录。

> ⚠️ **解压后确认 `vendor/` 目录存在**。官方 release 包已经带 vendor，如果没带，需要 `composer install`（见 3.6）。

## 3.2 配 `.env`

```bash
cp .env.example .env
```

编辑（用 1Panel 文件管理器直接改更方便）：

1Panel 左侧 → **文件** → 导航到站点根 → 点 `.env` → 编辑。

关键项逐个填：

```ini
APP_NAME="Paymenter"
APP_ENV=production
APP_KEY=
APP_DEBUG=false
APP_TIMEZONE=UTC
APP_URL=https://billing.example.com

APP_LOCALE=en
APP_FALLBACK_LOCALE=en

LOG_CHANNEL=stack
LOG_LEVEL=error

DB_CONNECTION=mysql
DB_HOST=1Panel-mysql-xxxx        # ← 你的 MySQL 容器名
DB_PORT=3306
DB_DATABASE=paymenter
DB_USERNAME=paymenter
DB_PASSWORD=你设的数据库密码

SESSION_DRIVER=redis
SESSION_LIFETIME=120

BROADCAST_CONNECTION=log
FILESYSTEM_DISK=local
QUEUE_CONNECTION=redis            # ← 别改，第 7 章要用

CACHE_STORE=redis

REDIS_CLIENT=phpredis
REDIS_HOST=1Panel-redis-xxxx      # ← 你的 Redis 容器名
REDIS_PASSWORD=你设的redis密码
REDIS_PORT=6379
```

### 几个一定要说清的点

**① `DB_HOST` / `REDIS_HOST` 填容器名，不是 127.0.0.1**

因为 PHP 跑在容器里，`127.0.0.1` 指的是 PHP 容器自己，不是宿主机。容器名在同网络下能互相解析。

查真实容器名：

```bash
docker ps --format '{{.Names}}'
```

**② `APP_URL` 必须是带协议的完整域名**

写成 `http://IP`（没有端口、没有域名）会让后面 PVE 模块自检失败、邮件链接错误、Livewire 端点错。

**③ `APP_KEY` 先留空，下一步生成**

**④ `APP_DEBUG=false`**

生产环境必须 false。设 true 会把堆栈和 `.env` 内容暴露给访客。

## 3.3 生成 APP_KEY

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan key:generate
```

输出 `INFO  Application key set successfully.`

> ⚠️ **必须带 `-w` 参数**（`-w` = workdir，容器内的工作目录）。
>
> 不带会报：
> ```
> Could not open input file: artisan
> ```
>
> 这是新手第一个必踩的坑：`docker exec` 默认工作目录是 `/www`，不是你的站点目录。

### 记下这个路径模板

后面所有 artisan 命令都是这个形状：

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan <命令>
```

注意 `/www/sites/...` 是**容器内路径**（宿主 `/opt/1panel/www` 挂载到容器 `/www`）。

## 3.4 跑数据库迁移

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan migrate --force
```

会看到一长串迁移逐条执行：

```
INFO  Running migrations.

0001_01_01_000000_create_users_table ..................... 45ms DONE
0001_01_01_000001_create_cache_table ..................... 12ms DONE
...
2025_12_17_125349_add_label_to_services .................. 18ms DONE
```

> ⚠️ **如果中途 OOM 或超时**（2G 内存机器常见），分两步：
> ```bash
> docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan migrate --force --step
> ```
> `--step` 每条单独事务，失败不整体回滚，可以反复重试。

### 验证迁移全跑完

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan migrate:status | tail -5
```

最后几行都应是 `Ran`。

## 3.5 灌初始数据

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan db:seed --force
```

这会创建：

- 默认角色（admin / client）
- 默认设置项（`settings` 表）
- 默认货币（USD）
- 默认支付网关占位

> ⚠️ **不要用 `migrate:fresh`**。它会 `DROP` 所有表重建。只有在「我确定这台机器上的数据全不要了」时才用。

如果 `db:seed` 报 `Class "CustomPropertySeeder" not found` 之类，说明官方包的 seeder 清单与版本不匹配，可以只跑基础 seeder：

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan db:seed --class=DatabaseSeeder --force
```

## 3.6 如果 vendor 缺失

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter composer install --no-dev --optimize-autoloader
```

> ⚠️ 容器里可能没有 composer。1Panel 的 PHP 镜像通常自带 `/usr/local/bin/composer`，先确认：
> ```bash
> docker exec php83-paymenter which composer
> ```
> 没有的话，用官方 release 包（自带 vendor），别自己 composer install。

## 3.7 设置目录属主（关键）

PHP 容器里跑的是 `www-data`，它的 UID 通常是 **1000**。宿主机上的文件必须让 UID 1000 能写。

```bash
cd /opt/1panel/www/sites/billing.example.com/index

# 确认容器内 www-data 的 UID
docker exec php83-paymenter id www-data

# 改属主
chown -R 1000:1000 storage bootstrap/cache
chmod -R u+rwX storage bootstrap/cache
```

> ⚠️ **不改属主的后果**：
> - 网站白屏 / 500
> - 日志报 `The stream or file ".../storage/logs/laravel-xxxx.log" could not be opened in append mode: Failed to open stream: Permission denied`
> - 队列 worker 启动就 FATAL
>
> 这个错误**极常见**，尤其是你用了 root 跑过某些命令后（root 创建的文件属主是 root，www-data 反而写不了）。

### 全量检查

```bash
ls -ld storage storage/logs bootstrap/cache
```

应该是 `drwxr-xr-x 1000 1000`。

如果 `storage/logs/laravel-*.log` 属主是 root，单独改：

```bash
chown -R 1000:1000 storage/logs
```

## 3.8 建管理员账号

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan app:user:create 名 姓 邮箱 密码 角色ID
```

**参数顺序记牢**：

| 位置 | 含义 | 示例 |
|---|---|---|
| 1 | first_name | `IDC` |
| 2 | last_name | `Homes` |
| 3 | email | `admin@example.com` |
| 4 | password | `YourPassword123` |
| 5 | role（**必须是整数 ID**） | `1` |

实测命令：

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter \
  php artisan app:user:create IDC Homes admin@example.com 'YourPassword123' 1
```

### ⚠️ 角色参数必须是数字

`roles` 表初始只有一行 `1 = admin`。传字符串 `admin` 会报错并整体回滚（因为 `role_id` 是整数列）。

先确认角色 ID：

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan tinker --execute='foreach(App\Models\Role::all() as $r){echo $r->id." => ".$r->name."\n";}'
```

### 验证

```bash
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan tinker --execute='echo App\Models\User::count();'
```

应输出 `1`。

## 3.9 首次访问

```bash
curl -sk -o /dev/null -w 'HOME=%{http_code}\n' https://billing.example.com/
curl -sk -o /dev/null -w 'LOGIN=%{http_code}\n' https://billing.example.com/login
curl -sk -o /dev/null -w 'ADMIN=%{http_code}\n' https://billing.example.com/admin
```

期望：

- `HOME=200`
- `LOGIN=200`
- `ADMIN=302`（未登录跳登录页，**正常**）

浏览器打开 `https://billing.example.com/`，应该看到 Paymenter 默认首页（还是英文、默认蓝色主题——主题和汉化在第 5 章装）。

登录：`https://billing.example.com/login`，用刚建的管理员账号。

> ⚠️ **后台地址不是 `/admin/login`**。Paymenter 的后台登录复用前台 `/login`，`/admin/login` 会返回 404。登录后再访问 `/admin` 才进后台。

## 3.10 本章验收

```bash
cd /opt/1panel/www/sites/billing.example.com/index
echo "=== 迁移状态 ==="
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan migrate:status | tail -3
echo
echo "=== 用户数 ==="
docker exec -w /www/sites/billing.example.com/index php83-paymenter php artisan tinker --execute='echo "users=".App\Models\User::count()."\n"; echo "settings=".DB::table("settings")->count()."\n";'
echo
echo "=== 属主 ==="
ls -ld storage bootstrap/cache
echo
echo "=== 页面 ==="
curl -sk -o /dev/null -w 'HOME=%{http_code} ' https://billing.example.com/
curl -sk -o /dev/null -w 'LOGIN=%{http_code} ' https://billing.example.com/login
curl -sk -o /dev/null -w 'ADMIN=%{http_code}\n' https://billing.example.com/admin
```

期望：迁移全 `Ran`、`users=1`、`settings` 有几十行、属主 `1000 1000`、`HOME=200 LOGIN=200 ADMIN=302`。

---

## 本章踩坑速记

| 现象 | 原因 | 解法 |
|---|---|---|
| `Could not open input file: artisan` | `docker exec` 少了 `-w` | 加 `-w /www/sites/<站点>/index` |
| `SQLSTATE[HY000] [2002] Connection refused` | `DB_HOST` 写了 `127.0.0.1` | 改容器名 |
| `Access denied for user` | 数据库密码错 / 用户没建 | 1Panel「数据库」页核对 |
| 白屏 + 日志 Permission denied | `storage` 属主不对 | `chown -R 1000:1000 storage bootstrap/cache` |
| `app:user:create` 报错回滚 | 角色参数写了 `admin` | 用数字 `1` |
| `/admin` 404 | 后台地址错 | 先 `/login` 登录，再访问 `/admin` |
| `migrate` 中途 Killed | 内存不足 | 加 swap，或 `--step` 分步跑 |
| 页面 500 且 `APP_DEBUG=false` 看不到详情 | 生产模式 | 临时设 `APP_DEBUG=true` 看报错，修完改回 |

---

← 上一章：[02 建站与域名](02-建站与域名.md) ｜ 下一章：[04 伪静态与 HTTPS](04-伪静态与HTTPS.md) →
