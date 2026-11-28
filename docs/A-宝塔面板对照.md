# 附录 A 宝塔面板对照

如果你用的是**宝塔面板（BT Panel / aaPanel）**而不是 1Panel，这份对照表把每一章的操作翻译过去。

> 1Panel 与宝塔的核心差异：**1Panel 是 Docker 原生**（PHP/MySQL/Redis 都是容器），**宝塔是宿主机原生**（PHP/MySQL 直接装在系统里）。所以最大的区别是——宝塔**不需要 `docker exec`**，但也**没有容器隔离**。

## 总览对照

| 操作 | 1Panel | 宝塔 |
|---|---|---|
| 面板地址 | `IP:端口/安全入口` | `IP:8888/随机路径` |
| 装 PHP | 网站 → 运行环境 → 创建（Docker 容器） | 软件商店 → PHP 8.3 安装 |
| 装 MySQL | 应用商店 → MySQL（容器） | 软件商店 → MySQL 8.0 安装 |
| 装 Redis | 应用商店 → Redis（容器） | 软件商店 → Redis 安装 |
| Web 服务器 | 应用商店 → OpenResty | 自带 Nginx |
| 站点目录 | `/opt/1panel/www/sites/<域名>/index` | `/www/wwwroot/<域名>` |
| 执行 PHP 命令 | `docker exec -w <容器内路径> <容器> php artisan ...` | `cd /www/wwwroot/<域名> && php artisan ...` |
| 跑 composer | `docker exec <容器> composer ...` | `composer ...` |
| 计划任务 | 左侧 → 计划任务 | 左侧 → 计划任务 |
| 防火墙 | 主机 → 防火墙 | 安全 → 防火墙 |
| 文件管理 | 左侧 → 文件 | 左侧 → 文件 |
| 终端 | 左侧 → 终端 | 左侧 → 终端 |

---

## 第 1 章 环境准备（宝塔版）

### 1. 装宝塔

```bash
url=https://download.bt.cn/install/install_lts.sh; if [ -f /usr/bin/curl ]; then curl -sSO $url; else wget -O install_lts.sh $url; fi; bash install_lts.sh ed8484bec
```

装完会打印面板地址、用户名、密码（**截图存好**）。

### 2. 装软件（软件商店）

**必装**：

| 软件 | 版本 | 说明 |
|---|---|---|
| Nginx | 1.24+ | 宝塔自带 |
| MySQL | 8.0 | 5.7 也能跑，但建议 8.0 |
| PHP | **8.3** | 不要 8.4 |
| Redis | 7.x | |
| phpMyAdmin | 任意 | 方便看库（可选） |

### 3. 装 PHP 扩展

宝塔装 PHP 时会问要不要装扩展。如果漏了，去：

**软件商店 → PHP 8.3 → 设置 → 安装扩展**

必装：

```
bcmath  ctype  curl  dom  fileinfo  gd  intl
mbstring  openssl  pdo_mysql  pdo  redis  tokenizer  xml  zip
```

> ⚠️ 宝塔默认**不带 `intl`**，要手动勾。漏了中文日期会报错。

### 4. 验证

```bash
php -v
php -m | grep -iE 'intl|mbstring|pdo_mysql|redis|zip'
```

> 💡 宝塔装多个 PHP 版本时，`php` 命令可能指向错的。用绝对路径：
> ```bash
> /www/server/php/83/bin/php -v
> ```

---

## 第 2 章 建站（宝塔版）

### 1. 创建站点

**网站 → 添加站点**

| 字段 | 填什么 |
|---|---|
| 域名 | `billing.example.com` |
| 根目录 | `/www/wwwroot/billing.example.com` |
| FTP | 不创建 |
| 数据库 | **创建**（MySQL，会顺手建库和用户，记下密码） |
| PHP 版本 | 8.3 |

创建后目录结构：

```
/www/wwwroot/billing.example.com/
├── index.html       ← 占位页，后面删
├── .htaccess
├── 404.html
└── .user.ini
```

### 2. 配伪静态

**网站 → 站点 → 设置 → 伪静态**

粘贴：

```nginx
location / {
    try_files $uri $uri/ /index.php?$query_string;
}

location ~ ^/livewire(?:-[a-f0-9]+)?/ {
    try_files $uri $uri/ /index.php?$query_string;
}
```

### 3. 站点配置（关键差异）

**宝塔的 `root` 直接填 `public`**，因为 PHP 是宿主机原生的，不需要 `fastcgi_pass` 到容器：

**网站 → 站点 → 设置 → 配置文件**：

