# 附录 B 命令速查

另见主文档。本文件为命令行速查卡。

## 变量约定（1Panel）

```bash
SITE=/opt/1panel/www/sites/billing.example.com/index    # 站点根（宿主路径）
CSITE=/www/sites/billing.example.com/index              # 站点根（容器内路径）
PHP=php83-paymenter
DB=1Panel-mysql-xxxx
DBPASS='你的数据库密码'
DOMAIN=billing.example.com
```

宝塔：`SITE=/www/wwwroot/billing.example.com`，`CSITE=$SITE`，不用 `docker exec`。

---

## artisan

| 目的 | 命令（1Panel） |
|---|---|
| 生成 APP_KEY | `docker exec -w $CSITE $PHP php artisan key:generate` |
| 迁移 | `docker exec -w $CSITE $PHP php artisan migrate --force` |
| 分步迁移 | `docker exec -w $CSITE $PHP php artisan migrate --force --step` |
| 迁移状态 | `docker exec -w $CSITE $PHP php artisan migrate:status` |
| 灌数据 | `docker exec -w $CSITE $PHP php artisan db:seed --force` |
| 建管理员 | `docker exec -w $CSITE $PHP php artisan app:user:create 名 姓 邮箱 '密码' 1` |
| 清全部缓存 | `docker exec -w $CSITE $PHP php artisan optimize:clear` |
| 编译 view | `docker exec -w $CSITE $PHP php artisan view:cache` |
| 调度表 | `docker exec -w $CSITE $PHP php artisan schedule:list` |
| 手动调度 | `docker exec -w $CSITE $PHP php artisan schedule:run` |
| 前台跑一条队列 | `docker exec -u www-data -w $CSITE $PHP php artisan queue:work --once` |
| 失败任务 | `docker exec -w $CSITE $PHP php artisan queue:failed` |
| 清失败任务 | `docker exec -w $CSITE $PHP php artisan queue:flush` |
| 重试失败 | `docker exec -w $CSITE $PHP php artisan queue:retry all` |
| 路由表 | `docker exec -w $CSITE $PHP php artisan route:list` |
| tinker 单行 | `docker exec -w $CSITE $PHP php artisan tinker --execute='echo App\Models\User::count();'` |
| 语法检查 | `docker exec -w $CSITE $PHP php -l path/to/file.php` |
| 全量语法检查 | `docker exec -w $CSITE $PHP sh -c 'for f in $(find lang -name "*.php"); do php -l "$f" >/dev/null 2>&1 \|\| echo "ERR $f"; done; echo DONE'` |

---

## 数据库

```bash
docker exec -i $DB mysql -upaymenter -p$(grep DB_PASSWORD $SITE/.env | cut -d= -f2) paymenter -e "SQL"
```

| 目的 | SQL |
|---|---|
| 看主题/语言 | `select \`key\`,left(value,80) from settings where \`key\` in ('theme','app_language','allowed_languages');` |
| 改主题 | `update settings set value='idchomes' where \`key\`='theme';` |
| 改语言 | `update settings set value='zh' where \`key\`='app_language';` |
| 看扩展 | `select id,name,extension,type,enabled,deleted_at from extensions;` |
| **修软删除扩展** | `update extensions set deleted_at=NULL where extension='Proxmox';` |
| 用户 | `select id,email,role_id from users;` |
| 角色 | `select id,name from roles;` |
| 订单数 | `select count(*) from orders;` |
| 服务数 | `select count(*) from services;` |
| 失败队列 | `select count(*) from failed_jobs;` |
| 模块表 | `show tables like 'idcpve%';` |

> ⚠️ `key` 是保留字，必须用反引号；外层双引号时反引号要转义成 `` \` ``。

---

## 队列

```bash
# 一次看全
docker exec -w $CSITE $PHP php artisan tinker --execute='
echo "q=".app("redis")->connection("default")->command("LLEN",["queues:default"]).
     " failed=".DB::table("failed_jobs")->count().
     " retry_after=".config("queue.connections.redis.retry_after");'

# Redis 直接看
docker exec 1Panel-redis-xxxx redis-cli -a '密码' --no-auth-warning keys '*queue*'
```

---

## supervisor（1Panel）

```bash
docker exec $PHP supervisorctl status
docker exec $PHP supervisorctl reread              # 改 ini 后第一步
docker exec $PHP supervisorctl update              # 第二步，真正应用
docker exec $PHP supervisorctl restart queue-worker:*
docker exec $PHP supervisorctl start queue-worker:*
docker exec $PHP supervisorctl stop queue-worker:*
docker exec $PHP tail -50 /var/log/supervisor/queue-worker.log

