# 抖果 · 永不失联页（GitHub Pages）

抖果短剧（`aidouguo.com`）与抖果游戏（`game.aidouguo.com`）共用的防走丢聚合导航，托管在 GitHub Pages：

**https://aidouguo.github.io/**（短剧子页 <https://aidouguo.github.io/drama/>，游戏子页 <https://aidouguo.github.io/game/>）

仓库是 `aidouguo/aidouguo.github.io`（用户站），站点直接挂在账号的根域名下；改名前它是项目站 `aidouguo/aidouguopage`，
地址多一层 `/aidouguopage/` 前缀，旧地址的兼容见下文「旧地址 `/aidouguopage/`」。

短剧站 / 游戏站任意一个换域名，访客都能从这个独立托管的页面找回最新地址。

## 备用域名（同一台服务器，独立站点块 + 独立证书）

| 站点 | 主域名 | 备用域名 | 服务器配置 |
| --- | --- | --- | --- |
| 短剧 | `aidouguo.com` | `aidouguo.abrdns.com` | `app.env` 的 `SITE_ADDRESS_ALIAS` → 发布脚本生成 `shared/caddy-sites/main-alias.caddy` |
| 游戏 | `game.aidouguo.com` | `game.aidouguo.abrdns.com` | `game.env` 的 `GAME_SITE_ALIAS` → 发布脚本在 `game.caddy` 追加同名站点块 |

备用域名直接复用正式站点的路由（不是跳转），证书各自签发与续期；主域名不可达（被墙 / 解析故障）时用它访问。
本页的静态兜底（`index.html` 两张卡片、`404.html`、`SITES.*.fallback`）与两站后台的「备用地址」条目都登记了备用域名。
换域名时在两站后台改好条目，再到短剧站后台「防走丢 → 一键发布到两站 + 聚合页」：两站静态页与聚合首页 / 404 页同步更新，本仓库文件不用手改；
仓库里登记的备用域名只是各站后台还没发布过时的初始兜底。
## 发布页镜像（Cloudflare Workers 静态快照）

**https://aidouguo-github-io.aidouguolab.workers.dev/**（子路径 `/drama/`、`/game/` 同构）是本页的只读静态快照镜像（Workers Static Assets）：主站与 GitHub Pages 都不可达时仍可访问。镜像内容随后端发布**间接**更新——它快照的是 GitHub Pages 的内容，本仓库 push 后何时刷新取决于该镜像工程自己的 GitHub 部署管线。

镜像地址登记在两站部署配置 `LOSTNAV_MIRROR_URLS`（`app.env` / `game.env`）：两站防走丢页 / 聚合首页 / 404 会把它作为「发布页镜像」条目自动带上（与备用域名同机制，改环境变量即生效，无需后台录入）；本页 `index.html` 通知区的镜像行是仓库内的初始兜底。
## 目录结构

| 路径 | 作用 | 谁维护 |
| --- | --- | --- |
| `index.html` | 聚合导航首页：短剧 / 游戏两张卡片、「收藏本页地址」、「保存地址为图片」、中 / 英切换。打开时读取 `drama/`、`game/` 子页里内嵌的数据，刷新各站最新地址与备用入口；读不到时显示两站后台最近一次发布的地址，没发布过则显示内置地址 | 手工提交（地址槽位由后台自动改写） |
| `drama/index.html` | 短剧站完整防走丢页 | 短剧后台「防走丢 → 一键发布」自动覆盖 |
| `game/index.html` | 游戏站完整防走丢页 | 游戏后台「防走丢 → 一键发布」自动覆盖 |
| `404.html` | 失效深链兜底：子页深链回对应子页（`/drama/** → /drama/`），其余自动跳回首页（带 `?from=404`）；带旧仓库名前缀的地址改写到新地址；无 JS 时仍有静态入口 | 手工提交（两站地址槽位由后台自动改写） |
| `.nojekyll` | 让 GitHub Pages 原样输出文件，不走 Jekyll | — |

两个子页都带「防走丢页地址」块：显示并一键复制**本页自身地址**（取后台发布目标填的「页面地址」；
页面被搬到其它地址打开时自动改取当前访问地址），同样出现在「保存地址为图片」导出的卡片里，方便把防走丢页本身也存下来。

