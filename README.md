# NJIT MCL 组织 · 变更记录与仓库手册

本仓库（`njit-fkcy/njitmc-changelog`，公开）用来回答三个问题：

1. **谁**在**什么时候**对**什么**做了**哪些更改**
2. 组织里每个仓库**是干什么的**、**由谁维护**、**什么时候要更新**
3. 改完的服务器配置、数据、日志**放在哪、去哪查**（见 §1.4 索引）

---

## 一、组织与基础设施

### 1.1 组织仓库总览（现存 17 个）

组织：<https://github.com/njit-fkcy>（2026-07-12 创建，2026-10-29 起承载发布仓库；**2026-12-28 API 实测现存 17 个：公开 16 个、私有 1 个**；原 `njitmc-fkcy` 组织主页仓库实测已不存在；2026-12-28 新建 8 个自开发 Mod/插件仓库）。

> `PCL-NJITMCL-Source` 与 `archive` 两个仓库 2026-12-09 复核时已不存在（前者源码并入 `PCL-NJITMCL/source/`，后者自建起为空），不再列入下表。
>
> 下表前 6 个仓库的 Release / 资产 / tag 计数为 **2026-12-09** GitHub API 实测；2026-12-28 补入 `njit-hub`、`njit-ysm-sync`、`blessing-skin-njit-ysm` 与 8 个新建 Mod/插件仓库（均无 Release，最近推送 2026-12-28）。

