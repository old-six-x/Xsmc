# XSMC 主城服 · 官方网站

Java 版 Minecraft 生存服 **XSMC 主城服**（Fabric 1.21.11）的静态官网。

纯 HTML，CSS 与 JS 全部内联在每个页面里，**没有任何构建步骤和外部依赖**——下载下来双击 `index.html` 就能离线浏览。

## 页面结构

| 文件 | 内容 |
| --- | --- |
| `index.html` | 首页：服务器状态、主城概览、入口导航 |
| `world.html` | 世界导览：主城全景、创世神塔五层结构、水系与领地 |
| `play.html` | 进服指南：Java 21、版本、服务器地址、连不上排查 |
| `mods.html` | 模组与资源：服务端 12 项已装组件 + 客户端可选优化 + 三方站点外链 |
| `shop.html` | 商店价格查询：ClassicGUIShop 全量 1522 件商品的买入/卖出价，支持搜索与分类筛选 |
| `rules.html` | 服务器规则 |
| `news.html` | 公告与更新 |
| `about.html` | 关于与版权声明 |
| `主城-3D.html` | 主城 3D 沙盘（WebGL，单文件，右下角可返回官网） |
| `assets/` | 站点配图：夜景全景、白天全景、神塔竖版 |

## 本地预览

直接双击 `index.html`。需要本地服务器时：

```bash
python -m http.server 8080
# 打开 http://localhost:8080
```

## 数据来源

页面里的事实全部来自服务器实机配置，不是凭原版经验推测：

- 商店价格 —— `/opt/minecraft/config/guishop/shops.json`（手动导出后内嵌进 `shop.html`）
- 模组清单 —— `/opt/minecraft/mods` 目录实际文件
- 主城坐标、领地范围、塔层高 —— Flan 领地配置与存档体素
- 风景图 —— 由服务器最新 region 文件渲染生成，非游戏内截图

商店页内嵌的是导出时点的快照，**管理员改价后不会自动同步**，以游戏内 `/shop` 为准。

## 部署

站点是纯静态目录，两种方式都可用：

1. **Cloudflare Pages**：连本仓库，构建命令留空，输出目录 `/`
2. **GitHub Pages**：Settings → Pages → Deploy from a branch → `main` / `/ (root)`

## 说明

- MC百科、CurseForge、Modrinth 均为外链，第三方站点禁止 iframe 内嵌
- 在线人数、TPS 等动态数据当前为静态描述，接后端后可改为实时
- 站点不收集任何访客数据，无统计脚本、无 Cookie
