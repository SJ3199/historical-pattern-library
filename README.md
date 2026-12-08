# 历史纹样图库 · Historical Pattern Library

> 这里只留下八种。不是因为世界只有八种，而是因为这八种，我们能把实物照片放在重绘旁边，一笔一笔对给你看——轮廓从哪里来，结构怎样成立，哪里被我们简化了，都不藏着。
> Only eight patterns remain — not because the world has only eight, but because for these eight we can put the photograph beside the redraw and show you, stroke by stroke, where each outline came from.

**在线访问 Live site：** https://sj3199.github.io/historical-pattern-library/
**仓库 Repository：** https://github.com/SJ3199/historical-pattern-library

---

## 这是什么 What is this

历史纹样图库是一个单页网站，收录 **8 种**有真实实物照片依据的历史重复纹样。每一種都经过三步对照：

1. **① 实物照片** — 真实文物 / 建筑 / 织物的照片，附来源链接
2. **② 轮廓描摹** — 从照片识别出的重复单元与母题轮廓，只留线条
3. **③ 无缝重绘** — 按轮廓结构上色并平铺，边缘自然衔接，可下载无缝 SVG

宁缺毋滥：没有照片证据的纹样不收。

| # | 纹样 Pattern | 地区 / 出处 Region | 实物照片来源 Photo source |
| --- | --- | --- | --- |
| 1 | 八角格锦纹 | 东亚织锦残片 | 大都会艺术博物馆 The Met（DP11804） |
| 2 | 青海波 | 日本 | 大都会艺术博物馆 The Met（DP11429） |
| 3 | 回纹马赛克 | 古罗马 | Wikimedia Commons，米兰考古博物馆罗马马赛克 |
| 4 | 泽利季星纹瓷砖 | 摩洛哥 · 马拉喀什 | Wikimedia Commons，本·优素福神学院马赛克 |
| 5 | 叙利亚釉下彩瓷砖 | 叙利亚 · 17 世纪上半叶 | 大都会艺术博物馆 The Met（447609） |
| 6 | 阿祖莱茹瓷砖 | 葡萄牙 · 里斯本 | Discover Portugal，阿祖莱茹博物馆 |
| 7 | Kawung 蜡染纹 | 印度尼西亚 · 爪哇 | Wikivoyage，Kawung 蜡染纹 |
| 8 | 肯特布条纹块 | 加纳 · 阿散蒂 | 史密森尼学会 Smithsonian，肯特布展览 |

## 能做什么 Features

- **实物对照首屏**：大图是实物照片，右下角压着按照片重构的平铺
- **三步对照详情**：实物照片 → 轮廓描摹 → 无缝重绘，并列对照；附证据说明与简化之处
- **筛选与搜索**：按地区 / 类型筛选，关键词搜索
- **平铺工坊**：调节平铺大小，切换配色或自定义颜色
- **下载**：单元 SVG、平铺 SVG、PNG，或复制 SVG 代码；下载的 SVG 内嵌出处说明
- **版式与文案**：按艺术作品集重做，排版、动效、交互与文字全部重写

## 来源与尊重 Sources & respect

**所有的纹样都有真实实物照片与来源链接，不是凭空想象、凭空捏造和绘制的。**

- 8 种纹样每种都附真实实物照片（页面内嵌）与可核查的来源链接（大都会艺术博物馆、Wikimedia Commons、史密森尼学会等公开资料）。
- 重绘**依据照片轮廓与空间结构重构**：先从照片识别重复单元与母题轮廓，再按结构上色平铺；简化之处在页面中有说明。
- 页面图形是**依据实物照片重构的矢量复绘**，**不是文物原件**；下载的 SVG 内嵌出处，也可一键复制出处标注。
- 目标是尊重历史、还原历史、保留人类共同的历史遗产，同时呈现美学。

## 本地打开 Run locally

不需要安装任何东西，下载或克隆本仓库后，直接用浏览器打开 `index.html` 即可：

```bash
git clone https://github.com/SJ3199/historical-pattern-library.git
cd historical-pattern-library
open index.html   # 或直接双击 index.html
```

也可以用任意静态服务器：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 技术说明 Technical notes

- 单文件静态网站：`index.html` 一个文件即全部内容，无构建步骤、无后端、无追踪；8 张实物照片以 base64 内嵌在文件内，离线也能打开。
- 所有重绘均为手写 SVG 矢量绘制，可无限缩放；平铺预览由 CSS / SVG 无缝平铺实现。
- 页面字体使用 Google Fonts（Noto Serif SC、Noto Sans SC、EB Garamond），离线打开时自动回退到系统字体，不影响使用。
- `.nojekyll` 文件用于让 GitHub Pages 按原样发布本站（不经过 Jekyll 处理）。

## 版本历史 Version history

- **v3.0（2026-12-09）证据版重做**：从 58 种缩减为 8 种，每种都有真实实物照片与来源链接；重绘按照片轮廓与空间结构重构，附三步对照（实物照片 → 轮廓描摹 → 无缝重绘）；版式与文案按艺术作品集重做。
- **v2.0（2026-12-09）博物馆风格重新设计**：对照大都会艺术博物馆（The Met）藏品检索页与 V&A 藏品页的语言重构——深色展厅首屏、三条策展线索、说明牌式藏品档案、地区索引与「来源与尊重」专章；58 种纹样全部新增可核查来源链接；新增同地区推荐与键盘翻页。
- **v1.0（2026-12-09）初版图库**：58 种世界历史纹样的小方块网格展示，按地区、类型、标签筛选与关键词搜索，详情页无缝平铺预览、7 套配色、SVG / PNG 下载。

完整记录见 [CHANGELOG.md](CHANGELOG.md)。

## 许可证 License

- **纹样本身**：均为历史上流传的公共领域母题（public-domain historical motifs），不受现代版权保护；使用时请按页面标注注明来源与出处。实物照片的版权与授权以各自来源机构的说明为准。
- **本站代码与设计**：采用 [MIT License](LICENSE) 开源；使用、修改与再发布时请保留原作者信息，并为纹样保留出处标注。

---

*纹样有据，八种纹样 · 每种附实物照片与来源。重绘为无缝平铺 SVG · 结构源于照片，简化之处皆有说明。*
