# 三乄言（sanyan）引导页

> 用代码表达言语的魅力，用代码书写山河的壮丽。

一个使用原生 HTML / CSS / JavaScript 搭建的个人引导页与主页，采用玻璃拟态与响应式设计，可直接部署到 GitHub Pages。

- 在线访问：[三言.中国](https://xn--ehqv57l.xn--fiqs8s/)（GitHub Pages：[sanyanla.github.io/sanyan](https://sanyanla.github.io/sanyan/)）
- 仓库地址：[sanyanla/sanyan](https://github.com/sanyanla/sanyan)
- 更新记录：[三乄言引导页更新日志](三乄言引导页更新日志.txt)

## 特性

- **个人主页**：头像、个人介绍、说说、随机一言、技能/“战斗力”进度条
- **社交入口**：微信、QQ 联系方式卡片与弹窗
- **响应式布局**：桌面端左侧主内容 + 右侧 360px 侧栏，小屏自动变为单列；导航针对小屏做了适配
- **视觉风格**：毛玻璃卡片、悬浮玻璃导航、渐变文字、Hover 抬升、头像呼吸光环、进度条微动效、页面渐入
- **小组件**：当前时间、天气（第三方 iframe）
- **装饰效果**：背景图、樱花飘落、鼠标粒子跟随等
- **其他页面**：我的网站（`sites.html`）、友链（`youlink.html`）、带小恐龙游戏的 404 页
- **可访问性**：在 `prefers-reduced-motion` 下自动关闭或降低动画

## 技术栈

- 原生 HTML5 + CSS3 + JavaScript
- **无构建工具、无包管理器依赖**，静态文件直接运行
- 本地第三方组件：MDUI、SweetAlert、cursor-effects（Fairy Dust Cursor）
- 部分天气、音乐、一言、背景与图标资源通过外部服务加载

## 目录结构

```text
.
├── index.html                # 主页（左右布局合并版本）
├── sites.html                # “我的网站”站点导航
├── youlink.html              # 友链页
├── zuoce.html / youce.html   # 旧版左右分栏页面（保留）
├── 404.html                  # 404 页（内置离线小恐龙游戏）
├── css/
│   ├── style.css             # 主样式
│   └── mdui.min.css          # MDUI 本地样式
├── js/
│   ├── mdui.min.js           # MDUI 本地脚本
│   ├── sweetalert.min.js     # SweetAlert 本地脚本
│   ├── dtimetime.js          # 时钟
│   ├── timeinfo.js           # 时间相关脚本
│   ├── mouse_slide.js        # 鼠标粒子效果（cursor-effects）
│   └── ...                   # 其他历史/辅助脚本
├── Image/                    # 图片、二维码等素材
├── favicon.ico
├── CNAME                     # 自定义域名（三言.中国）
├── 三乄言引导页更新日志.txt
├── LICENSE
└── README.md
```

## 本地预览

可以直接打开 `index.html`。为了外部 iframe、脚本和相对路径表现正常，更推荐启动一个本地静态服务器：

```bash
python3 -m http.server 8080
# 然后打开 http://localhost:8080/
```

## 部署

这是一个纯静态项目，不需要构建。

1. 推送到 GitHub 后，在仓库的 **Settings → Pages** 中选择 `main` 分支；
2. 仓库里的 `CNAME` 已指向自定义域名 `三言.中国`；
3. 如果不使用自定义域名，删除或修改 `CNAME` 即可。

## 自定义

- 个人资料、社交弹窗、技能进度：`index.html`
- 站点导航：`sites.html`
- 友链：`youlink.html`
- 整体样式：`css/style.css`
- 更新记录：`三乄言引导页更新日志.txt`

> 二次使用时请注意替换原站长的头像、联系方式、备案信息等内容，并保留本项目的来源与第三方许可说明。

## 外部依赖

以下功能依赖第三方服务或外部资源，能否加载取决于网络与对方服务状态：

- 天气组件：第三方天气 iframe
- 随机一言：[Hitokoto](https://hitokoto.cn/)
- 音乐播放器、樱花飘落等：外部脚本
- 部分头像、背景、图标与字体：外部资源
- 404 页中的小恐龙游戏：来源于 Chromium 离线页面

## 致谢与来源

- **小宜技术猫**：早期基础源码与设计致敬（[相关页面](https://www.azpay.cn/post/246.html)）
- **一笑倾城**：早期版本的共同修改者
- **sanyanla**：当前维护与后续改造
- **MDUI**：<https://github.com/zdhxiong/mdui>（MIT）
- **SweetAlert**：<https://github.com/t4t5/sweetalert>（MIT）
- **cursor-effects**：<https://github.com/tholman/cursor-effects>（README 标明 MIT）
- **Chromium 离线页**：<https://github.com/chromium/chromium>（BSD 风格许可）

## 开源协议

本仓库中由 **sanyanla 原创的代码、样式与文档**采用 **GNU Affero General Public License v3.0（AGPL-3.0-only）**，详见 [LICENSE](LICENSE)。

AGPL-3.0 是带有网络使用条款的强 copyleft 许可：如果你修改本项目后通过网站或其他网络服务向用户提供，需要向这些用户提供对应的完整源码。当前仓库已公开在 GitHub，可直接获取源码；建议部署时在页面上保留本仓库链接。

许可范围说明：

- 项目内第三方库（MIT 等）与 AGPL-3.0 兼容，但其版权与许可声明仍需保留；
- 第三方库、外部服务、图片/图标/字体等素材，归各自作者或服务提供方所有；
- 更新日志中提到的早期基础源码与共同修改部分（小宜技术猫、一笑倾城），其授权情况请以原作者为准；
- 如需将**整个仓库**以 AGPL-3.0 再分发，或希望整库都完整适用 AGPL，建议先确认相关早期作者的许可，或替换掉相应部分。

Copyright (c) 2024-2026 sanyanla

## 反馈

欢迎提交 Issue 或 Pull Request：<https://github.com/sanyanla/sanyan>
