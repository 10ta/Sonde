# Sonde

像探针一样展示几个自用工具上报的状态：**traffic-bot**（各云免费额度与账单）、**cdt-guard**（阿里云 CDT 流量 / 费用熔断）、**cfst-ddns**（优选 IP 的机房与测速）、**warp-keeper**（各台机器 sing-box 的 WARP 出口健康度）。主题沿用 [komari-theme-1999-fork](https://github.com/10ta/komari-theme-1999-fork)。

![preview](docs/preview.png)

- 卡片统一为「厂商 · 名称」（Cloudflare · D1、AWS · CloudFront、AlibabaCloud · CDT…），cdt-guard 的阿里云 CDT 也是同一种样式。每张额度卡片按同一个顺序分三层：
  - **指标**：有额度的量，一条一行：额度条（越线变色、熔断线标记）+ 右边一条小折线「近 7 天的滚动 24 小时用量」（每个整点往前 24 小时用了多少；存储类直接画大小，各 Worker 的 CPU P90 直接画 P90）。纵轴中心是 7 天均值（浅色实线），所以用量再小也看得出起伏；虚线是预算（按月额度均匀用完时每天该用的量；按天重置的用量和存储类是上限），在图外时贴着上 / 下边画，顶上写明当前是预算的几倍；线按每一段对比预算的比例着色（和额度条同一套颜色）；没数据的地方断开，只留一条细点线。悬停看每个整点的数值
  - **明细**（引用块样式，只有这一层用）：组成上面那些数的各部分，每个站点、每个数据库、账单里的每项服务、各 Worker、各地域
  - **状态**：重置时间、日均可用、数据时间、提示
  - 每项一行，放不下显示省略号，点一下展开
- 所有卡片（额度和优选 IP）进同一个瀑布流：列宽不小于 360px，页面越宽列越多，卡片不会被拉宽；每张卡放进当前最矮的一列，同一厂商的几张（Cloudflare 的 CDN / D1 / Workers）尽量排在同一列。没有实例的来源（比如 Lightsail 没开机器、R2 没有存储桶）不显示
- 优选 IP 卡片：机房、测速、榜单（固定 5 行）、7 天曲线（悬停看每小时的值）
- WARP 卡片：所有跑 warp-keeper 的机器汇总在**同一张卡**里，每台一块，有问题的排在最前：状态点、名字、账户（WARP+ 标签）、出口机房和国家；每个栈（v4 / v6）的延迟；近 24 小时每小时一格的色块（绿通、红断、灰无数据）和 24 小时可用率；7 天可用率、换号次数、账户天数、上报时间；有故障时一行原因和持续时间，刚自愈过时一行做了什么。卡头写几台异常。出口 IP 不上报（页面是公开的）
- 页面每 30 秒读一次最新数据（切回页面时立即补读），只替换内容变了的卡片，不重载页面、滚动位置不动。数据是各工具上次上报的结果，页面不能让工具重新测速，所以没有「刷新」按钮
- 来源超过两个上报周期没动静就标成**离线**（比如 cdt-guard 停了，一眼能看到）
- 19 套配色（与 1999 主题相同），手机可用；可以部署在子路径下

## 怎么工作

```
cdt-guard  ─┐   每次运行后 POST 一份 JSON
traffic-bot ├───────────────────────────▶  Worker  /ingest  ──▶  D1（每个来源最新一份 + 8 天每小时历史）
cfst-ddns   │   带上报密钥；失败只记日志               │
warp-keeper─┘
                                                      ▼
                  CF Pages 页面 ┐                /api/status、/api/history
                  Vercel 页面   ┘── 同一份纯静态网页 ──┘
```

- **上报内容已脱敏**，和这几个工具的 Telegram 消息同一套规则：没有 IP、域名、网址、实例 ID（cfst 的 IP 换成机房代码，种子来源只写「种子」）。所以页面是**公开**的，不需要登录。
- **存储用 D1 不用 KV**：KV 免费版每天只能写 1000 次，cdt-guard（5 分钟一次）和 traffic-bot（10 分钟一次）加起来就接近上限；D1 每天可写 10 万行。
- **不用 cron**：过期历史在写入时顺带清理，不占 Cloudflare 账户的免费 cron 名额。
- **读接口的 JSON 在 SQL 里拼**：`/api/status`、`/api/history` 用 D1 的 `json_group_array` / `json_object` 直接拼出整段 JSON，Worker 只拿回一个字符串（SQL 在 D1 执行，不算 Worker 的 CPU；免费版每次调用只有 10ms）。曲线另有三层 5 分钟缓存：浏览器、Worker 实例内存、边缘 Cache API（只在自定义域名上生效）
- 网页没有构建步骤，`web/` 目录原样发布。

```
web/      纯静态页面（index.html / app.js / app.css / theme.css / config.js）
worker/   Worker（src/index.js）+ D1 表结构（migrations/）
init.sh   首次部署 / 换地址 / 换密钥
update.sh 日常更新（和其他项目同一套约定）
```

## 部署

需要：Node.js 20+、`git`、`curl`，一个 Cloudflare 账号。在你自己的电脑或 Debian 服务器上操作都可以（以后更新也在同一台机器上）。

> ⚠️ **影响范围**：会在 Cloudflare 账户里新建一个 Worker（`sonde`）和一个 D1 数据库（`sonde`）。请求计入账户共享的每日 10 万次 Worker 请求额度——这几个工具每天合计几百次上报，加上打开网页时每 30 秒一次读取。

### 1. 部署 API（Worker + D1）

```bash
git clone https://github.com/10ta/Sonde.git && cd Sonde
./init.sh
```

脚本会问：是否继续 → Cloudflare 登录方式（浏览器 / API token），其余全自动：建 D1 并建表、部署 Worker、生成上报密钥、把 API 地址写进 `web/config.js`，最后自检。

- **没有浏览器的服务器**：在 [My Profile → API Tokens](https://dash.cloudflare.com/profile/api-tokens) → Create Token → 模板 **Edit Cloudflare Workers** → 权限里**再加一行 Account · D1 · Edit** → 创建，脚本里选 2 粘贴。
- 配置保存在仓库根目录的 `.sonde.env`（权限 600、已在 `.gitignore` 里），**上报密钥 `INGEST_TOKEN` 也在里面**。
- 跑完按提示把 `worker/wrangler.toml`（database_id）和 `web/config.js`（API 地址）提交推送，这两个都不是机密：

```bash
git add worker/wrangler.toml web/config.js && git commit -m "config: deploy" && git push
```

**建议给 API 绑自己的域名**（`*.workers.dev` 在国内访问不稳定）：控制台 Workers & Pages → `sonde` → Settings → Domains & Routes → Add → Custom domain，比如 `sonde-api.example.com`，然后：

```bash
./init.sh --url https://sonde-api.example.com
```

### 2. 部署网页

同一份代码可以同时部署到 Cloudflare Pages 和 Vercel，每次推送都会自动重新部署。

> ⚠️ 连接 GitHub 时，平台会请求安装它们的 GitHub App。授权页选 **Only select repositories**，只勾这个仓库。

**Cloudflare Pages**：Workers & Pages → Create → **Pages** → Connect to Git → 选本仓库 → Begin setup：

| 项目 | 填写 |
|---|---|
| Production branch | `main` |
| Framework preset | None |
| Build command | 留空 |
| Build output directory | `web` |

**Vercel**：Add New… → Project → 导入本仓库 → Configure Project：

| 项目 | 填写 |
|---|---|
| Framework Preset | Other |
| Root Directory | `web`（点 Edit 选择） |
| Build Command / Output Directory | 都留空 |

部署完打开网址，应该看到「还没有任何上报」。两边都可以在设置里绑自己的域名。

- **子路径**：页面全部用相对路径，放在 `https://example.com/sonde/` 之类的子路径下也能用（比如用自己服务器的 Caddy 托管 `web/` 目录）。
- 临时换 API：网址后加 `?api=https://...`。

### 3. 接入各个工具

这几个工具都在 [scripts-de-moi](https://github.com/10ta/scripts-de-moi) 里，上报功能默认关闭。把 `./init.sh` 最后打印的两行加进各自的配置文件：

```bash
SONDE_URL=https://sonde-api.example.com
SONDE_TOKEN=<.sonde.env 里的 INGEST_TOKEN>
```

| 工具 | 配置文件 | 生效 | 上报时机 |
|---|---|---|---|
| traffic-bot | `/etc/traffic-bot.env` | `systemctl restart traffic-bot` | 启动 15 秒后一次；之后每次告警检查（默认 10 分钟）、`/check`、定时播报 |
| cdt-guard | `/etc/cdt-guard.env` | 下一次检查（5 分钟内） | 每次检查 |
| cfst-ddns | `/etc/cfst-ddns.env` | 下一次测速 | 每次真正测速后（不到时间的空转不报）；来源名 `cfst-ddns:<实例>`，每个实例一张卡。卡片每次都显示当前解析 IP 的延迟、丢包、下载、上传（不是本轮测的标出多久前，如 `3h`）；巡检只测当前 IP，榜单沿用上次复测 / 全量扫描的 |
| warp-keeper | `/etc/warp-keeper.env` | 下一次检查（1 小时内），或手动 `warp-keeper check` | 每次检查（每小时）和 `init` / `renew` / `plus` 之后；来源名 `warp-keeper:<WARP_NAME>`，所有机器汇总在同一张 WARP 卡片里 |

先把这些工具更新到带上报功能的版本：在 scripts-de-moi 里 `sudo ./update.sh`。上报失败（网络不通、密钥不对）只会在日志里留一行警告，不影响它们本来的工作。

装了 cdt-guard 时，traffic-bot 卡片里的「Aliyun CDT」会被隐藏，以 cdt-guard 自己那张更详细的卡片为准。

## 更新

```bash
./update.sh            # 同步代码 → 重新部署 Worker、迁移数据库 → 提交生成的配置 → 推送（网页自动部署）
./update.sh --status   # 只看版本、API 是否在线、各来源最近一次上报
```

和其他项目的 `update.sh` 规则相同：有未提交的改动或本地和远端分叉时直接退出，不提问。

**换上报密钥**：`./init.sh --new-token`，然后把各个工具配置里的 `SONDE_TOKEN` 都改掉（旧密钥立即失效）。

**删掉不再用的来源**（比如 cfst-ddns 去掉或改名了一个实例、一台机器不再跑 warp-keeper）：

```bash
source .sonde.env
curl -X DELETE "$PUBLIC_URL/ingest/cfst-ddns:fastly" -H "Authorization: Bearer $INGEST_TOKEN"   # 没绑域名就用 $WORKER_URL
```

## API

| 方法 | 路径 | 说明 |
|---|---|---|
| `POST` | `/ingest` | 上报，需要 `Authorization: Bearer <INGEST_TOKEN>`。body：`{"source", "ts", "interval", "data", "series"}`，最大 64 KB |
| `DELETE` | `/ingest/<source>` | 删除一个来源的最新状态和历史，需要密钥 |
| `GET` | `/api/status` | 每个来源最新的一份，公开。库里存的就是 JSON 文本，直接拼进响应，不再解析再序列化 |
| `GET` | `/api/history` | 近 8 天每小时的指标值（`series` 里的数字），公开，缓存 5 分钟（Worker 实例内存 + 边缘 Cache API；`workers.dev` 上只有内存这一层起作用）。多留的 1 天给「近 7 天每天的用量」的第一天当起点 |

- `source`：小写字母、数字和 `:_-`，如 `traffic-bot`、`cdt-guard`、`cfst-ddns:cloudflare`、`warp-keeper:bwh-la`
- `interval`：上报方声明的上报间隔（秒），超过两倍间隔加 2 分钟没收到新的就算离线
- `series`：`{指标名: 数值}`，每小时只留最后一个值，用来画曲线和每天的用量
- 网页按 `source` 识别卡片类型；不认识的来源会出现在「其他」里，显示原始 JSON

## 本地开发

```bash
cd worker && npm install
echo 'INGEST_TOKEN=test' > .dev.vars
npx wrangler d1 migrations apply sonde --local
npx wrangler dev                                  # http://127.0.0.1:8787
cd ../web && python3 -m http.server 8080          # 打开 http://127.0.0.1:8080/?api=http://127.0.0.1:8787
```

## 许可

配色与基础样式来自 [komari-theme-1999-fork](https://github.com/10ta/komari-theme-1999-fork)（MIT），字体见 [web/vendor/LICENSES.md](web/vendor/LICENSES.md)。