页面图标（SVG + 64×64 PNG 兜底）以 data 地址内联在每个 HTML 的 `<head>` 里，不请求站点 `/favicon.ico`——GitHub 项目页的该请求会落到用户站根
`aidouguo.github.io/favicon.ico` 而必然 404。子页图标由两站后台模板（`lostnav_service.py`）带出，聚合首页、`404.html` 手工维护；更换图标时三处同步。

## 启用 GitHub Pages（一次性）

只有名为 `<用户名>.github.io` 的仓库（用户站）才能占用 `https://aidouguo.github.io/` 根路径；普通仓库只能得到
`https://aidouguo.github.io/<仓库名>/` 的项目站地址，根路径访问始终 404。

仓库 **Settings → Pages → Build and deployment → Source: Deploy from a branch → 分支 `main` / 目录 `(root)` → Save**，
约 1～3 分钟后 <https://aidouguo.github.io/>、<https://aidouguo.github.io/drama/>、<https://aidouguo.github.io/game/> 可访问。
之后每次 `git push` 自动更新（Pages 缓存约 10 分钟）。

绑定自己的域名：在根目录加一行域名的 `CNAME`，DNS 加 CNAME 指到 `aidouguo.github.io`，再到 Pages 设置里填自定义域名；
`404.html` 在根路径部署时自动按 `/` 作为站点根。

## 两站后台「防走丢 → 发布目标」配置

| 字段 | 短剧站（`aidouguo.com/#/admin/lostnav`） | 游戏站（后台「防走丢」） |
| --- | --- | --- |
| 类型 | GitHub | GitHub |
| 仓库 | `aidouguo/aidouguo.github.io` | `aidouguo/aidouguo.github.io` |
| 分支 | `main` | `main` |
| 文件路径 | `drama/index.html` | `game/index.html` |
| 页面地址 | `https://aidouguo.github.io/drama/` | `https://aidouguo.github.io/game/` |
| 访问令牌 | GitHub fine-grained PAT：仓库选 `aidouguo.github.io`，权限 **Contents: Read and write**（两站可共用一个） | 同左 |

> **文件路径不要填 `index.html`（根）或 `404.html`**，那会覆盖聚合首页 / 404 页。首页里的「完整防走丢页 →」固定指向 `drama/` 与 `game/`。

### 聚合首页 / 404 页的地址槽位（后台自动改写）

短剧站后台「防走丢 → 一键发布到两站 + 聚合页」会把两站条目（按后台配置的最新地址 / 备用地址 / 公众号等）写进本仓库的：

| 文件 | 槽位 | 作用 |
| --- | --- | --- |
| `index.html` | `/*__DG_LOSTNAV_HUB_DATA_BEGIN__*/ … /*__DG_LOSTNAV_HUB_DATA_END__*/`（`var DG_LOSTNAV_HUB = {…};`） | 页面打开时先读这段数据；子页读取失败时卡片显示其中的地址，并标注「更新于 …」。子页读取成功仍优先用子页数据 |
| `404.html` | `<!--__DG_LOSTNAV_HUB_DRAMA_BEGIN__--> … _END__`、`<!--__DG_LOSTNAV_HUB_GAME_BEGIN__--> … _END__` | 失效深链兜底页里的两站入口列表（无 JS 也生效） |

只改写 `BEGIN` / `END` 标记之间的内容，其余部分仍手工维护；**不要手改或删除这对标记**，缺失时后台发布会报「槽位缺失」。
槽位没有数据（后台从未发布过）时，页面沿用文件里硬编码的地址，与改造前一致。

GitHub 仓库改名（如 `aidouguopage` → `aidouguo.github.io`）后不必手动改这里的仓库与页面地址：两站后台点「一键发布」时，
后端会先向 GitHub 查询仓库的当前名称，发现与发布目标里填的不一致就自动改写目标（仓库名 + 按 GitHub Pages 规则推导的页面地址：
项目站 → 用户站去掉 `/<仓库名>/`，用户站 → 项目站补上），再按新地址渲染子页，并把「仓库已更名：旧 → 新；发布页地址已更新为 …」写进发布历史与操作日志。
令牌是按仓库 ID 授权的 fine-grained PAT，改名后仍然有效，不用重发；若令牌查不到仓库（返回非 200），按未更名处理，不阻断发布。