```nginx
server {
    listen 80;
    server_name billing.example.com;
    index index.php index.html;
    root /www/wwwroot/billing.example.com/public;   # ← 关键：到 public

    # ... 宝塔自动生成的其他内容保持不变

    include enable-php-83.conf;   # ← 宝塔自动生成的 PHP 配置，不用改
}
```

> 💡 宝塔的 `enable-php-83.conf` 已经包含了 `fastcgi_pass 127.0.0.1:9000`（或 unix socket），**不要动**。你只需要把 `root` 改到 `public`。

---

## 第 3 章 安装 Paymenter（宝塔版）

### 命令对照

| 1Panel | 宝塔 |
|---|---|
| `docker exec -w /www/sites/x/index php83-paymenter php artisan key:generate` | `cd /www/wwwroot/x && php artisan key:generate` |
| `docker exec -i 1Panel-mysql-x mysql -upaymenter -p'pwd' paymenter -e "..."` | `mysql -upaymenter -p'pwd' paymenter -e "..."` |

### 完整流程（宝塔）

```bash
cd /www/wwwroot/billing.example.com

# ① 删占位页
rm -f index.html 404.html

# ② 下载解压
curl -L -o paymenter.tar.gz https://github.com/Paymenter/Paymenter/releases/latest/download/paymenter.tar.gz
tar -xzf paymenter.tar.gz

# ③ 配 .env
cp .env.example .env
# 编辑 .env（见下方）

# ④ 生成 key
php artisan key:generate

# ⑤ 迁移
php artisan migrate --force
php artisan db:seed --force

# ⑥ 属主（宝塔用 www 用户，UID 通常是 1000 或 1001）
chown -R www:www storage bootstrap/cache
chmod -R u+rwX storage bootstrap/cache

# ⑦ 建管理员
php artisan app:user:create IDC Homes admin@example.com 'Pass123' 1
```

### `.env` 的差异

宝塔是宿主机原生，所以：

```ini
DB_HOST=127.0.0.1        # ← 宝塔用 127.0.0.1，因为是本机 MySQL
REDIS_HOST=127.0.0.1     # ← 同理
```

**这与 1Panel 相反**（1Panel 必须用容器名）。

### 确认宝塔的 www 用户 UID

```bash
id www
# uid=1000(www) gid=1000(www)
```

用这个 UID 去 chown：

```bash
chown -R 1000:1000 /www/wwwroot/billing.example.com/storage
```

---

## 第 4 章 HTTPS（宝塔版）

**网站 → 站点 → 设置 → SSL**

1. 选 **Let's Encrypt**
2. 勾选要签的域名
3. 点「申请」
4. 成功后点「**强制 HTTPS**」开关

宝塔的证书自动续期任务默认就开着（计划任务里能看到 `ssl-renew` 之类）。

---

## 第 5 章 主题与汉化（宝塔版）

**完全相同**，只有两处路径差异：

| 1Panel | 宝塔 |
|---|---|
| `--root /opt/1panel/www/sites/x/index` | `--root /www/wwwroot/x` |
| `chown -R 1000:1000 ...` + `docker exec -w /www/sites/x/index php83-paymenter php artisan ...` | `chown -R www:www ...` + `cd /www/wwwroot/x && php artisan ...` |

完整命令（宝塔）：

```bash
cd /root/theme
python3 install.py --root /www/wwwroot/billing.example.com --apply --backup /root/idchomes-backups

cd /www/wwwroot/billing.example.com
chown -R www:www themes public/idchomes lang storage bootstrap/cache config/app.php

php artisan config:clear
php artisan view:clear
php artisan cache:clear
php artisan optimize:clear

mysql -upaymenter -p'密码' paymenter -e "update settings set value='idchomes' where \`key\`='theme';"
```

---

## 第 6 章 计划任务（宝塔版）—— 差异最大

宝塔的计划任务**没有「在容器中执行」这个选项**（因为宝塔是宿主机原生），所以简单很多：

**计划任务 → 添加任务**

| 字段 | 填什么 |
|---|---|
| 任务类型 | **Shell 脚本** |
| 任务名称 | `Paymenter-schedule-run` |
| 执行周期 | **N 分钟** → `1` 分钟 |
| 脚本内容 | 见下 |

脚本内容：

```bash
cd /www/wwwroot/billing.example.com && php artisan schedule:run >> /dev/null 2>&1
```

**没有 `ash` 的坑，没有「命令」下拉必填的坑。** 这就是宿主机原生的好处。

> 💡 如果宝塔装了多版本 PHP，用绝对路径：
> ```bash
> cd /www/wwwroot/billing.example.com && /www/server/php/83/bin/php artisan schedule:run >> /dev/null 2>&1
> ```

