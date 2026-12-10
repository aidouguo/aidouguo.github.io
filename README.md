# 抖果 · 永不失联页（GitHub Pages）

抖果短剧（`aidouguo.com`）与抖果游戏（`game.aidouguo.com`）共用的防走丢聚合导航，托管在 GitHub Pages：

**https://aidouguo.github.io/aidouguopage/**

主站 / 游戏站任意一个换域名，访客都能从这个独立托管的页面找回最新地址。

## 目录结构

| 路径 | 作用 | 谁维护 |
| --- | --- | --- |
| `index.html` | 聚合导航首页：短剧 / 游戏两张卡片、「收藏本页地址」、「保存地址为图片」、中 / 英切换。打开时读取 `drama/`、`game/` 子页里内嵌的数据，刷新各站最新地址与备用入口；读不到时显示内置地址 | 手工提交 |
| `drama/index.html` | 短剧站完整防走丢页 | 短剧后台「防走丢 → 一键发布」自动覆盖 |
| `game/index.html` | 游戏站完整防走丢页 | 游戏后台「防走丢 → 一键发布」自动覆盖 |
| `404.html` | 失效深链兜底：自动跳回首页（带 `?from=404`），无 JS 时仍有静态入口 | 手工提交 |
| `.nojekyll` | 让 GitHub Pages 原样输出文件，不走 Jekyll | — |

两个子页都带「防走丢页地址」块：显示并一键复制**本页自身地址**（取后台发布目标填的「页面地址」；
页面被搬到其它地址打开时自动改取当前访问地址），同样出现在「保存地址为图片」导出的卡片里，方便把防走丢页本身也存下来。

页面图标（SVG + 64×64 PNG 兜底）以 data 地址内联在每个 HTML 的 `<head>` 里，不请求站点 `/favicon.ico`——GitHub 项目页的该请求会落到用户站根
`aidouguo.github.io/favicon.ico` 而必然 404。子页图标由两站后台模板（`lostnav_service.py`）带出，聚合首页、`404.html` 手工维护；更换图标时三处同步。

## 启用 GitHub Pages（一次性）

仓库 **Settings → Pages → Build and deployment → Source: Deploy from a branch → 分支 `main` / 目录 `(root)` → Save**，
约 1～3 分钟后 <https://aidouguo.github.io/aidouguopage/> 可访问。之后每次 `git push` 自动更新（Pages 缓存约 10 分钟）。

绑定自己的域名：在根目录加一行域名的 `CNAME`，DNS 加 CNAME 指到 `aidouguo.github.io`，再到 Pages 设置里填自定义域名；
`404.html` 在根路径部署时会自动回落到 `/`。

## 两站后台「防走丢 → 发布目标」配置

| 字段 | 短剧站（`aidouguo.com/#/admin/lostnav`） | 游戏站（后台「防走丢」） |
| --- | --- | --- |
| 类型 | GitHub | GitHub |
| 仓库 | `aidouguo/aidouguopage` | `aidouguo/aidouguopage` |
| 分支 | `main` | `main` |
| 文件路径 | `drama/index.html` | `game/index.html` |
| 页面地址 | `https://aidouguo.github.io/aidouguopage/drama/` | `https://aidouguo.github.io/aidouguopage/game/` |
| 访问令牌 | GitHub fine-grained PAT：仓库选 `aidouguopage`，权限 **Contents: Read and write**（两站可共用一个） | 同左 |

> **文件路径不要填 `index.html`（根）**，那会覆盖聚合首页。首页里的「完整防走丢页 →」固定指向 `drama/` 与 `game/`。

## 换域名后的操作

1. 两站后台各自更新「最新地址」条目 → 点「一键发布」。子页与首页展示的地址同时生效，首页文件不用改。
2. 可选：同步 `index.html` 两张卡片、`404.html` 里的静态兜底地址（搜 `https://aidouguo.com` / `https://game.aidouguo.com`），
   只影响禁用 JavaScript 或子页读取失败时的访客。

## 实现说明

- 全部页面 `noindex`，不进搜索引擎；深色 + 品牌渐变，与各站自带防走丢页同一套视觉令牌。
- 子页 `drama/`、`game/` 由各站后端 `lostnav_service.render_html` 渲染（初始版本即用该模板 + 当时线上配置生成），
  内容包括条目列表、复制、保存图片、备用导航入口。
- 首页脚本只读取子页 HTML 里单行的 `var DATA = {...};` 与 `.ln-nav` 链接（`DOMParser`，不执行子页脚本），只接受 `http(s)://` 地址；
  子页 404、跨域或离线时回落到内置地址，并在卡片角标显示「内置地址」。
- 本仓库为纯静态站，无构建步骤，改完直接提交即可。