## 换域名后的操作

1. 两站后台各自更新地址条目 → 在短剧站后台「防走丢 → 一键发布到两站 + 聚合页」（也可在游戏站后台点同名按钮，地址配置汇总到短剧站后生效）。
   两站静态页、聚合首页与 404 页同步更新，本仓库文件不用改。
2. 仅在还没启用后台发布目标、手工维护本仓库时：同步 `index.html` 两张卡片、`404.html` 槽位里的地址（搜 `https://aidouguo.com` / `https://game.aidouguo.com`）。

## 旧地址 `/aidouguopage/`（项目站时期的地址）

GitHub 对改名的仓库只转发仓库网页与 git 地址，**不转发旧的 Pages 地址**；改名后访问 `https://aidouguo.github.io/aidouguopage/…`
会落到用户站的 `404.html`，由它改写后再跳转（页面带 `noindex`，不影响搜索引擎）：

| 访问的旧地址 | 跳转到 |
| --- | --- |
| `https://aidouguo.github.io/aidouguopage/drama/…` | `https://aidouguo.github.io/drama/` |
| `https://aidouguo.github.io/aidouguopage/game/…` | `https://aidouguo.github.io/game/` |
| `https://aidouguo.github.io/aidouguopage/…`（其余） | `https://aidouguo.github.io/?from=404` |

`404.html` 不写死站点根：不带旧前缀的失效地址一律按根路径部署处理；带旧前缀的先探测 `/aidouguopage/` 是否仍是站点根
（项目站还在就留在 `/aidouguopage/` 内跳转），再决定改写到 `/` 还是留在旧路径。同一标签页自动跳回首页后仍是 404 时不再重复跳
（sessionStorage 标记，首页加载时清除），避免循环；跳转始终保留卡片上的静态入口。

两站的子页文件（`drama/index.html`、`game/index.html`）由各站后台生成；本次改名后子页里内嵌的「防走丢页地址」已直接改为新地址
（页面运行时显示的本来就是当前访问地址），之后由后台「一键发布」重新生成时，写入发布目标里登记的页面地址。
两站后台是否已启用发布目标以各站后台「防走丢」页显示为准；没有启用时子页在本仓库直接维护即可，要交给后台接管，按上文表格各加一条目标。

- 本地克隆的 `origin` 建议改成新地址：`git remote set-url origin git@github.com:aidouguo/aidouguo.github.io.git`（旧地址经 GitHub 转发仍可用）。
- **不要再新建名为 `aidouguopage` 的仓库**：GitHub 对改名仓库的转发、两站后台的「改名自动跟随」（按旧名查到新名）都依赖旧名指向本仓库，复用旧名会让两者失效。

## 实现说明

- 全部页面 `noindex`，不进搜索引擎；深色 + 品牌渐变，与各站自带防走丢页同一套视觉令牌。
- 子页 `drama/`、`game/` 由各站后端 `lostnav_service.render_html` 渲染（初始版本即用该模板 + 当时线上配置生成），
  内容包括条目列表、复制、保存图片、备用导航入口。
- 首页脚本只读取子页 HTML 里单行的 `var DATA = {...};` 与 `.ln-nav` 链接（`DOMParser`，不执行子页脚本），只接受 `http(s)://` 地址；
  子页 404、跨域或离线时回落到 `DG_LOSTNAV_HUB` 槽位里的地址（两站后台最近一次发布的条目，角标「内置地址」，提示写明「先显示两站后台最近一次发布的地址」），
  槽位为空时回落到文件里硬编码的内置地址。
- `DG_LOSTNAV_HUB` 槽位与 `404.html` 的两站地址槽位由短剧站后端 `lostnav_hub` 经 GitHub 接口改写（见上文「地址槽位」），推送即生效，不走代码发布。
- GitHub Pages 子页响应带 `Cache-Control: max-age=600`；首页读取时使用 `cache: 'no-store'` 并附加每次加载不同的 `_` 查询参数，
  同时绕过浏览器与 CDN 的旧子页缓存。该参数只用于子页数据读取，不会改写站内配置或发布目标。
- 本仓库为纯静态站，无构建步骤，改完直接提交即可。
