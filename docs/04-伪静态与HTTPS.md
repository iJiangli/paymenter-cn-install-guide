# 第 4 章 伪静态与 HTTPS

## 4.1 伪静态再确认

第 2 章已经配过。这里再核一遍，因为**这是 Paymenter 最容易出问题的地方**。

1Panel 左侧 → **网站** → 站点 → **伪静态**，内容必须是：

```nginx
location / {
    try_files $uri $uri/ /index.php?$query_string;
}

location ~ ^/livewire(?:-[a-f0-9]+)?/ {
    try_files $uri $uri/ /index.php?$query_string;
}
```

### 为什么必须有第二条

Paymenter 的后台与所有交互组件都是 **Livewire**。Livewire 更新时会请求形如：

```
/livewire-57a64dc8/update
/livewire-57a64dc8/message
```

`57a64dc8` 是每次构建生成的哈希。如果 nginx 只配了 `location /`，这些请求会命中静态文件规则返回 404，表现就是：

- 后台点任何按钮都没反应
- 表单提交后页面不刷新
- 控制台一堆 404

### 一个「假 bug」提醒

有人会去测 `/livewire/livewire.js` 并发现 **404**，以为伪静态没生效。

**这是正常的**。Paymenter 用的是带哈希的动态端点（`/livewire-xxxx...`），不是固定的 `/livewire/livewire.js`。那个路径本来就不存在。

判断伪静态是否生效，看**页面 HTML 里能否正常渲染、后台操作是否有响应**，不要拿那个 404 当证据。

### 验证伪静态

```bash
curl -sk https://billing.example.com/ | grep -oE 'livewire[^"]*' | head -3
```

应能看到带哈希的 livewire 端点或脚本标签。

## 4.2 申请 Let's Encrypt 证书

### 前置检查（先做，能省很多失败重试）

```bash
# 1. 80 端口通不通（Let's Encrypt 要从公网访问）
curl -I http://billing.example.com

# 2. 域名解析对不对
getent hosts billing.example.com

# 3. 云厂商安全组 80 放行了吗（这个只能去控制台看）
```

### 在 1Panel 申请

1Panel 左侧 → **网站** → 站点 → **HTTPS**

1. 点「**创建证书**」（或「申请证书」）
2. 选择 **Let's Encrypt**
3. 填写：
   - 域名：`billing.example.com`（自动带出）
   - 验证方式：**HTTP 验证**（默认）
   - 邮箱：你的邮箱（收到过期提醒）
4. 点「确认」

等 10~60 秒，看到「**申请证书成功**」即完成。

```
[INFO] Server responded with a certificate.
[INFO] 申请证书成功
```

> ⚠️ **失败最常见的三个原因**：
> 1. **Cloudflare 开了代理（橙色云）** → 关掉代理，用 DNS only
> 2. **80 端口被安全组挡** → 控制台放行
> 3. **域名解析还没生效** → 等 TTL，或 `dig` 确认

### 申请成功后开 HTTPS

回到 HTTPS 页：

1. 找到「**HTTPS**」开关，打开
2. 证书下拉框选择刚申请的证书

> 💡 **如果下拉框显示「无数据」**：
> - 先**刷新整个页面**（F5），新证书才会出现在下拉里
> - 还不行就检查证书是不是真的申请成功了（看列表里有状态为「正常」的证书）

3. 建议同时开启 **HTTP 强制跳转 HTTPS**

保存后重载 nginx。

## 4.3 验证 HTTPS

```bash
# HTTP 状态码
curl -sk -o /dev/null -w 'HOME=%{http_code} SIZE=%{size_download}\n' https://billing.example.com/

# 证书信息
echo | openssl s_client -servername billing.example.com -connect billing.example.com:443 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# HTTP 是否自动跳 HTTPS
curl -I http://billing.example.com 2>&1 | head -3
```

期望：

```
HOME=200 SIZE=51049

subject=CN = billing.example.com
issuer=C = US, O = Let's Encrypt, CN = R11
notBefore=Nov 27 01:24:18 2026 GMT
notAfter=Feb 25 01:24:17 2027 GMT

HTTP/1.1 301 Moved Permanently
Location: https://billing.example.com/
```

### 关键提醒：nginx access.log 的 size 不是页面大小

你可能会看到 access.log 里 `/admin` 只有 `200 19686` 字节，但页面明显比这大。

**那是 gzip 压缩后的传输字节数**。实际 HTML 有 10 万+ 字节：

```bash
curl -sk -o /dev/null -w 'PLAIN=%{http_code} SZ=%{size_download}\n' https://billing.example.com/admin
# → PLAIN=302 SZ=370   （未登录）
curl -sk -o /dev/null --compressed -w 'GZIP=%{http_code} SZ=%{size_download}\n' https://billing.example.com/admin
# → GZIP=302 SZ=370
```

登录后测才准：

```bash
curl -sk -b "paymenter_session=<cookie>" -o /dev/null -w 'SZ=%{size_download}\n' https://billing.example.com/admin
# → SZ=108013
```

> 这条很重要：**排查「后台白屏」时不要拿 access.log 的字节数当页面体积**，会误判成「渲染中断」。

## 4.4 证书自动续期

Let's Encrypt 证书 90 天有效。1Panel 默认带续期任务。

确认：

1Panel 左侧 → **计划任务**，找 `1panel-cert-renew` 或类似名字，状态应为「已启用」。

手动续期一次试试：

```bash
1pctl cert renew 2>/dev/null || echo "(用面板界面续期)"
```

> 💡 如果换了域名或加了域名，记得重新申请证书，不要只改 nginx 配置。

## 4.5 本章验收

```bash
echo "=== HTTPS 首页 ==="
curl -sk -o /dev/null -w 'HOME=%{http_code} SIZE=%{size_download}\n' https://billing.example.com/
echo
echo "=== 证书 ==="
echo | openssl s_client -servername billing.example.com -connect billing.example.com:443 2>/dev/null | openssl x509 -noout -subject -issuer -dates
echo
echo "=== HTTP 跳转 ==="
curl -I http://billing.example.com 2>&1 | head -2
echo
echo "=== 伪静态 ==="
cat /opt/1panel/www/sites/billing.example.com/rewrite/*.conf | grep -c try_files
echo "(应为 2，代表 general + livewire 两条规则都在)"
```

---

## 本章踩坑速记

| 现象 | 原因 | 解法 |
|---|---|---|
| 证书申请失败 | Cloudflare 代理 / 80 被挡 / DNS 未生效 | 逐项排查 |
| 证书下拉框无数据 | 没刷新页面 / 证书没申请成功 | F5 刷新；看证书列表状态 |
| HTTPS 开了但打不开 | nginx 没 reload | 面板点「重载」 |
| `/livewire/livewire.js` 404 | **正常现象** | 不是 bug，别管它 |
| 后台按钮无反应 | 缺 livewire 伪静态 | 加第二条 location |
| access.log 里页面体积很小 | gzip 压缩后字节数 | 用 `curl -w %{size_download}` 且不带 `--compressed` 测 |
| 证书 90 天后过期 | 续期任务没开 | 检查计划任务 |

---

← 上一章：[03 安装 Paymenter](03-安装Paymenter.md) ｜ 下一章：[05 主题与汉化](05-主题与汉化.md) →
