# CHQ 智能体实战手册 · 中文 — 从构想到投产

五阶段、十三步，把单个智能体从业务构想推进到大型企业生产环境的参考手册。基于 Anthropic 公开前线工程文章结构化编译，非官方。

## 结构

```
web-public/
├── index.html            # 口令门
├── main.html             # 手册正文（5 阶段 · 13 步 · 6 张重绘示意图）
├── appendix/
│   ├── sources.html      # 一手来源 + 延伸阅读 + 致谢
│   ├── glossary.html      # 中英术语对照表
│   └── legal.html         # 改编、署名与版权边界
├── assets/
│   ├── css/site.css       # CHQ 深色高端母版
│   ├── js/auth.js         # 前端口令门（SHA-256，不落明文口令）
│   ├── js/nav.js          # 目录滚动高亮
│   └── img/               # 本地背景图
├── .nojekyll
└── README.md
```

## 本地预览

用任意静态服务器以 `web-public/` 为根目录启动，打开 `index.html`。口令门沿用 CHQ 统一演示账号；口令在 CHQ 门户入口备忘中维护，不写入本仓。

## 边界

- 正文为编译提炼；图表为重绘示意，非原图。
- 中文基于英文原文独立编译，参考公开译法但不逐字照搬。
- 原作者署名与著作权归原作者及 Anthropic 所有。
- 详见 `appendix/legal.html` 与 `appendix/sources.html`。

## 版权

Copyright © 2026 CHQ Company. All rights reserved.
整理与架构：Richard Chen。