---

## 第 7 章 队列 worker（宝塔版）—— 差异最大

宝塔没有 supervisor 托管 PHP 容器这回事，用**宝塔自带的「进程守护管理器」**（软件商店装）或 **systemd**。

### 方式一：宝塔「进程守护管理器」（推荐，有界面）

**软件商店 → 进程守护管理器 → 安装**

装完 → **添加守护进程**：

| 字段 | 填什么 |
|---|---|
| 名称 | `paymenter-queue` |
| 启动用户 | `www` |
| 运行目录 | `/www/wwwroot/billing.example.com` |
| 启动命令 | `php artisan queue:work redis --queue=default --sleep=3 --tries=1 --timeout=120 --max-time=3600` |
| 进程数量 | `1` |

点确定。管理器会自动配好 supervisor 并拉起进程。

### 方式二：systemd（更可控）

```bash
cat > /etc/systemd/system/paymenter-queue.service <<'UNIT'
[Unit]
Description=Paymenter Queue Worker
After=network.target mysql.service redis.service

[Service]
Type=simple
User=www
Group=www
WorkingDirectory=/www/wwwroot/billing.example.com
ExecStart=/www/server/php/83/bin/php artisan queue:work redis --queue=default --sleep=3 --tries=1 --timeout=120 --max-time=3600
Restart=always
RestartSec=5
StandardOutput=append:/www/wwwlogs/paymenter-queue.log
StandardError=append:/www/wwwlogs/paymenter-queue.log

[Install]
WantedBy=multi-user.target
UNIT

systemctl daemon-reload
systemctl enable --now paymenter-queue
systemctl status paymenter-queue
```

日志：

```bash
tail -f /www/wwwlogs/paymenter-queue.log
```

### 验证（两种方式通用）

```bash
ps aux | grep 'queue:work' | grep -v grep
# 应有输出
```

其余（`retry_after`、端到端测试、崩溃自愈）与 1Panel 完全相同，见主文档第 7 章。

> 💡 队列 worker 在宝塔的权限坑更少（没有容器 UID 映射问题），但**仍要注意 `storage/logs` 属主是 `www`**。

---

## 宝塔特有的坑

| 现象 | 原因 | 解法 |
|---|---|---|
| 页面 500，日志无记录 | PHP 版本选错 | 站点设置里改成 8.3 |
| `php artisan` 报缺扩展 | 多版本 PHP，`php` 指向错的 | 用 `/www/server/php/83/bin/php` |
| 500 + `open_basedir restriction` | 宝塔默认开 `open_basedir` | 站点设置 → 关闭「防跨站攻击」 |
| 上传大文件失败 | `client_max_body_size` 太小 | nginx 配置加 `client_max_body_size 64m;` |
| 后台样式错乱 | 宝塔的「防跨站」拦了静态资源 | 同上，关 open_basedir |
| `mkdir(): Permission denied` | 属主是 root | `chown -R www:www storage` |

### 关于 `open_basedir`

宝塔默认给每个站点加 `.user.ini`，里面有：

```ini
open_basedir=/www/wwwroot/billing.example.com/:/tmp/
```

这会导致 Laravel 访问 `/proc` 或其他路径时失败。**Paymenter 一般不受影响**，但如果遇到莫名的 500，先试试删掉 `.user.ini` 里的 `open_basedir` 那行。

---

## 一页速查：所有命令的两种写法

| 做什么 | 1Panel（Docker） | 宝塔（宿主） |
|---|---|---|
| 跑 artisan | `docker exec -w /www/sites/x/index php83-paymenter php artisan X` | `cd /www/wwwroot/x && php artisan X` |
| 跑 mysql | `docker exec -i 1Panel-mysql-xxxx mysql -upaymenter -p'p' paymenter -e "..."` | `mysql -upaymenter -p'p' paymenter -e "..."` |
| 改属主 | `chown -R 1000:1000 storage` | `chown -R www:www storage` |
| 看 worker | `docker exec php83-paymenter supervisorctl status` | `ps aux \| grep queue:work` |
| 重启 worker | `docker exec php83-paymenter supervisorctl restart queue-worker:*` | `systemctl restart paymenter-queue` |
| worker 日志 | `docker exec php83-paymenter tail -f /var/log/supervisor/queue-worker.log` | `tail -f /www/wwwlogs/paymenter-queue.log` |
| 站点根 | `/opt/1panel/www/sites/x/index` | `/www/wwwroot/x` |
| web 根 | `.../index/public` | `/www/wwwroot/x/public` |

---

← 返回 [README](../README.md) ｜ 附录：[B 命令速查](B-命令速查.md)