| 仓库 | 可见性 | 作用 | 最新版本 / 统计 | 最近推送 | 维护时机 |
|---|---|---|---|---|---|
| [PCL-NJITMCL](https://github.com/njit-fkcy/PCL-NJITMCL) | 公开 | **启动器主仓库**：二进制发布（2.1.x 每版 2 个资产：`PCL-NJITMCL.exe` + 完整 zip；1.x 为 10 个）+ **启动器源码**（`source/`）+ 发版说明。根目录只有 `README.md` 与 `source/` | **56 个 Release / 414 个资产 / 89 个 tag**（每版含 `v<版本>-source`）；最新 **v3.1.1**（483，2026-12-26） | 2026-12-26 | 发版：建 `v<版本>` Release、上传 2 资产、提交源码、打 `v<版本>-source`、同步内网与清单 |
| [PCL-NJITMCL-Modpacks](https://github.com/njit-fkcy/PCL-NJITMCL-Modpacks) | 公开 | **整合包与存档发布仓库**：每个整合包 / 存档是一个 Release，资产为 `.zip` / `.mrpack`、增量补丁与分片 | **19 个 Release / 43 个资产 / 19 个 tag**（12 整合包 + 7 存档）；最新 `saves-mechanomania-aero-0012`（2026-11-20） | 2026-11-20 | 开新包 / 改包：新建 Release、上传补丁、登记中控 |
| [njitmcl-tools](https://github.com/njit-fkcy/njitmcl-tools) | 公开 | **发布工具仓库**：根目录 `README.md` + `njitmcl-publisher.py`；`latest` Release 固定 3 资产（py / `publisher.json` / `config.example.json`） | 1 个 Release（`latest`）/ 3 个资产 / 1 个 tag | 2026-11-04 | 工具改动：递增 `PUBLISHER_VERSION_CODE`、覆盖 `latest` 同名资产 |
| [njitmc-changelog](https://github.com/njit-fkcy/njitmc-changelog) | 公开 | 本仓库：按日期的变更记录 + 组织仓库与服务器手册。根目录 `README.md` + `changes/`（按日期分文件） | 0 个 Release / 0 个 tag | 2026-12-28 | 每次改动追加 `changes/<日期>.md`；仓库或服务器变化时更新本文件 |
| [njitmc-website](https://github.com/njit-fkcy/njitmc-website) | 私有 | **官网源码**（Flask 中控 + 前端 `app.js`），同时作为 `docs/` 运维文档的 GitHub 副本 | 代码最新更新于 2026-12-27/28（统一授权控制台与教程、游玩动态合并、24h 整时、登录态 24h、TOTP 信任本设备、Mod 接入教程）；4 个 Release / 13 个资产 / 5 个 tag（最新 `v0.1.0`） | 2026-12-28 | 官网功能改动：共研空间请假 / 考勤连续迭代（12-03～12-07）、名单导入与自动分教室、演示一键重置、社团资讯后台视频；全站与邮件徽标换矢量 logo；`/guide` 导览与 AI 搜索接口（`/llms.txt`）；2026-12-20 审查修复、OAuth 登录与官网登录统一、启动器 2.3.7 下载页；2026-12-24 启动器 3.0.0 下载页与脚本戳 `20261224d`；2026-12-27 统一授权控制台/游玩动态/教程；文档同步 |
| [njitmcl-plugins](https://github.com/njit-fkcy/njitmcl-plugins) | 公开 | **插件市场**：`plugins.json` 索引 + 每个插件一个 Release（tag `<plugin-id>-v<version>`，zip 内含 `plugin.json`） | 2 个 Release / 3 个资产 / 2 个 tag；最新 `gh-dns-proxy-v1.0.0` | 2026-11-10 | 上架插件：建 Release、传 zip、更新 `plugins.json` |
| [njit-hub](https://github.com/njit-fkcy/njit-hub) | 公开 | 方块次元通用中控：节点 TCP+TLS 网关（24443）、本机管理 API（18290）、平台扩展（组织/服务器/权限/注册码/审计）、YSM 模型下发与 DST 公开动态 | 无 Release | 2026-12-28 | 中控/平台功能改动 |
| [njit-ysm-sync](https://github.com/njit-fkcy/njit-ysm-sync) | 公开 | MC 服务端 YSM 模型同步模组（Forge 1.20.1），经 `njit-hub` 同步模型与玩家授权 | 线版本 1.1.1（无 Release） | 2026-12-27 | 模组改动 |
| [blessing-skin-njit-ysm](https://github.com/njit-fkcy/blessing-skin-njit-ysm) | 公开 | Blessing Skin 插件 `njit-ysm`：YSM 模型库、上传、衣柜与选服授权 | 无 Release | 2026-12-27 | 插件改动 |
| [njit-dst-center-bridge](https://github.com/njit-fkcy/njit-dst-center-bridge) | 公开 | **2026-12-28 新建**：DST 统计与登录 Mod（`dst_center_bridge`，Steam 创意工坊 ID `3864374752`） | Mod 2.3.1（无 Release） | 2026-12-28 | DST Mod 改动 / 工坊版本同步 |
| [njit-dst-agent](https://github.com/njit-fkcy/njit-dst-agent) | 公开 | **2026-12-28 新建**：DST 节点 Agent（中控长连接、玩家事件上报、游戏内登录文件通道） | `dst-agent/1.1.2`（无 Release） | 2026-12-28 | Agent 改动 |
| [njit-yggauth-bridge](https://github.com/njit-fkcy/njit-yggauth-bridge) | 公开 | **2026-12-28 新建**：MC Forge 1.20.1 模组 `njityggauth`（多源 Yggdrasil 并发认证） | 1.0.0（无 Release） | 2026-12-28 | 模组改动 |
| [njit-uuid-bridge](https://github.com/njit-fkcy/njit-uuid-bridge) | 公开 | **2026-12-28 新建**：MC Forge 1.20.1 模组 `njituuid`（官网统一身份 UUID 归并） | 1.0.2（无 Release） | 2026-12-28 | 模组改动 |
| [blessing-skin-njit-oauth](https://github.com/njit-fkcy/blessing-skin-njit-oauth) | 公开 | **2026-12-28 新建**：皮肤站统一身份 OAuth 登录插件（`njit-oauth`） | 1.0.1（无 Release） | 2026-12-28 | 插件改动 |
| [blessing-skin-njit-yggdrasil](https://github.com/njit-fkcy/blessing-skin-njit-yggdrasil) | 公开 | **2026-12-28 新建**：皮肤站 Yggdrasil 认证插件（`njit-yggdrasil`） | 1.0.0（无 Release） | 2026-12-28 | 插件改动 |
| [blessing-skin-mua-union-oauth](https://github.com/njit-fkcy/blessing-skin-mua-union-oauth) | 公开 | **2026-12-28 新建**：MUA Union OAuth 2.0 联合认证插件（`mua-union-oauth`） | 1.0.0（无 Release） | 2026-12-28 | 插件改动 |
| [blessing-skin-invitation-codes](https://github.com/njit-fkcy/blessing-skin-invitation-codes) | 公开 | **2026-12-28 新建**：邀请码插件（基于 InvitationCodes 3.1.3-0.0.1 二次开发，含官网同步接口） | 3.1.3-0.0.1（无 Release） | 2026-12-28 | 插件改动 |

**下载入口**：官网 <https://www.njit-fkcy.top>（`njitmc.club` 已 301 至此）；更新清单 <https://www.njit-fkcy.top/update/njitmcl.json>；整合包与存档走 `PCL-NJITMCL-Modpacks`。


### 1.2 内网服务器（WireGuard 组网、资源与整合包中枢）

> 数据为 2026-11-04 经 SSH 只读实测；**2026-12-10 补注**：本机已搬到宿舍，现地址 `192.168.100.14`（宿舍网段），原位置（C 网段 `172.21.17.188`）换为一台 OpenWrt（下称「中转 wrt」，`wg.njit-fkcy.top` → `172.21.17.190`）。`wg.njit-fkcy.top` 的访问经「中转 wrt → 宿舍 wrt（`10.54.181.17`）→ 本机」两跳转发，详见下表与 `changes/2026-12-10.md`。**本机仍是社团唯一一台可 SSH 的自管服务器**，扮演「组网枢纽 + WG 门户网站 + 整合包/启动器/公共资源分发」。**2026-12-10 起联机主通道改为 frp（`wg0` 待退役），见本节末尾「2026-12-10 现网更正」。**

#### 主机与网络全貌

| 项目 | 实测值 |
|---|---|
| 主机名 / 系统 | `debian`；Debian GNU/Linux 13 (trixie)，内核 `6.12.94+deb13-amd64` |
| 硬件 | 物理机（技嘉 `B85M-D3V-A`，Intel `i5-4590` 4C4T @3.3GHz，11 GiB 内存，无 swap） |
| 磁盘 | `sda3` ext4 228G，已用 58G（26%）；`sda2` ESP 300M |
| 网卡① eth0 | `192.168.100.14/24`（**宿舍网段**，网关 `192.168.100.1`；上联 A 网段由宿舍 wrt 提供，宿舍 wrt 的 A 地址 `10.54.181.17`） |
| 网卡② wlan0 | **已移除**（2026-12-10：WiFi 双出口与校园网自动登录全部停用） |
| 网卡③ wg0 | `10.8.0.1/13`（**WireGuard 服务端**，监听 UDP `51820`，115 个 peer） |
| 域名 | `wg.njit-fkcy.top` → `172.21.17.190`（**中转 wrt**，C 网段）→ 宿舍 wrt `10.54.181.17` → 本机 `192.168.100.14` |

> 双出口（有线内网 + WiFi 公网）原由 `update-routes.sh` + `mua-failover.sh` 管理；**2026-12-10 起 `ddns-go`、`campus-net-guard`、`fix-asymmetric-route`、`wpa_supplicant`、`mua-failover` cron 全部停用**，脚本文件仍保留在 `/usr/local/bin/` 与 `/root/` 备查。

#### 网络拓扑与 wg 域名转发（2026-12-10）

- 校园网三个常用网段：**A** `10.52.0.0/14`（宿舍区）、**B** `10.48.0.0/14`（公共区）、**C** `172.21.17.0/24`。A↔B 不通，A 内部、B 内部同网段也不互通；A↔C、B↔C、C↔C、C→A、C→B 均通。
- **中转 wrt**：C 网段 OpenWrt `172.21.17.190`，`wg.njit-fkcy.top` 的 A 记录指向它；LuCI 已从 80/443 迁到 **8080/8443**，SSH 仍在 22。
- **宿舍 wrt**：A 网段 OpenWrt，上联 `eth3 10.54.181.17/14`（网关 `10.52.0.1`），LAN `192.168.100.1/24`；本机在该 LAN 内。
- 转发链路（两跳）：中转 wrt 把 wan 新连接 DNAT 到 `10.54.181.17` 并 SNAT 为 `172.21.17.190` → 宿舍 wrt 把来源 `172.21.17.190` 的流量 DNAT 到 `192.168.100.14`。中转 wrt 仅保留 22/8080/8443 本机。
- 持久化：中转 wrt=`/etc/co-wg-forward.sh`（挂在 `/etc/init.d/firewall` 的 start/reload/restart 之后）；宿舍 wrt=`uci firewall` 的 `co-wg-portal`（fw4 DNAT）。
- 验证：`https://wg.njit-fkcy.top/` 200（证书 `CN=wg.njit-fkcy.top`，2027-01-19 到期）、`/update/njitmcl.json` 200、`/modpacks/_launcher/v2.3.6/PCL-NJITMCL.exe` 200（7,942,144 B）。

#### 服务清单（systemd）

| 服务（systemd 单元） | 端口 | 用途 | 关键配置 / 数据 |
|---|---|---|---|
| `nginx.service` | 80、443 | WG 门户反代 + `/modpacks/` 静态分发 | `/etc/nginx/sites-available/wg-portal` |
| `website.service` | 3001（node） | **WireGuard 门户网站后端**（自研 Express 应用） | `/opt/website/网站/server.js`、`用户数据/` |
| `wg-quick@wg0` | 51820/udp | WireGuard 组网 | `/etc/wireguard/wg0.conf` |
| `ddns-go.service` | 9876（本机） | `wifi.njit-fkcy.top` 动态 DNS | **2026-12-10 已停用**（配置仍在 `/var/lib/ddns-go/`） |
| `natfrp.service` | 7102（本机） | 樱花（SakuraFrp）内网穿透 | `/etc/natfrp/config.json` |
| ~~`cron`（`/etc/cron.d/mua-failover`）~~ | — | 每 2 分钟检测 WiFi、双出口故障转移 | **2026-12-10 已移除**（备份在 `/root/cleanup-20261210204849/`） |
| ~~`campus-net-guard.timer`~~ | — | 校园网认证守卫 | **2026-12-10 已停用** |
| ~~`fix-asymmetric-route.timer`~~ | — | WiFi 回程非对称路由修复 | **2026-12-10 已停用** |
| `ssh.service` | 22 | 运维入口 | `/etc/ssh/sshd_config` |
| `nftables.service` | — | 防火墙 | `/etc/nftables.conf` |
| `exim4.service` | 25（本机） | 系统邮件（默认） | — |
| ~~`wifi-usb-reset.service`~~ | — | USB WiFi 复位 | **2026-12-10 已停用** |

#### 核心服务是怎么实现的

1. **WireGuard 组网（wg0）**——社团内网的地基
   - 服务端地址 `10.8.0.1/13`，`ListenPort=51820`；`ip_forward=1` 已开（`/etc/sysctl.conf`）。
   - `wg0.conf` 里每个 `[Peer]` 上方都有一行注释标出**归属人/客户端名**（如 `# xwan58401-server1`、`# yaomq-哦哦学妹`、`# pool-003`）。
   - peer 分两类：**个人固定客户端**（`xwan58401` 名下 server1/R7000/xiaomi15/openwrt/hongshikuai/wangrongrong 等，`yaomq` 等成员）+ **临时客户端池** `pool-001`~`pool-107`（租约制，见第 2 点）。
   - 地址段 `10.8.0.0/13`（即 10.8.0.0 ~ 10.15.255.255），每个 peer 的 `AllowedIPs` 是一枚 `/32`（落在 10.10~10.13 段）。
   - 密钥：服务端私钥存放 `/etc/wireguard/server_private.key`，公钥 `/etc/wireguard/server_public.key`。

2. **门户网站 `wireguard-portal`（Node.js + Express）**——组网自助/管理入口
   - 技术栈：Node 22 + Express 4，依赖 `body-parser`、`express-session`、`multer`（上传）、`tweetnacl`（WireGuard 密钥推导）、`fs-extra`。`package.json` 名即 `wireguard-portal`。
   - 登录：MUA 皮肤站 Yggdrasil 认证（`skin.mualliance.ltd/api/yggdrasil/authserver/authenticate`）+ 管理员 TOTP（管理员用户名 `3278226233`，即 `网站/3278226233.jpg` 头像对应账号）。
   - `server.js` 路由一览（实现哪些能力）：
     | 路由 | 能力 |
     |---|---|
     | `/api/check-session` `/api/login` `/api/logout` | 会话与登录 |
     | `/api/lease` `/api/lease-ms` | **临时客户端租约**（登录后自动申领/续租；毫秒版） |
     | `/api/regenerate-config` | 重新生成某客户端配置 |
     | `/api/admin/generate-client` `/download-client` `/delete-client` | 管理端增删客户端、下载 `.conf` |
     | `/api/admin/pool` `/pool/admin-client` `/pool/release` | 客户端池查询 / 池内客户端转管理员 / 释放 |
     | `/api/admin/resources/folder` `/upload` `/delete` | 公共资源目录管理 |
     | `/public-api/list` `/public-api/download` | 公开资源列表与下载 |
     | `/api/admin/users` `/delete-user` | 用户管理 |
     | `/api/admin/ports` `/ports/add` `/ports/remove` | 允许端口（`allowed_ports.json`） |
     | `/api/admin/forwards` `/forwards/add` `/forwards/remove` | **端口转发 DNAT**（`port_forwards.json`） |
   - 关键机制（`server.js` 常量区）：
     - **客户端池**：`POOL_SIZE=100`，临时客户端 `pool-001~107`；`LEASE_TIMEOUT_MS` = 1 小时无握手即回收。
     - **地址自动分配**：`ADDR_START=168427522`（=10.10.0.2）到 `ADDR_END=168689662`，`intToIp()` 转换。
     - **端口转发**：把服务器公网/组网端口 DNAT 到组网内某客户端。实测两条：`25565→10.10.226.170`（net-toolkit，MC 服务器）、`3389→10.11.103.96`（net-toolkit，RDP）。
   - 数据落地 `/opt/website/网站/用户数据/`：`users.json`（用户+其客户端）、`pool.json`（池）、`port_forwards.json`（端口转发）、`allowed_ports.json`（允许端口）。
   - 客户端 `.conf` 输出到 `/opt/website/客户端配置/<用户名>/<客户端名>.conf`，池内为 `_pool/pool-*.conf`；生成后重载 wg0 生效。

3. **nginx**——门户与整合包的统一入口
   - `wg-portal` 站点：80 → 301 → 443；443 上 `/modpacks/` 走 `alias /var/www/modpacks/`（`Accept-Ranges` 断点续传），其余路径反代 `127.0.0.1:3001`。
   - `client_max_body_size 550M`（管理员上传公共资源上限）。
   - TLS 证书 `/etc/nginx/ssl/wg.njit-fkcy.top.{crt,key}`（2026-10-21 签发，acme.sh 每日 03:17 续期，下次 2026-12-20）。

4. **整合包 / 启动器分发（静态）**详情见下方「目录职责」。

5. **启动器自更新清单**
   - 内网侧清单 `/opt/website/网站/update/njitmcl.json`：**2026-12-24 已同步为 `3.0.0` / `versionCode 481`**，`url` 指向 `wg.njit-fkcy.top/modpacks/_launcher/v3.0.0/PCL-NJITMCL.exe`（7,945,728 B）；旧版 `2.99.1.0 / 415` 已被覆盖。
   - 公网侧现网清单 `<https://www.njit-fkcy.top/update/njitmcl.json>`：**2026-12-24 实测 `3.0.0` / `481`**（见 §1.3）。

6. **ddns-go**——把 WiFi 出口动态 IP 映射成域名
   - 把 `wlan0` 的当前 IP 通过**阿里云 DNS**（alidns）更新到 `wifi.njit-fkcy.top` 的 A 记录；探测频率 `-f 600`（300s）。密钥在 config，凭据只记位置。

7. **SakuraFrp（natfrp）**——把内网服务穿透到公网
   - 樱花内网穿透客户端（`natfrp-service` + `frpc`），隧道 ID `28996239`（`auto_start_tunnels`）。`frpc --stdin_config` 表示隧道清单从樱花云端下发，本地 `/etc/natfrp/config.json` 只存 token / 隧道 id / 远程管理 key（凭据只记位置）。

8. **双出口故障转移（update-routes.sh + mua-failover.sh）**（**2026-12-10 起已停用**，仅保留脚本与备份）
   - `update-routes.sh`：把 **DNS 服务器、MUA 皮肤站、樱花节点/API、各 DDNS 服务商**的域名解析成 `/32` 主机路由强制走 wlan0，其余流量走 eth0（默认路由表）。/32 清单实时写 `/run/ddns-wifi-routes.list`。
   - `mua-failover.sh`：`cron` 每 2 分钟跑一次；ping `223.5.5.5` 判断 WiFi 是否出网，WiFi 断了就清掉 wlan0 的路由/表/iptables 规则，改走 eth0；恢复则调 `update-routes.sh` 重建。
   - 校园网认证有 `campus_login.py`（`update-routes.sh` 注释提及，绑定 wlan0 源 IP）。
   - 历史痕迹：`/root/fix-asymmetric-route.sh`、`/root/route.bak.*`、`/usr/local/bin/update-routes.sh.bak_snat`、`/root/netbak/`（iptables/nftables/pool/users/wg0.conf/port_forwards 迁移快照）。

#### 目录职责（容量为实测）

| 路径 | 内容 | 现状 |
|---|---|---|
| `/var/www/modpacks/` | 整合包与存档镜像根目录 | **13G**（2026-12-10 实测；磁盘 59G/228G） |
| `/var/www/modpacks/<服务器ID>/` | 该服务器的 `.mrpack` 与 `saves/` 存档 | **12 个目录**：`changzhu` 1.7G、`cjzd` 2.1G、`hello-xzc` 2.6G、`wxcs` 1.8G、`zshh` 853M、`thefool` 707M、`tfcr2` 467M、`vanilla-age` 352M、`hgjh` 91M、`lgg` 65M、`mechanomania-aero-0012` 291M、`hardcore-tech` 3.0M（2026-12-10 补 `mechanomania-aero-0012/saves/world_2026-11-15_19-04-34.zip`） |
| `/var/www/modpacks/_launcher/v<版本>/` | 启动器镜像：**2.1.x 起每版 2 个条目**（exe + 完整 zip），1.x 为 10 个 | **54 个版本**（`v1.0.3` ～ `v3.0.0`；2026-12-24 新增 `v3.0.0`，2026-12-20 新增 `v2.3.7`，2026-12-10 补齐 `v1.0.4`、`v2.0.2`、`v2.3.2`） |
| `/var/www/modpacks/_tools/` | 启动器联机组件 | `frpc-0.72.0.exe`（17,431,040 B），客户端联机首次使用的内网首选源 |
| `/var/www/modpacks/_launcher/_source/v<版本>/` | 源码快照 tar.gz + SHA256 | `v1.5.6`：tar.gz 13,325,094 B；`v1.6.0`：tar.gz 13,326,649 B、sha256 `ea5ad4558ab06f48d21714e54dcc45d6665bced91345cd84ea1b61d94ae9a264`、`SHA256.txt` 98 B |
| `/opt/website/网站/` | 门户站点根（服务端 + 前端 + 文档 + 用户数据 + 更新清单） | 19M |
| `/opt/website/网站/server.js` | 门户后端主文件（含路由/常量/密钥） | 见上 |
| `/opt/website/网站/用户数据/` | `users.json`/`pool.json`/`port_forwards.json`/`allowed_ports.json` | 门户运行时数据 |
| `/opt/website/网站/update/` | 启动器自更新清单 + 安装包 | `njitmcl.json`（3.0.0 / 481，2026-12-24 同步）+ 旧版遗留 `PCL-NJITMCL-2.99.1.0.exe` |
| `/opt/website/网站/docs/` | 社团文档副本（提交侧，不参与网站运行） | 11 个条目（含本手册、7 份日志、OAuth 方案） |
| `/opt/website/客户端配置/` | 生成的 `.conf`（`<用户名>/`、`_pool/`） | 组网配置副本 |
| `/opt/website/公共资源/` | 公共下载库（Java、RustDesk、WireGuard、系统镜像、MC 客户端） | 18G |
| `/opt/website/私人资源/` | 成员私有资源 | — |
| `/etc/wireguard/` | `wg0.conf`（115 peer）+ 密钥 + `client_template.conf` + 多份备份 | 组网唯一真源 |
| `/etc/nginx/ssl/` | `wg.njit-fkcy.top.{crt,key}` | TLS 证书 |
| `/root/website_backup_.tar.gz` | 历史整站备份 | 19G |
| `/root/netbak/` | 网络配置 / 池 / 端口转发迁移快照 | 116K |

- 上传方式：发布工具（`paramiko`，连接参数在 `发布工具/config.json`，**凭据不写入文档**），上传后文件权限 644。
- 校验方式：`curl -r 0-1023 <url>` 返回 `206`；HEAD 返回 `200` 且 `Content-Length` 与本地一致（例：`_launcher/v1.5.6/PCL-NJITMCL.exe` = 6,086,144 B，`zshh-1.0.0.mrpack` = 167,046,706 B）。
- 注意：镜像目录数是 12，但中控 `servers` 有 **13 条**记录（3 条在营、10 条已归档；`zhumidamaoxian` 只有记录、无镜像目录）。
- 注意：从本机 `git clone/push github.com:443` 常被校园网出口阻断，改走 GitHub API；`api.github.com` 与 `uploads.github.com` 正常。

#### 2026-12-10 现网更正（frp 联机与官服，以本节为准）

| 项目 | 现网值 |
|---|---|
| 主机位置 | PVE（`192.168.100.11`，pve-manager 8.4.0）的 VM 102 `debian`，地址 **`192.168.100.14`**（DHCP，网关 `192.168.100.1`）；旧 `172.21.17.188` 已废弃，无 wlan0 |
| 域名入口 | `wg.njit-fkcy.top` → 中转 wrt `172.21.17.190`；两跳：中转 wrt 全端口 DNAT→`10.54.181.17` 且 SNAT→`172.21.17.190`，宿舍 wrt `co-wg-portal` 再 DNAT→`192.168.100.14` |
| 组网 | `wg0` 已于 2026-12-10 下线（`wg-quick@wg0` inactive/disabled，UDP `51820` 不再监听）；联机主通道为 frp |
| 已停用 | `ddns-go`、`campus-net-guard`、`fix-asymmetric-route`、`wpa_supplicant`、`mua-failover`、`wg-forward-check.timer`、`wg-quick@wg0`（2026-12-10） |
| 联机 frps（校内） | `/etc/frp/frps.toml`（0.72.0）：`7000` 控制口、固定 `25565`（官服，**不在房间池**）、房间池 `30000-30199`；日志 `/var/log/frps.log` |
| 官服固定入口 | `/etc/frp/frpc-mc.toml` + `frpc-mc.service`：`192.168.100.12:25565` → 本机 frps `25565`，开机自启；日志 `/var/log/frpc-mc.log` |
| 社团官方 MC 服务器 | **`192.168.100.12`**（主机名 `wangxin-Debian-13`，PVE 之外的 Debian）：FarmingTales_ForgeⅡ 1.20.1，max 20；内网入口 `wg.njit-fkcy.top:25565`，公网入口 `server-changzhu.njit-fkcy.top:25565`（由该机 frpc 注册到 www 的 frps） |
| 房间中继节点 | 中控 `GET /api/launcher/relays`：`hp`/`www`（公网）+ `campus=wg.njit-fkcy.top:7000`（`campusOnly`，校内可达） |
| 旧 25565 DNAT | 已从 `port_forwards.json` 与 iptables `WG_FORWARD_PRE` 删除（原指向已死的 wg peer `10.10.226.170`），仅保留 `3389` |


### 1.3 公网服务（官网服务器）

> 数据为 2026-11-04 经 **SSH（root@120.26.205.237）实测** + 之前的 HTTP/socket 探测。
> 
> **2026-11-30 复查补注**：公网 IP 已变为 `106.14.125.170`（内网 `172.24.18.79`），`njitmc.club` 现在 **301** 到 `www.njit-fkcy.top`；nginx 站点配置为 `/etc/nginx/sites-enabled/www.njit-fkcy.top`（另有 `njitmc-redirect`、`test.njit-fkcy.top`）。下文表格中除 IP 外的数字仍是 11-04 的实测值，未逐项复测。
>
> **2026-12-10 复查**：`www.njit-fkcy.top` 仍解析到 `106.14.125.170`，`nginx/1.22.1` 返回 200；公网更新清单 `https://www.njit-fkcy.top/update/njitmcl.json` 为 `2.3.6 / 479`，与内网源一致。
>
> **2026-12-17 新增服务**：本机新增 neural-memory 自托管服务端（入口 `https://nmem.njit-fkcy.top`，**仅 API Key 鉴权**；`nmem serve` 监听 `127.0.0.1:8000`；共享 MCP `nmem-mcp --http 8765`，端点 `https://nmem.njit-fkcy.top/mcp`；数据 `/var/lib/neural-memory`），详见 [changes/2026-12-17.md](changes/2026-12-17.md)。
>
> **2026-12-20 发布**：启动器 **2.3.7 / 480** 上线（GitHub Release、内网镜像、CDN、官网 `/var/www/update` 与内网 `njitmcl.json` 同步；公网与内网清单均为 wg → www 双源），详见 [changes/2026-12-20.md](changes/2026-12-20.md)。
>
> **2026-12-24 发布**：启动器 **3.0.0 / 481** 上线（社团统一身份 OAuth 登录、按学生验证资格切换皮肤站/官网认证、启动热切与设备令牌一致性校验；GitHub Release、源码 tag `v3.0.0-source`、内网镜像、CDN、官网 `/var/www/update` 与旧站清单、两站 `app.js`/`index.html` 同步），详见 [changes/2026-12-24.md](changes/2026-12-24.md)。
>
> **2026-12-26 新增服务**：本机（www）新增 FRP 内网穿透账号平台 `https://frp.njit-fkcy.top`（nginx 443 反代 `127.0.0.1:8790`，通配证书；面板 `/opt/njit-frp`、systemd `njit-frp-panel.service`；节点代理 `njit-frp-agent.service` 在 www 与 hp 均监听 `127.0.0.1:7400`；OAuth 客户端 `frp-panel`；www/hp frps 0.72.0 增加管理 API 与鉴权插件；官网 `social_api.py`/`social_store.py` 更新临时房间随机端口与 hp 优先、过载回退 www），详见 [changes/2026-12-26.md](changes/2026-12-26.md)。

| 项目 | 实测值 |
|---|---|
| 域名解析 | `njitmc.club`、`test.njitmc.club` → `120.26.205.237`（阿里公共 DNS 结果） |
| 主机 | 阿里云 ECS（KVM），Ubuntu 24.04.4 LTS，内核 6.8.0-124；2 vCPU（Intel Xeon Platinum）/ 1.6 GiB 内存 / 无 swap；磁盘 `vda3` 40G（用 5.5G/15%）；内网 `192.168.1.249/24`（VPC，公网 `120.26.205.237` 为 EIP）；uptime 114 天 |
| 端口 | 对外 22（sshd）、80、443（nginx）；本地 `127.0.0.1:8080`（正式站）、`127.0.0.1:8081`（测试站）；无 MySQL/PostgreSQL/Redis、无 Docker |
| 首页 | 正式站 200 / 4,697 B；测试站 200 / 4,525 B（`text/html; charset=utf-8`） |
| 前端资源 | `data.js` 16,875 B（两站相同）；`app.js` 正式 126,533 B、测试 103,249 B |
| 更新清单 | <https://njitmc.club/update/njitmcl.json>（即 `/var/www/update/njitmcl.json`）`version=2.1.3`、`versionCode=468`、`files=1`、`force=false`，文件 4 源（github / 内网 wg / gh-proxy / ghproxy.net），另有 `package` 指向完整 zip |
| 登录 | `GET /api/mua/oauth/start` → **302** `skin.mualliance.ltd/oauth/authorize?client_id=41&redirect_uri=…&response_type=code&state=<随机>`；callback 非法 state → **302** `/#sso-error?reason=state` |
| 服务器数据 | `GET /api/launcher/servers` 200 / 461,493 B：**13 条**，**3 条在营**（`changzhu`、`lgg`、`mechanomania-aero-0012`） |

**是怎么实现的（SSH 实测）**——官网是自研 Flask 应用「BlockDimension（方块次元网站）」，正式 / 测试两套并行实例：

- **技术栈**：Flask 3.1.3 + Werkzeug 3.1.8 + waitress 3.0.2 + Jinja2 + `mcstatus`（MC 服务器状态查询）+ dnspython / cryptography。进程 `venv/bin/python app.py --prod`，正式站监听 `127.0.0.1:8080`、测试站 `127.0.0.1:8081`，由 systemd `blockdimension.service` / `blockdimension-test.service` 拉起（`EnvironmentFile=/etc/blockdimension[.test].env`）。
- **代码位置**：`/opt/blockdimension/`（正式）、`/opt/blockdimension-test/`（测试），历史快照 `blockdimension-release-0233262`、`blockdimension-sqlite-bedecae`。核心 `app.py`（约 33 条路由，见下）+ `storage.py`（数据层）+ `modern_site.py` / `modern_admin.py` + 模块 `activity / avatars / error_reports / feedback_api / polls_api`；前端在 `modern-public-20261008-01/`（`app.js` 等）与 `manage-public-20261008-01/`。
- **数据（SQLite 多库分离）**：`/var/lib/blockdimension/data/` 下 `website.sqlite3`（主库 733K：服务器/新闻/资源/教程）、`activity.sqlite3`（25.9M 玩家活跃）、`error_reports.sqlite3`（8.6M）、`feedback.sqlite3`、`polls.sqlite3`、`mua_oauth.json`；带多个 `website.sqlite3.bak-*`。
- **nginx**（`/etc/nginx/sites-available/njitmc`）：`default_server` 拦截非 `njitmc.club` 域名 → `return 444`（防恶意域名爬取）；`njitmc.club` 80→301、443 反代 `127.0.0.1:8080`；`/promo/`→`/var/www/promo`、`/update/`→`/var/www/update`（`no-cache`）；正式站证书 `/root/web/njitmc.club.{pem,key}`，测试站证书 `/etc/letsencrypt/live/test.njitmc.club/`。
- **部署/版本管理**：`/opt/blockdimension` 是 git 仓库，remote=`https://github.com/njit-fkcy/njitmc-website.git`（私有）；但服务器有**大量未提交改动**（`app.py`、`app.js`、`manage.js` 等 M 态，`error_reports.py` / `polls_api.py` / `polls_store.py` 未跟踪）——**服务器是运行权威，GitHub 副本滞后**。
  - **2026-11-30 更正**：机上**没有 git**（`dpkg -l git` 为 `un`，PATH 里也没有），`/opt/deploy.sh` 不存在，所以「`git fetch` + `--ff-only` pull」这一步做不了。实操是**改好后覆盖文件 + `systemctl restart blockdimension`**（`/opt/blockdimension/restart_web.sh` 已停用；`restart_web_systemd.sh` 需显式给 `BD_SERVICE_NAME` / `BD_DATABASE_FILE`，带数据库备份，属可选入口）。
  - 后果：**GitHub 与线上不会自动同步**。推送代码后必须另做一次文件覆盖，否则线上仍是旧版；反向也一样，服务器上的改动不会自己进 GitHub。
  - 注：`njitmc-website` 仍是官网 `docs/` 运维文档的 GitHub 落点。
- **阿里云组件**：`aliyun.service`（云助手）、`cloudmonitor`（argusagent 云监控）、`AliYunDun`（云盾安骑士）；`ufw` inactive、iptables 默认 ACCEPT（端口管控在阿里云安全组）。
- **凭据位置**：SSH 私钥 `E:\Users\1\Desktop\密钥\njitmc.club\laptop.pem`（登录用户 root）；`.git-credentials`、`.totp_key`、`/etc/blockdimension.env` 含敏感值，**均只记位置不记明文**。

线上接口一览（除单独标注外均为 GET，实测状态码）：

| 接口 | 正式站 | 测试站 | 说明 |
|---|---|---|---|
| `/api/site` | 200 / 544,457 B | 200 / 74,266 B | 全站聚合数据（最大的一个） |
| `/api/servers` | 200 / 463,505 B | 200 / 8,891 B | 服务器列表（公开版） |
| `/api/servers/check` | 200 | 200 | 触发/读取在线状态检查 |
| `/api/launcher/servers` | 200 / 461,493 B | — | 启动器专用服务器列表 |
| `/api/news` | 200 / 76,666 B | 200 / 62,061 B | 新闻 |
| `/api/server-activity` | 200 / 177,697 B | 200 / 176,161 B | 玩家活跃数据 |
| `/api/polls` | 200 | 200 | 投票 |
| `/api/club/events` | 200 | 200 | 社团生活活动列表（公开） |
| `/api/club/profile` | 401 | 401 | 信息模板与个人中心，需登录 |
| `/api/account` | 401 | 401 | 统一账号（MUA / 正版），需登录 |
| `POST /api/club/events/<id>/cancel-signup` | 401 | 401 | 取消报名；需登录 + CSRF，报名截止前且未签到可用 |
| `/api/tutorials` | 200 / 3,563 B | 200 / 2,465 B | 教程 |
| `/api/feedback/session` | 200 | 200 | 反馈会话 |
| `/api/mua/session` | 200 / 38 B | 200 / 38 B | 当前登录态（未登录返回空对象） |
| `/api/resources` | 401 | 401 | 需登录 |
| `/api/feedback`、`/api/mua/logout` | 405 | 405 / 未部署 | 只接受 POST |


### 1.4 服务器资源索引（什么内容去哪查）

> 这是「内容 → 位置」速查表。改配置、查数据、翻日志、找备份，先看这张表。

| 想知道 / 要改 | 去服务器哪里（内网 wg / 公网官网） | 说明 |
|---|---|---|
| WireGuard 所有 peer、谁连了组网 | `/etc/wireguard/wg0.conf` | 每个 peer 上方的注释是归属人/客户端名 |
| WireGuard 服务端密钥 | `/etc/wireguard/server_{private,public}.key` | 私钥还硬编码在 `server.js` 顶部常量 |
| 门户后端逻辑/接口/密钥 | `/opt/website/网站/server.js` | 路由表见 §1.2 第 2 点；含 WG 私钥、TOTP、session secret |
| 门户前端页面 | `/opt/website/网站/{index.html,auth.html}` | 登录页 `auth.html`（有 `.bak` 备份） |
| 门户依赖清单 | `/opt/website/网站/package.json` | `wireguard-portal` 1.0.0 |
| 用户与客户端 | `/opt/website/网站/用户数据/users.json` | 每个用户及名下客户端/地址/配置路径 |
| 临时客户端池 | `/opt/website/网站/用户数据/pool.json` + `/opt/website/客户端配置/_pool/` | 100 个临时客户端，1h 无握手回收 |
| 端口转发（DNAT） | `/opt/website/网站/用户数据/port_forwards.json` | 服务器端口→组网内客户端 |
| 允许端口 | `/opt/website/网站/用户数据/allowed_ports.json` | |
| 生成的客户端 .conf | `/opt/website/客户端配置/<用户名>/<名>.conf` | 服务端 `wg0.conf` 的对应蓝本 |
| nginx 反代/分发规则 | `/etc/nginx/sites-available/wg-portal`（软链到 sites-enabled） | `/modpacks/` 别名、3001 反代、550M 上限 |
| TLS 证书 | `/etc/nginx/ssl/wg.njit-fkcy.top.{crt,key}`；acme 在 `/root/.acme.sh/` | 每日 03:17 续期 |
| DDNS（wifi.njit-fkcy.top） | `/var/lib/ddns-go/.ddns_go_config.yaml` | alidns，凭据只记位置 |
| 樱花穿透隧道 | `/etc/natfrp/config.json`；日志 `/etc/natfrp/Logs/` | 隧道 id 28996239，token 只记位置 |
| 双出口路由/故障转移 | `/usr/local/bin/{update-routes,mua-failover}.sh`；cron `/etc/cron.d/mua-failover` | /32 清单 `/run/ddns-wifi-routes.list`；日志 `/var/log/mua-failover.log` |
| 防火墙规则 | `/etc/nftables.conf`；快照 `/root/netbak/` | 历史 iptables 备份也在 netbak |
| 整合包镜像 | `/var/www/modpacks/<服务器ID>/` | 12 个目录 + `saves/` |
| 启动器版本镜像 | `/var/www/modpacks/_launcher/v<版本>/`、`_source/` | 54 个版本（2026-12-24 实测，含 `v3.0.0`） |
| 启动器自更新清单（内网） | `/opt/website/网站/update/njitmcl.json` | **3.0.0 / 481（2026-12-24 同步）**；公网清单见 `www.njit-fkcy.top/update/njitmcl.json` |
| 公共资源库 | `/opt/website/公共资源/` | Java/RustDesk/系统镜像/MC 客户端 |
| 门户/资源/整站历史备份 | `/root/website_backup_.tar.gz`（19G）、`/root/netbak/`、`wg0.conf*`、`server.js.bak*` | 改动前先看有无现成备份 |
| 系统盘/分区 | `lsblk -f`、`df -h` | sda3 228G（22%） |
| nginx 日志 | `/var/log/nginx/` | |
| SSH 登录凭据 | 内网：本机 `发布工具/config.json`（`wgHost/wgUser/wgPassword`）；公网：`E:\Users\1\Desktop\密钥\njitmc.club\laptop.pem`（root） | **不写入本文档** |
| 官网后端逻辑/接口（公网） | `/opt/blockdimension/app.py`（正式）、`/opt/blockdimension-test/app.py`（测试） | Flask，约 33 条路由 |
| 官网数据（服务器/新闻/资源/教程） | `/var/lib/blockdimension/data/website.sqlite3` | 主库 733K；另有 activity / error_reports / feedback / polls 各库 |
| 官网前端 JS/CSS | `/opt/blockdimension/modern-public-20261008-01/`（`app.js` 等） | 管理端 `manage-public-20261008-01/` |
| 官网 nginx 反代 | `/etc/nginx/sites-available/{njitmc,njitmc-test}` | `default_server` 444 防爬；`/promo` `/update` 静态 |
| 启动器更新清单（公网现役） | `/var/www/update/njitmcl.json` + `files/` | `1.6.2/450`；`/update/` 静态 `no-cache` |
| 官网正式站证书 | `/root/web/njitmc.club.{pem,key}` | 测试站 `/etc/letsencrypt/live/test.njitmc.club/` |
| 官网部署 | `/opt/deploy.sh test\|prod` | git fetch + `--ff-only` pull + systemctl restart |
| CDN 文件管理站（file.njitmc.club） | `8.136.4.126`，密码 + TOTP 登录 | 凭据在 `发布/config.json` 的 `cdn` 段，不写本文档 |
| CDN 对象存储与分发 | OSS Bucket `njitmc`（cn-hangzhou）；公开域名 `https://cdn.njitmc.club` | 对象路径与 `/var/www/modpacks/` 一致：`modpacks/<服务器ID>/…` |
| 官网资源 CDN 直链 | `/var/lib/blockdimension/data/website.sqlite3` 的 `resources` → `links`（`provider=cdn`） | 后台「资源」下载来源选「社团 CDN」 |
| 联机 frps / frpc-mc（内网中继） | `/etc/frp/frps.toml`、`/etc/frp/frpc-mc.toml`；日志 `/var/log/frps.log`、`/var/log/frpc-mc.log` | `.14`；7000 控制口，25565 官服固定，30000-30199 房间池 |
| 社团官方 MC 服务器 | `192.168.100.12:25565` | FarmingTales 1.20.1；内网入口 `wg.njit-fkcy.top:25565`，公网 `server-changzhu.njit-fkcy.top:25565` |
| 房间中继节点配置 | 官网站点 `social_api.py` 的 `DEFAULT_RELAY_NODES`（两站） | `hp` / `www` / `campus=wg.njit-fkcy.top:7000`；临时房间公网入口优先 `hp`，hp 离线或带宽超过 60 Mbps 时自动回退 `www`（面板偏好接口同机判断） |
| FRP 中继账号平台（公网 www，2026-12-26 新增） | `/opt/njit-frp/`（`panel.py`、`node_agent.py`、`mailer.py`、`templates/`、`static/`、`downloads/`、`data/frp_panel.sqlite3`）；systemd `njit-frp-panel.service`（127.0.0.1:8790）、`njit-frp-agent.service`（127.0.0.1:7400） | 入口 `https://frp.njit-fkcy.top`（nginx `sites-available/frp.njit-fkcy.top`）；官网 OAuth 客户端 `frp-panel` + 管理员密码 + TOTP；超管 `xwan5840`（8697）不可移除；已继承 11 条旧 Podux 隧道到 8697（原端口/协议/目标不变）；规则：hp 临时隧道用完自动收回（断开 180s/未用 1800s），www 持久隧道非 root 最多 10 条、授权有效期 4 年、可指定 30000-30500 固定端口且占位不进入分配池（root 例外不在页面声明）；日志 `journalctl -u njit-frp-panel -u njit-frp-agent`、`/var/log/nginx/frp-panel.*.log` |
| 宿舍 OpenWrt frpc 客户端（192.168.100.1，2026-12-26 新增） | opkg 官方 `frpc 0.51.3-r1` + `luci-app-frpc`/`luci-i18n-frpc-zh-cn`（LuCI「服务 → frp Client」）；`/etc/config/frpc`（面板控制台生成的 UCI 配置，11 条继承隧道，`pxN` 节名 + `option name` 还原大写/连字符代理名）；`/etc/init.d/frpc`（S99frpc 开机自启）；`/var/etc/frpc.ini` 为运行期生成 | 原 `luci-app-natfrp` 已卸载、4101 面板已关闭；`/usr/local/bin/morning_net_recover.sh` 晨间恢复改为重启 frpc；旧 natfrp 备份 `/root/bak-20261226-natfrp.tar.gz`；安装 LuCI 前配置备份 `/root/frpc.config-backup-20261226`、默认配置 `/etc/config/frpc-opkg-default` |
| FRP 节点代理配置/凭据位置 | `/etc/njit-frp/panel.env`、`/etc/njit-frp/agent.env`、`/etc/frp/frps.toml`（均 600） | 含面板密钥、代理 HMAC 令牌、OAuth 客户端密钥、frps 管理 API 凭据；**明文只存服务器，不写入本文档**；openwrt 配置副本 `frp-panel/openwrt-frpc.uci`（含令牌，仅内部） |
| www / hp 联机 frps（公网中继） | www `/etc/frp/frps.toml`（`allowPorts`：30000-30500 + 5840-5860/25565/23007/24454/3002/3003/3010/3080）；hp `/etc/frp/frps.toml`（仅 30000-30199）；均配置 `webServer 127.0.0.1:7500` + `[[httpPlugins]] 127.0.0.1:7400` | 日志 `/var/log/frps.log`；共享令牌只允许活跃启动器临时房间代理；per-user 令牌由面板管控 `user=<账号ID>--<令牌>`；www 持久隧道可指定 30000-30500 固定端口（备份 `/root/frp-platform-backup-20261226/frps.toml.bak-20261226-before30500`）；www/hp 节点状态与代理流量由 `njit-frp-agent` 上报面板 |
| FRP 面板备份 | www `/root/frp-platform-backup-20261226/`；hp `/root/frp-platform-backup-20261226/frps.toml` | frps.toml、nginx、social_api.py、social_store.py、oauth.sqlite3、accounts.sqlite3 |
| neural-memory 服务端（公网官网机，2026-12-17 新增） | `/opt/neural-memory/venv`（`nmem serve --host 127.0.0.1 --port 8000`、`nmem-mcp --http 8765`）、systemd `neural-memory.service` / `neural-memory-mcp.service`、`/var/lib/neural-memory` | 入口 `https://nmem.njit-fkcy.top`、MCP 端点 `https://nmem.njit-fkcy.top/mcp`（仅 API Key / Bearer）；日志 `journalctl -u neural-memory` / `-u neural-memory-mcp`、`/var/log/nginx/nmem.*.log` |
| neural-memory 配置与凭据位置 | `/etc/neural-memory.env`（`NEURAL_MEMORY_API_KEY`、`NMEM_MCP_TOKEN`）、`/etc/nginx/sites-available/nmem.njit-fkcy.top`、`/etc/nginx/conf.d/nmem-map.conf`（dashboard GET 只读注入 key）、`/etc/nginx/snippets/nmem-proxy.conf`、`/root/nmem-credentials.txt` | 明文凭据只存服务器，**不写入本文档**；轮换需同步 env 与 `nmem-map.conf` 后重启两服务并 reload nginx |
| 统一授权中控（njit-hub 平台扩展，2026-12-27） | www `/opt/njit-hub/{hub.py,hub_platform.py}`、`hub.env`（`NJIT_HUB_PLATFORM_ADMINS`）、`hub.sqlite3`（`platform_admins/orgs/org_members/servers/server_members/enrollment_tokens/server_commands/dst_events/dst_sessions/game_identities/server_applications`，`servers.connect_address`） | 官网网站 `/console`、`/console/guide`、`/api/platform/*`、`/api/dst-activity` 由 `/opt/blockdimension/platform_console.py` 代理到 `127.0.0.1:18290`；`frp_panel.sqlite3` 的 `tunnels` 表 6 条 `dst-*` UDP 记录（同端口映射 10999/27016/8766/11000/27017/8767 → `.14` 同端口，节点 `www`，local `192.168.100.14`；2026-12-27 晚由 5844-5847 切换而来）；`servers.connect_address=www.njit-fkcy.top:10999` |
| 饥荒联机版（DST）服务器与 Agent（192.168.100.14，2026-12-27） | `/opt/dst/server`（SteamCMD app 343050）、`/opt/dst/.klei/DoNotStarveTogether/Cluster_1/`（`cluster.ini`、`cluster_token.txt` 600 dst、Master/Caves 配置与存档）、`/opt/dst/logs/{master,caves}.log`、`/opt/dst/server/mods/dst_center_bridge/`、`/opt/dst-agent/dst_agent.py` + `/etc/dst-agent/config.json`（600）、systemd `dst-master`/`dst-caves`/`dst-agent`/`frpc-dst`；`/etc/frp/frpc-dst.toml`（600） | 公网直连 `www.njit-fkcy.top:10999`（Master）/ 27016（query）/ 8766（auth）/ 11000（Caves）/ 27017（Caves query）/ 8767（Caves auth）；中控节点 `njit-dst`（能力 `activity/command/status`）；日志 `[DST_CENTER]` 事件由 Agent 上报；`status/start/stop/restart/backup/logs/ping` 为 Agent 白名单指令，备份在 `/opt/dst/backups/`；世界：无尽模式（`cluster.ini` `game_mode=endless`，Master/Caves `worldgenoverride.lua` 自定义规则/生成，自动堆叠 mod `workshop-3007715893` `STACK_SIZE=60`，见 `changes/2026-12-27.md` 追加节）；人数上限 `max_players=10`（2026-12-27 晚由 6 调至 10）；凭据（Klei 令牌、frpc 令牌、Agent token）只存 `.14` 本地文件 |
| 官网统一授权控制台 / 游玩动态 / 教程（www，2026-12-27） | `/opt/blockdimension/{app.py,platform_console.py}`、`templates/{console.html,console_guide.html}`、`modern-public-20261008-01/{dst-activity.js,index.html,app.js,styles.css,atlas.json}`；皮肤站 `/opt/blessing-skin/plugins/njit-ysm/`（`views/{models,model_show,upload}.twig`、`assets/closet-ysm.js`） | 控制台 `/console`（MUA OAuth 登录）、公开教程 `/console/guide`、公开动态 `/api/dst-activity?days=7`；备份 `/root/bak-20261227-181536-hub-platform`、`/root/bak-20261227-platform-website`、`/root/bak-20261227-ysm-plugin`、`/root/bak-20261227-dst-connect`；`.14` 备份 `/root/bak-20261227-dst-online` |

---

## 二、记录规范

每条记录必须能独立看懂，包含六要素：

| 字段 | 要求 |
|---|---|
| 时间 | `YYYY-MM-DD`，必要时带时分 |
| 操作者 | GitHub 账号 / 社团成员（多人协作时必填） |
| 对象 | 具体到仓库、文件、配置项、服务器路径 |
| 改了什么 | 用「新增 / 修改 / 删除 / 修复 / 更正」开头，写清前后差异 |
| 验证 | 实际执行过的检查与结果（状态码、大小、sha256、日志摘录） |
| 回滚 | 备份文件名或反向操作步骤 |

**三条硬规则**

1. 只写**实际执行并通过验证**的操作，禁止「改完即报成功」。
2. **不记录凭据**：Token、Client Secret、SMTP 授权码、SSH 密码一律只写「存放位置」。
3. 档案只增不改；发现写错时追加一条「更正」，注明「发现档案过时」。

---

## 三、目录结构

```
njitmc-changelog/
├── README.md                     本文件：仓库手册 + 服务器手册 + 资源索引 + 变更索引
└── changes/
    ├── 2026-10-29.md             按日期，一天一份
    ├── 2026-10-30.md
    ├── …
    ├── 2026-11-28.md
    ├── 2026-11-30.md
    ├── 2026-12-01.md … 2026-12-24.md
    └──                     （截至 2026-12-24 共 31 份）
```

本文件另有副本：内网服务器 `/opt/website/网站/docs/组织仓库与服务器手册.md`、官网仓库 `njitmc-website/docs/`。

启动器源码不放在本仓库，位置见 [PCL-NJITMCL](https://github.com/njit-fkcy/PCL-NJITMCL) 的 `source/` 目录（每个版本对应一个 `v<版本>` tag）。

---

## 四、变更索引

| 日期 | 范围 | 摘要 | 记录 |
|---|---|---|---|
| 2026-10-29 | 分发仓库 / 发布工具 / 官网登录 | 启动器发布线迁回 `PCL-NJITMCL`；两个发布仓库转入组织 `njit-fkcy`（清单、两站 `app.js`、中控 173 处链接同步）；发布工具加自更新并建 `njitmcl-tools`；官网登录改为 MUA 皮肤站 OAuth，随后**删除**密码登录与启动器授权登录 | [changes/2026-10-29.md](changes/2026-10-29.md) |
| 2026-10-30 | 启动器 | 发布 **1.5.4 / 442**：移除客户端「官网授权登录」（`ModSiteAuth.vb`、`njitmcl://` 协议、token 提交） | [changes/2026-10-30.md](changes/2026-10-30.md) |
| 2026-10-31 | 启动器 / 发布工具 | 发布 **1.5.5 / 443**：修 Forge 47.4.10 未覆盖 Java 上限导致的 Java 25 误选；新增整合包 `javaVersion` 字段；发布工具 **1.0.1** | [changes/2026-10-31.md](changes/2026-10-31.md) |
| 2026-11-01 | 启动器 / 分发数据 | 发布 **1.5.6 / 444**：修复新下载客户端无法连组网；修正清单主程序 `path` 不一致 | [changes/2026-11-01.md](changes/2026-11-01.md) |
| 2026-11-02 | 中控数据 | 修 `changzhu-1.0.0` r17 补丁 `sources` 为空；恢复 `javaVersion=21`；重启 `blockdimension` 并验证 | [changes/2026-11-02.md](changes/2026-11-02.md) |
| 2026-11-03 | 发布流程 / 源码 | 新建 `PCL-NJITMCL-Source`，源码快照 351 文件；内网上传 `_source/v1.5.6/`；发布流程九步改**十步** | [changes/2026-11-03.md](changes/2026-11-03.md) |
| 2026-11-04 | 仓库治理 / 工具分发 / 手册 | 新建 `njitmc-changelog`；源码并入 `PCL-NJITMCL`；发布工具改单文件 py；手册补全为 8 仓库 + 内网 wg 服务器 / 公网服务；**并为内网服务器补全「服务实现 + 资源索引」** | [changes/2026-11-04.md](changes/2026-11-04.md) |
| 2026-11-05 | 启动器 / 本机协议残留 | 新增「退出自动断开组网」并发布 **1.5.7 / 445**；随后发布 **1.5.8 / 446**（更新改整包替换、WireGuard 组件统一到 `WireGuard\`）；清理 `ModSiteAuth.vb` 源码引用与 `njitmcl://` 注册表残留 | [changes/2026-11-05.md](changes/2026-11-05.md) |
| 2026-11-08 | 启动器 | 发布 **1.5.9 / 447**：MUA 登录地址固定（保留 LittleSkin 等第三方登录）；修复 6 项登录 / 组网缺陷（换服缓存、无效 validate、组网账密覆盖、错误提示、显示名、空引用） | [changes/2026-11-08.md](changes/2026-11-08.md) |
| 2026-11-09 | 官网 / 社团生活 | 新增「社团生活」板块：活动报名（信息模板、双坐标表头、签到接口、信誉与自动拉黑、xlsx 导出）、投票迁入、个人中心（游玩时长 / 活动记录 / MC 角色绑定）；管理端合并为「活动报名 / 投票管理」两个标签 | [changes/2026-11-09.md](changes/2026-11-09.md) |
| 2026-11-09 | 官网 / 启动器 | 统一账号：网站支持正版账号登录（启动器转交 accessToken），账号可同时绑定 MUA 与正版角色并合并游玩时长；启动器恢复 `njitmcl://` 唤起与底部进度条，修复 MUA 登录跳转；活动支持取消报名，信息模板除 MUA 账号外全部必填；**发布 1.6.0 / 448**（Release 10 资产、清单上线、内网镜像与源码快照） | [changes/2026-11-09.md](changes/2026-11-09.md) |
| 2026-11-09 | 启动器 | **发布 1.6.1 / 449**（纯修复）：更新下载改为源池 + 超时 + 重试，中转站 5xx/超时不再一票否决；给 exe 改过名的安装可正常更新且不多出重复文件；改名后自动补齐同名 `.config`。清单源池剔除两个死源、换入 `ghproxy.net`；四源实测 206。详见 §十四 | [changes/2026-11-09.md](changes/2026-11-09.md) |
| 2026-11-09 | 启动器 | **发布 1.6.2 / 450**（纯修复）：服务器列表接口追加 `pack=2` 更换缓存键，避开旧版残留在用户本机的损坏 HTTP 缓存；GET / HEAD 遇本地缓存读取异常时自动清空 `Cache\Http` 并重试一次；顺带修正清单中文乱码。详见 §十六 | [changes/2026-11-09.md](changes/2026-11-09.md) |
| 2026-11-10 | 启动器 / 官网 | **发布 1.7.0 / 452**：GitHub 直链 IP 优选（默认开启）、官网资源「启动器下载」、`njitmcl://download` 协议与下载目录设置 | [changes/2026-11-10.md](changes/2026-11-10.md) |
| 2026-11-10 | 启动器 / 插件 | **发布 1.8.0 / 454**：插件市场（下载页「扩展 → 插件市场」）；新建 `njitmcl-plugins` 仓库与 `/api/plugins` 中控；上架示例插件与 GitHub 防污染代理 | [changes/2026-11-10.md](changes/2026-11-10.md) |
| 2026-11-10 | 启动器 / 插件 | **发布 1.8.1 / 455**（修复）：插件下载改为多源（内网 → GitHub → gh-proxy → ghproxy.net），修复 GitHub 直链超时导致安装卡住；插件包同步内网 `_plugins/`；清单 `urls` 恢复为数组格式；新增「所有 GitHub 变更必须同步内网源」规则 | [changes/2026-11-10.md](changes/2026-11-10.md) |
| 2026-11-10 | 启动器 | **发布 1.8.2 / 456**（修复）：未登录不再进入 MUA 头像页；退出登录清除 MUA 标记；正版与 MUA 同等待遇（下载整合包/存档、校内组网均按「MUA 已登录或正版有 token」判断） | [changes/2026-11-10.md](changes/2026-11-10.md) |
| 2026-11-10 | 启动器 | **发布 1.8.3 / 457**（修复）：更新后 wg 组件丢失；完整包改为 `WireGuard\` 子目录，更新器兼容旧包平铺布局，仅在本轮确实写入组件时才清理旧文件。内网镜像已补传（2026-11-11，`/var/www/modpacks/_launcher/v1.8.3/` 10 文件，逐个 206） | [changes/2026-11-10.md](changes/2026-11-10.md) |
| 2026-11-13 | 启动器 / 官网 | **审查修复批次（启动器未发布）**：启动器修 `Logout` 残留账号 ID、frpc 列表并发加锁、设备码轮询可取消、空头像地址、统一友好错误提示与防重复提交；官网后端修登录码原子核销、建房端口并发唯一、伪造 XFF 绕过限流、昵称撞索引 409、报名 N+1 与 LIKE 转义、头像来源容错等 9 个文件 | [changes/2026-11-13.md](changes/2026-11-13.md) |
| 2026-11-13 | 官网 / 启动器 | **活动签到（双端）**：管理端对已截止报名的活动开启签到并填截止时间，6 位签到码现场公开；网站与启动器在报名卡片高亮「正在签到」并提供签到弹窗；后端按登录身份匹配本人报名记录签到（匿名学号接口保留） | [changes/2026-11-13.md](changes/2026-11-13.md) |
| 2026-11-13 | 官网 / 启动器 | **签到体验与联机修正**：签到弹窗配色、启动页「活动签到」提示卡片、活动记录显示签到时间；修复加入房间延迟显示、成员序号错乱（房主固定第一）；「我的房间」新增好友房间分组 | [changes/2026-11-13.md](changes/2026-11-13.md) |
| 2026-11-14 | 启动器 / 官网 | **发布 2.1.0 / 464、2.1.1 / 465、2.1.2 / 466、2.1.3 / 468**：安装形态改为单 exe（依赖内嵌并释放到 `PCL\`）、清理 `*.old` 与 `WireGuard\`、官网登录改正版 / MUA 双身份并取消联机设备码、下载链路改签名地址 + 后台配置中转 + 下载实测优选；补 2.1.2 源码 tag 与内网源码包，修复官网 2.1.2 下载链接 404 | [changes/2026-11-14.md](changes/2026-11-14.md) |
| 2026-11-15 | 官网 | **隐私条款与登录勾选**：新增 `#privacy` 条款页，逐项列明账号身份、邮箱与密码摘要、社团档案、活动与游玩、互动内容、设备与日志、Cookie；启动器登录回调与密码登录必须勾选同意，后端记录同意时间与条款版本 `2026-11-15` | [changes/2026-11-15.md](changes/2026-11-15.md) |
| 2026-11-16 | CDN 分发 / 官网 | **社团 CDN 上线**：启动器 v2.1.4、11 个整合包、5 个存档共 9.28 GB 镜像到 `cdn.njitmc.club`；官网启动器页只保留一个 CDN 下载地址；后台资源下载来源新增「社团 CDN」，13 条资源补 CDN 直链；发布工具接入 CDN 分发（未发布） | [changes/2026-11-16.md](changes/2026-11-16.md) |
| 2026-11-16 | 启动器 | **发布 2.2.0 / 471**：联机页拉杆统一、启动协商提速、26.x 皮肤 bridge、正版档直问 Mojang、会话地址防改写、公网房间只挂自启进程、房间地址分校内/公网、进程选择即时生效；GitHub / 内网 / CDN / 清单 / 官网同步 | [changes/2026-11-16-2.2.0.md](changes/2026-11-16-2.2.0.md) |
| 2026-11-19 | 官网后台 / 发布工具 | 发布工具移植到管理后台：新增「发布」页、分片上传中转、CDN 与 GitHub 分发、中控登记、内网同步任务队列与状态高亮 | [changes/2026-11-19.md](changes/2026-11-19.md) |
| 2026-11-28 | 官网 / 启动器 | 修活动包「删不掉」三层原因（路由 `404`、状态不过滤、按钮随状态消失，另修删文件异常被吞与下载名丢后缀）；发布 **2.3.4 / 477**（活动包下载后直接安装），随后 **2.3.5 / 478** 修扩展名判断（`b2.4+` 被误判）；发现正式包缺联机组件，补 CDN 分发并升档 urgent | [changes/2026-11-28.md](changes/2026-11-28.md) |
| 2026-11-30 | 启动器 / 官网 | **发布 2.3.6 / 479**：修 1.20.1 整合包 26 个 tooltip mod 集体崩溃（agent shape 扫描与 Forge 类变换并发，默认关闭全量扫描）；`build.ps1` 补齐联机组件。官网共研空间：调班「管理员直接指定」、部门公共文档（在线预览/编辑）、一检请假自动继承二检三检 | [changes/2026-11-30.md](changes/2026-11-30.md) |
| 2026-12-01 | 官网 | 全站社团徽标换用新版矢量 logo（`?v=20261201` 规避客户端缓存）；邮件团徽同步替换 | [changes/2026-12-01.md](changes/2026-12-01.md) |
| 2026-12-02 | 官网 | 新增「网站导览」`/guide`（服务端直出、可索引）+ 首页 SEO + sitemap；开放 `/llms.txt`、`/llms-full.txt`、`/guide.md` 与 robots 供 AI 搜索；FAQ 结构化数据与 IndexNow；补充社团加入组织 | [changes/2026-12-02.md](changes/2026-12-02.md) |
| 2026-12-03 | 官网 / 内网机器人 | 共研空间「请假收集」与「待补假条」上线：QQ 群机器人收假条、后端批次与请假授权、前端「请假审核」列表 | [changes/2026-12-03.md](changes/2026-12-03.md) |
| 2026-12-04 | 官网 | 共研空间全量代码审查：P0 8 / P1 20 / P2 25 / 重复实现 12 组逐项处理（机器人令牌、审核越权、登录限速、CSRF、邮件 Host 等）；社团资讯后台支持上传视频；发布共研空间宣传片公告 | [changes/2026-12-04.md](changes/2026-12-04.md) |
| 2026-12-06 | 官网 / 运维 | 请假审核按教室拆分（同班跨教室各自可见可审）；名单导入 / 自动分教室 / 导出；测试站演示一键重置；待审请假排除已点名请假；`test.njitmc.club` 301 整改；待审计数口径统一；请假列表按班级教室判定可见；请假去重与群消息撤回同步；补假条与销假支持 @机器人并合并为三态卡片 | [changes/2026-12-06.md](changes/2026-12-06.md) |
| 2026-12-07 | 官网 | 请假图片与文字分两条消息按 5 分钟窗口配对；解析不出姓名不再静默丢失；当天有假条即全天请假并锁定（修复 8 处「假+旷」冲突）；补假条改为手动登记与手动销假；待审可见性修正；待补假条可改类型；请假可改状态、二级管理员可选周导出、汇总与导出按天合并 | [changes/2026-12-07.md](changes/2026-12-07.md) |
| 2026-12-10 | 内网 / 官网 / 联机 | wg 服务器搬到宿舍 `192.168.100.14` 并完成两跳转发；校园网组件停用；内网源同步启动器 2.3.6；**frp 改造：25565 固定映射（不进房间池）作为官服内网入口，`.14` 新增 frpc-mc，中控校内节点改 `wg.njit-fkcy.top`，官网 network 地址超时改 unknown**；wg0 与 3389 下线；内网源核对补齐（存档 1 个、`frpc-0.72.0.exe`、3 个启动器版本） | [changes/2026-12-10.md](changes/2026-12-10.md) |
| 2026-12-10 | 内网服务器 / 网络 | **wg 服务器迁到宿舍**：`172.21.17.188` → `192.168.100.14`，原位置换为中转 OpenWrt（`wg.njit-fkcy.top` → `172.21.17.190`）；两跳转发（中转 wrt DNAT→`10.54.181.17`，宿舍 wrt DNAT→`192.168.100.14`），中转 wrt 的 LuCI 迁到 `8080/8443`；内网源同步启动器 **2.3.6 / 479**（`_launcher/v2.3.6` + 清单）；停用 `ddns-go`、`campus-net-guard`、`fix-asymmetric-route`、`wpa_supplicant`、`mua-failover` | [changes/2026-12-10.md](changes/2026-12-10.md) |
| 2026-12-17 | 公网服务器 / 新服务 | **官网机新增 neural-memory 4.65.1 自托管服务端**：`/opt/neural-memory/venv` + systemd `neural-memory.service`（`127.0.0.1:8000`）与 `neural-memory-mcp.service`（`127.0.0.1:8765`，共享 HTTP MCP）+ 数据 `/var/lib/neural-memory`；`https://nmem.njit-fkcy.top`（通配证书，**仅 API Key 鉴权**；dashboard 的 GET 由 nginx 注入 key 公开只读）；MCP 端点 `/mcp`；无 key 401、`X-API-Key` 与 Bearer 均 200、MCP 初始化与 `tools/list` 通过，写入与检索验证通过，测试数据已清理 | [changes/2026-12-17.md](changes/2026-12-17.md) |
| 2026-12-20 | 启动器 / 官网 | **发布 2.3.7 / 480**：启动器内社团徽标更新为官网新版徽标，修复直链下载无超时、协议下载失败仍按成功读取、offline 网络地址被剔除、加载耗时统计与错误报告缺 MC 版本等问题，合并重复实现；GitHub Release（2 资产）、内网镜像（直连 `.14`）、CDN、官网 `/var/www/update` 与清单（wg → www 双源）同步。**官网 2026-12-20 审查修复与 OAuth 统一**：共研空间批量考勤保存、限流器 / SMTP / CSRF 派生统一、后台发布校验顺序修正、`modern_site.Response` 导入修复；OAuth 授权门户复用官网登录弹窗并新增 `/oauth/revoke` 与客户端管理工具。**两站已部署并验证**；本机断网，GitHub 提交经官方服务器 API 完成 | [changes/2026-12-20.md](changes/2026-12-20.md) |
| 2026-12-23 | 官网 / 启动器 | **社团统一身份与功能解锁**：`accounts.sqlite3` 新增解锁/学生认证/官网角色/皮肤来源表，存量账号全部标记 `legacy_full`（正式 50 / 测试 3），新账号绑定正版或学生验证通过二者之一解锁全部功能；注册后引导 + 个人中心上传学生证/学信网截图/录取通知书，服务器不保存图片，调用 DeepSeek `deepseek-flash` 一次性判断（Key 后台可改，存 `$DATA_DIR/student_verify.json` 600）；皮肤可选正版/MUA/上传并用于头像与游戏内；新增 `/api/yggdrasil/*` Yggdrasil 认证/会话/材质服务；下载与社团功能接口加解锁门禁；启动器源码新增「社团账号」登录、正版/MUA 已绑官网自动登录与设备令牌、下载门禁适配（未升版未发布）；两站已部署验证（详见 [changes/2026-12-23.md](changes/2026-12-23.md)） | [changes/2026-12-23.md](changes/2026-12-23.md) |
| 2026-12-26 | 中控 / 官网 / 皮肤站 / 启动器 | **通用中控 `njit-hub` 与 YSM 模型库上线 + 启动器 3.1.0 / 482、3.1.1 / 483 不兼容发布**：www 新增 `njit-hub`（TCP 24443/TLS 长连接 + 本机管理 HTTP 18290，`ysm` 模型下发/授权/预览/AI 审核）与官服模组 `njit-ysm-sync`、皮肤站插件 `njit-ysm`（模型库 `/models`、衣柜选服务器）；启动器新增 `ModHub.vb` 长连接，未读徽章/好友申请与消息页改走中控事件推送（断线回退轮询）；全天代码审查后修复消息页加载竞态、长连接事件防护、推送接口参数校验与令牌校验，发布 3.1.1 / 483（`level=incompatible`；GitHub Release、源码 tag、内网、CDN、官网 `/var/www/update` 与两站 `app.js?v=20261226b`），并完成真实桌面启动器 GUI 实测 | [changes/2026-12-26.md](changes/2026-12-26.md) |
| 2026-12-24 | 官网 / 皮肤站 / 启动器 | **皮肤站入口与门禁 + 启动器 3.0.0 / 481 发布**：官网导航新增「皮肤站」并加学生验证门禁，已验证账号改为手动点击按钮进入，修复返回键残留、启动器登录回跳、会话检查失败误报（`app.js` 版本 `20261224c`）；皮肤站 FontAwesome 改本地托管修复加载慢、修复移动端首页导航栏错位；启动器统一 NJIT OAuth 登录、按验证资格切换皮肤站/官网认证并支持启动热切与设备令牌一致性校验，修复 `NjitAuthMode` 未注册启动崩溃与登录历史越界，重做图标与启动闪屏，新增头像身份小字；随后升版 **3.0.0 / 481** 正式发布：GitHub Release（2 资产）、源码 tag `v3.0.0-source`、内网镜像、CDN、官网 `/var/www/update` 与旧站清单、两站 `app.js`（`20261224d`）/`index.html` 同步；皮肤站新增 MUA 联合认证（Union OAuth）登录入口与自动建号插件（凭据待申请）；方块次元皮肤站接入 MUA Union 成员站（`NJITMC`，官方 `yggdrasil-connect` 6.1.0-0.3.2 + `njit-oauth` 1.0.1 OAuth 桥接，回填 42 个角色 UUID 并同步 Union），官服 MultiYggdrasil 新增 `NjitOfficial` 官网身份后端；皮肤站 Yggdrasil 密码登录改为校验官网账号密码（官网内部校验接口 + 皮肤站中间件接管，不存皮肤站密码）；官服认证源改为三源并发（正版→Union 中心→社区，补丁模组 `njityggauth` 并发 hasJoined 并兼容 Union 公钥字段） | [changes/2026-12-24.md](changes/2026-12-24.md) |

| 2026-12-27 | 官网 / 中控 / DST / 皮肤站 | **统一授权体系部署**：`njit-hub` 扩展平台（组织/服务器/成员/角色/一次性注册码/审计/指令/事件与时长统计，`servers.connect_address`）；`.14` 部署 `dst-agent` + `dst_center_bridge` 统计 Mod，转为 Klei 在线模式（令牌只存服务器）；公网经 www frps 面板新增 4 条 UDP 隧道（5844→10999、5845→27016、5846→11000、5847→27017）+.14 `frpc-dst`，直连 `www.njit-fkcy.top:5844`；官网上线 `/console` 统一授权控制台、`/console/guide` 玩家/服主教程、`/api/dst-activity` + `/dst-activity.js` 合并 DST 游玩动态；皮肤站模型库/详情/上传/衣柜加服主教程与控制台入口并修复 `/models` 500 | [changes/2026-12-27.md](changes/2026-12-27.md) |
| 2026-12-27（更正） | 官网 / 中控 / DST | **DST 公网入口改标准端口（弃用 5840-5860 映射）**：用户放行阿里云安全组 UDP 10999/11000/27016/27017/8766/8767 后，www `frps.toml` allowPorts 追加三段并重启 frps；面板 `tunnels` 表 6 条 `dst-*` 同端口 UDP 隧道（10999/27016/8766/11000/27017/8767）+.14 `frpc-dst` 6 条代理；中控 `connect_address=www.njit-fkcy.top:10999`；两站 `console.html`/`console_guide.html` 文案改标准端口；5844-5847 废弃 | [changes/2026-12-27.md](changes/2026-12-27.md) |

| 2026-12-28 | 官网 / 教程 | **服主接入教程补充「MUA 登录 · 双重验证」与官网登录说明**：`templates/console_guide.html` 步骤 1 提示双重验证；新增 `#mua-2fa` 说明块（本站账号 TOTP 在 MUA OAuth 入口的校验、5 分钟/5 次、信任本设备 30 天、登录态 24 小时、DST 游戏内登录仍需验证码）；两站覆盖并重启 `blockdimension`/`blockdimension-test`，公网两站 `/console/guide` 200 含新文案 | [changes/2026-12-28.md](changes/2026-12-28.md) |

| 2026-12-28 | 官网 / DST Mod | **DST 统计/登录 Mod 接入方式改为创意工坊（教程与控制台同步）**：`console_guide.html` 第 3 步重写为工坊优先（`["workshop-3864374752"] = { enabled = true }`、`ServerModSetup("3864374752")`、不得与旧本地版并存、兼容旧方式说明、玩家删旧本地副本、工坊 2.3.1 超时仍 180 秒而 `.14` 本地已 600 秒）；`console.html` 接入步骤第 1 条同步工坊版；两站部署并重启，公网两站 `/console/guide` 200 含 `workshop-3864374752` | [changes/2026-12-28.md](changes/2026-12-28.md) |

| 2026-12-28 | 组织仓库 / 自开发 Mod | **自开发 Mod / 插件统一建立 GitHub 仓库（8 个）**：`njit-dst-center-bridge`、`njit-dst-agent`、`njit-yggauth-bridge`、`njit-uuid-bridge`、`blessing-skin-njit-oauth`、`blessing-skin-njit-yggdrasil`、`blessing-skin-mua-union-oauth`、`blessing-skin-invitation-codes` 均在 `njit-fkcy` 下新建公开仓库并推送 `main`（各含 README/.gitignore，无凭据入库）；§1.1 仓库总览更新为实测 17 个（原 `njitmc-fkcy` 已不存在）；项目规则 §43 写入长期规则；记忆 MCP 已记录 | [changes/2026-12-28.md](changes/2026-12-28.md) |

**注意**：2026-10-28 及更早的改动不在本仓库，见社团权威档案（本机档案目录 `ai对系统的全局改动及权威索引\`，含档案-01 本机、档案-03 内网 wg、档案-04 官网、档案-05 启动器）。

---

## 五、维护流程

### 每次改动

1. 动手前先在本仓库 `changes/<YYYY-MM-DD>.md` 建文件（一天一份，不存在就创建）。
2. **每完成一个可验证的步骤就追加一行**：`| # | 操作 | 结果与证据 |`。
3. 记录必须含备份文件名与关键验证数据（状态码 / 大小 / sha256 / 日志摘录）。
4. 未推送前不得删除过程记录；失忆时先读这份文件恢复上下文。

### 发布（推送）时

1. 先写「本次概括」：改了什么、影响范围、回滚方式。
2. 再把过程细节压缩为概括 + 关键验证。
3. 把概括同步三处：
   - 本仓库 `changes/<日期>.md`
   - `PCL-NJITMCL/source/docs/`（启动器相关）或 `njitmc-website/docs/`（官网相关）
   - 校内服务器 `wg.njit-fkcy.top:/opt/website/网站/docs/`
4. 在本文件 §四 索引表**新增一行**，指向当天的记录。
5. 同步更新社团权威档案（档案-01/03/04/05 对应章节）。

### 仓库角色变化时

新增 / 改名 / 归档仓库、调整下载源顺序、更换发布工具分发方式 —— 都要更新本文件 §1.1，并在当天 `changes/` 记一条。

### 服务器/基础设施变化时

- 内网 wg 服务器：换 IP、改 nginx 站点、加/停服务器目录、调磁盘或 WireGuard 端口 —— 更新 §1.2。
- 公网服务器：换域名、改中控路径、改更新清单地址 —— 更新 §1.3。
- 新增服务 / 新增关键文件：**同步更新 §1.4 索引表**（这是「内容去哪查」的速查表，不能漏）。
- 本文件里的数字都带采集日期；改动后重跑下面这组命令，按新结果改表。

```bash
# 组织与仓库（需要 token）
curl -s -H "Authorization: Bearer $TOKEN" https://api.github.com/orgs/njit-fkcy/repos?per_page=100&type=all
curl -s -H "Authorization: Bearer $TOKEN" https://api.github.com/repos/njit-fkcy/PCL-NJITMCL/releases?per_page=100

# 更新清单
curl -s https://njitmc.club/update/njitmcl.json          # 期望 version/versionCode/files=9/urls=4
curl -s https://njitmc.club/app.js | grep -o '1\.5\.[0-9]' | sort | uniq -c

# 五源可达性（任一文件）
curl -o /dev/null -w '%{http_code}\n' -r 0-1023 <GitHub 直链>   # 302
curl -o /dev/null -w '%{http_code}\n' -r 0-1023 <中转/内网链接>  # 206

# 内网服务器（宿舍网段）
ssh root@192.168.100.14 'wg show wg0 | grep -c "^peer:"; du -sh /var/www/modpacks /var/www/modpacks/_launcher; ls -1 /var/www/modpacks/_launcher | grep -vc _source; systemctl is-active website natfrp nginx'
```


---

## 六、常见问题

| 问题 | 说明 |
|---|---|
| 为什么记录不按仓库拆？ | 一次改动常跨多个仓库，按日期记录更容易还原当时的完整上下文 |
| 仓库可见性 | 公开仓库，任何人可查看；写入权限仅组织成员。记录里不含凭据，内网 IP 与服务器路径属运维信息 |
| 记录和档案有什么区别？ | 本仓库是**按日期的过程流水**，适合查「某天怎么改的」；社团档案是**按系统的现状说明**，适合查「现在是怎样」 |
| 找不到某次改动 | 先看 §四 索引，再在 `changes/` 里全文搜索关键词（版本号、文件名、服务器名） |
| 某文件/配置/数据在服务器哪里 | 看 **§1.4 资源索引**，它按「想知道/要改什么 → 去哪个路径」组织 |
| 本文件的数字会不会过期？ | 会。每张表都标了采集日期与采集方式；改动后按 §五「服务器/基础设施变化时」的命令重跑并更新 |
| GitHub 仓库描述与最新版本不一致 | 已知：`PCL-NJITMCL` 的仓库描述仍停留在「v1.0.3 ~ v1.5.3」。判断最新版请以 Release / tag / 更新清单为准 |