ls -la /opt/1panel/runtime/php/$PHP/supervisor/supervisor.d/
```

---

## 权限

```bash
docker exec $PHP id www-data                       # 确认 uid=1000

chown -R 1000:1000 $SITE/storage $SITE/bootstrap/cache
chmod -R u+rwX $SITE/storage $SITE/bootstrap/cache

# 装完主题/汉化后全量修
chown -R 1000:1000 $SITE/themes $SITE/lang $SITE/public $SITE/storage $SITE/bootstrap/cache

# 验证容器内可写
docker exec -u www-data $PHP sh -c "touch $CSITE/storage/logs/.t && echo WRITABLE && rm -f $CSITE/storage/logs/.t"
```

---

## 诊断 curl

```bash
# 状态码 + 真实大小
curl -sk -o /dev/null -w '%{http_code} %{size_download}\n' https://$DOMAIN/

# 关键页
for u in / /login /register /cart /admin; do
  printf '%-10s ' "$u"; curl -sk -o /dev/null -w '%{http_code}\n' "https://$DOMAIN$u"
done

# 证书
echo | openssl s_client -servername $DOMAIN -connect $DOMAIN:443 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# 主题资源
curl -sk https://$DOMAIN/ | grep -oE '[a-z]+/assets/app-[A-Za-z0-9]+\.(css|js)' | sort -u

# 裸露翻译键（应无输出）
curl -sk https://$DOMAIN/ | grep -oE '(filament-panels::|paymenter::|idcadmin::)[a-zA-Z0-9_.-]+' | sort -u

# html lang
curl -sk https://$DOMAIN/ | grep -oE '<html lang="[^"]*"'
```

---

## 1Panel sqlite（只读）

```bash
python3 -c "
import sqlite3
c=sqlite3.connect('file:/opt/1panel/db/agent.db?mode=ro',uri=True)
for r in c.execute('select id,name,spec,command,container_name,user,status from cronjobs'): print(r)
"

python3 -c "
import sqlite3
c=sqlite3.connect('file:/opt/1panel/db/agent.db?mode=ro',uri=True)
for r in c.execute('select id,start_time,status,substr(message,1,100) from job_records order by id desc limit 10'): print(r)
"
```

| 库 | 内容 |
|---|---|
| `core.db` | settings / groups / commands / api_keys |
| `agent.db` | 容器 / 网站 / **cronjobs** / job_records / databases / runtimes |
| `task.db` | tasks |
| `xpack.db` | nodes / licenses |

---

## 日志位置

| 日志 | 位置 |
|---|---|
| Laravel | `$SITE/storage/logs/laravel-YYYY-MM-DD.log` |
| nginx access | `/opt/1panel/www/sites/<域名>/log/access.log` |
| nginx error | `/opt/1panel/www/sites/<域名>/log/error.log` |
| PHP-FPM | 容器内 `/var/log/php/fpm.error.log` |
| **queue worker** | 容器内 `/var/log/supervisor/queue-worker.log` |
| supervisord | 容器内 `/var/log/supervisord.log` |
| 宝塔站点 | `/www/wwwlogs/<域名>.log` |
| 宝塔 PHP | `/www/server/php/83/var/log/php-fpm.log` |

---

## 容器

```bash
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
docker inspect $PHP --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
docker exec -it $PHP bash
docker restart $PHP
docker stats --no-stream
```

---

## 一条命令体检

```bash
bash -c '
S=/opt/1panel/www/sites/billing.example.com/index
C=/www/sites/billing.example.com/index
P=php83-paymenter
echo "容器:  $(docker ps --format "{{.Names}}" | grep -E "php83|mysql|redis|openresty" | tr "\n" " ")"
echo "PHP:   $(docker exec $P php -v | head -1)"
echo "Pending: $(docker exec -w $C $P php artisan migrate:status 2>/dev/null | grep -c Pending)"
echo "属主:  $(stat -c "%u:%g" $S/storage)"
echo "首页:  $(curl -sk -o /dev/null -w "%{http_code}" https://billing.example.com/)"
echo "worker: $(docker exec $P supervisorctl status | grep queue)"
'
```

---

← 返回 [README](../README.md) ｜ 上一附录：[A 宝塔面板对照](A-宝塔面板对照.md)
