# Steam 数据看板 · 文档中心

集中存放 Steam 数据看板的**可交互原型**与**需求文档**，按类型分目录管理。每个目录下各有一份单文件 HTML，图片全部内联，**双击即可离线打开**。

## 在线预览

启用 GitHub Pages 后访问：`https://cinochen.github.io/steam-data-dashboard/`

| 入口 | 路径 | 内容 |
|---|---|---|
| 文档中心 | `/` | 导航首页，两张卡片分别进入下方两份文档 |
| 数据平台原型 | `/docs/dashboard/` | Steam 数据看板（6 个页面） |
| 需求文档 PRD | `/docs/prd/` | Steam 数据看板 · 需求文档 V1.0 |

## 目录结构

```
.
├── index.html                  文档中心入口（只做导航）
├── docs/
│   ├── dashboard/index.html    数据平台原型（单文件，约 245 KB）
│   └── prd/
│       ├── index.html          需求文档（单文件，约 100 KB）
│       └── docs-assets/        文档内嵌截图（54 张）
└── .github/workflows/pages.yml GitHub Pages 自动部署
```

## 数据平台原型

6 个页面：数据总览、Steam 原始数据、雷神 x Steam 数据、NN x Steam 数据、YoPlay x Steam 数据、游戏专题分析。

- 登录页账号 `admin` / 密码 `steam2026`（已预填，直接点「登录」即可）
- 右上角头像可展开菜单：修改密码 / 退出登录
- 支持 URL hash 深链：`#overview` `#raw` `#accel` `#nn` `#yoplay` `#game`

## 需求文档

14 章标准 PRD，覆盖：文档信息、产品概述、需求范围、数据与口径基础、全局功能、登录与账号、6 个页面的功能需求、数据接入与接口要求、风险与口径确认结果。

文档顶部提供「产品 UI 体验」入口，可直接跳转到对应原型页面。

## 说明

- 两个 HTML 均为**零依赖单文件**，样式与脚本全部内联，不加载任何外部资源
- 页面数据为演示数据，接入真实接口后需替换
- 需求文档中的截图存放在 `docs/prd/docs-assets/`，与文档同目录引用
