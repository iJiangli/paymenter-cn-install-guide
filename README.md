# Paymenter 中文安装完整教程（1Panel / 宝塔）

> 在中文面板（**1Panel**、**宝塔 BT Panel**）上从零部署 [Paymenter](https://paymenter.org) 计费财务系统的完整实战教程。
>
> 本教程不是翻译官方文档，而是**真实部署一遍之后回写的操作手册**——每一步都在 Docker + 1Panel v2.5.1 + Paymenter v1.5.9 + PHP 8.3 + MySQL 8.4 上跑过，所有命令与输出都是实测结果，包括官方文档没提、但会让你卡住的坑（共 20+ 条记录在 [常见问题](docs/09-常见问题.md)）。

---

## 这套教程适合谁

| 你在做什么 | 从哪看起 |
|---|---|
| 第一次接触 Paymenter，想完整装一台能收钱的站 | [第 0 章](docs/00-开始之前.md) → 顺序读完 |
| 已经装上了，但前台样式不对 / 后台还是英文 | [第 5 章 主题与汉化](docs/05-主题与汉化.md) |
| 用户付了钱但服务不开通 | [第 7 章 队列 worker](docs/07-队列worker.md) ⚠️ 最常见故障 |
| 计划任务一直失败 | [第 6 章 计划任务](docs/06-计划任务.md) |
| 用的是宝塔不是 1Panel | [附录 A 宝塔对照](docs/A-宝塔面板对照.md) |
| 只想查某个报错 | [第 9 章 常见问题](docs/09-常见问题.md) |

---

## 目录

### 主线（按顺序做）

| 章节 | 内容 | 预计耗时 |
|---|---|---|
| [00 开始之前](docs/00-开始之前.md) | 选型、前置条件、需要准备什么 | 10 分钟 |
| [01 环境准备](docs/01-环境准备.md) | 1Panel 装 Docker / OpenResty / PHP / MySQL / Redis | 30 分钟 |
| [02 建站与域名](docs/02-建站与域名.md) | 创建站点、目录结构、DNS、防火墙 | 20 分钟 |
| [03 安装 Paymenter](docs/03-安装Paymenter.md) | 下载核心包、`.env`、migrate、建管理员 | 30 分钟 |
| [04 伪静态与 HTTPS](docs/04-伪静态与HTTPS.md) | rewrite 规则、Let's Encrypt 证书 | 20 分钟 |
| [05 主题与汉化](docs/05-主题与汉化.md) | 装 IDC.HOMES 主题、四套中文、后台汉化 | 20 分钟 |
| [06 计划任务](docs/06-计划任务.md) | `schedule:run` 每分钟，含容器内执行的坑 | 15 分钟 |
| [07 队列 worker](docs/07-队列worker.md) | **收钱不开通的头号原因** | 20 分钟 |
| [08 验收清单](docs/08-验收清单.md) | 28 项逐条自检 | 15 分钟 |

### 附录

| 附录 | 内容 |
|---|---|
| [09 常见问题](docs/09-常见问题.md) | 20+ 实测踩坑与解法 |
| [A 宝塔面板对照](docs/A-宝塔面板对照.md) | 1Panel → 宝塔的操作映射 |
| [B 常用命令速查](docs/B-命令速查.md) | 复制即用 |

---

## 最终你会得到什么

```
https://你的域名/            ← 前台，中文，品牌化主题
https://你的域名/login       ← 登录
https://你的域名/admin       ← 后台（Filament 4），中文
```

并且：

- ✅ HTTP/HTTPS 正常，证书自动续期
- ✅ 前台中英双向切换，无裸露翻译键
- ✅ 后台中文，用户/账单/服务/工单全中文化
- ✅ 计划任务每分钟跑 `schedule:run`，连续 Success
- ✅ 队列 worker 常驻，下单后自动开通服务

---

## 关于「中文版宝塔」和「1P」

社区里说的「中文版宝塔」通常指 **宝塔面板（BT Panel / aaPanel）**，「1P」指 **1Panel**（飞致云出品的开源面板）。两者都是把 Nginx + PHP + MySQL + Docker 打包成图形界面的服务器管理面板，装 Paymenter 的思路完全一致，**区别只在菜单位置和个别叫法**。

本教程以 **1Panel v2** 为主线（更现代、Docker 原生），每一步都附宝塔对照，见 [附录 A](docs/A-宝塔面板对照.md)。

---

## 环境基线（本教程实测版本）

| 组件 | 版本 | 说明 |
|---|---|---|
| 面板 | 1Panel v2.5.1 (cn edition) | v1 也适用，菜单略有差异 |
| 系统 | Debian 12 / Ubuntu 22.04+ | 宝塔同理 |
| Docker | 24.x+ | 1Panel 自带安装 |
| OpenResty | 1panel/openresty 1.27 | 或任意 Nginx 1.24+ |
| PHP | 8.3.37（Docker 容器） | Paymenter 要求 8.2+，推荐 8.3 |
| MySQL | 8.4.13 | 8.0+ 均可 |
| Redis | 8.12 | 7+ 均可 |
| Paymenter | v1.5.9 | 官方最新稳定版 |

**服务器最低配置**：2 核 2G / 40G 磁盘。实测 2G 内存跑全套（含 MySQL 8.4）偏紧，**建议 4G**。

---

## 两个先说清的坑

### 1️⃣ 没有队列 worker，用户付完钱不会开通服务

Paymenter 把「开通 / 挂起 / 续费 / 终止」全部丢进队列异步执行。不装 worker，**订单会停在「待处理」，服务永远不激活**。官方 README 没有强调这点，很多人装完才发现。→ [第 7 章](docs/07-队列worker.md)

### 2️⃣ 计划任务勾了「在容器中执行」，还要选「命令」

1Panel 的计划任务，勾「在容器中执行」后会多出「容器名称」和「命令」（解释器下拉）两个必填项。不填「命令」，点确认**毫无反应、也不报错**。而且默认的 `/bin/ash` 在 Debian 系 PHP 容器里**不存在**，会报 `exit status 127`。→ [第 6 章](docs/06-计划任务.md)

---

## 许可

本教程文档采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.zh) 许可，可自由转载与改编，请保留出处。

配套的主题包与汉化包见：
- 主题：<https://github.com/iJiangli/idchomes-paymenter-theme>
- 汉化：<https://github.com/iJiangli/idchomes-paymenter-lang>

---

<p align="center">IDC.HOMES 主机家园 · 2026</p>
