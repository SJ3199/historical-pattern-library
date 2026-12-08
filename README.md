# 历史纹样图库 · Historical Pattern Library

> 收录世界各地历史上的重复性纹样：每一件都有出处，每一幅都能无缝平铺。
> A museum-style library of repeating patterns from world history — every pattern sourced, every tile seamless.

**在线访问 Live site：** https://sj3199.github.io/historical-pattern-library/
**仓库 Repository：** https://github.com/SJ3199/historical-pattern-library

---

## 这是什么 What is this

历史纹样图库是一个单页网站，收录 **58 种**来自世界各地的历史重复纹样，覆盖 **9 个地区**：

| 地区 Region | 数量 |
| --- | ---: |
| 中国 | 14 |
| 日本 | 8 |
| 伊斯兰世界 | 7 |
| 印度·东南亚 | 7 |
| 希腊·罗马 | 6 |
| 凯尔特·欧洲 | 6 |
| 非洲 | 4 |
| 美洲 | 4 |
| 埃及·地中海 | 2 |

其中有中国的回形纹、云雷纹、宝相花、凤鸟纹，日本的青海波、樱花、鹤纹，希腊回纹，摩洛哥瓷砖，伊斯兰藤蔓，印度莲花，非洲织物，凯尔特结，美洲阶梯纹，埃及圣甲虫等等——不只有线条几何，也有花草、云纹、动物等形象纹样。

## 能做什么 Features

- **藏品网格**：编号 No.001–058，大图 / 小图切换，按地区、类型、标签筛选，支持关键词搜索与排序
- **深色展厅首屏**：五件展品轮换展示，纹样带缓漂，配三条策展观看线索
- **纹样详情**：无限无缝平铺大图、单个单元图、历史背景与载体说明、同地区推荐、键盘翻页
- **平铺工坊**：调节平铺大小，7 套配色方案或自定义颜色，一键复制色值
- **下载**：单元 SVG、平铺 SVG、PNG 或直接复制 SVG 代码；下载的 SVG 内嵌出处
- **地区索引**：按地区漫游全部藏品
- **来源与尊重**：设「来源与依据」专章，每个纹样都附可核查的来源链接

## 来源与尊重 Sources & respect

**所有的纹样都有来源链接，不是凭空想象、凭空捏造和绘制的。**

- 58 种纹样全部附有可核查的来源链接（维基百科、剑桥菲茨威廉博物馆、上海市绿化和市容管理局等公开资料）。
- 详情页设「来源与依据」，明确说明：页面图形是**依据历史母题的矢量复绘**，**不是文物原件**；下载的 SVG 内嵌出处，也可一键复制出处标注。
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

- 单文件静态网站：`index.html` 一个文件即全部内容，无构建步骤、无后端、无追踪。
- 所有纹样均为手写 SVG 矢量绘制，可无限缩放；平铺预览由 CSS / SVG 无缝平铺实现。
- 页面字体使用 Google Fonts（Noto Serif SC、Noto Sans SC、EB Garamond），离线打开时自动回退到系统字体，不影响使用。
- `.nojekyll` 文件用于让 GitHub Pages 按原样发布本站（不经过 Jekyll 处理）。

## 版本历史 Version history

- **v2.0（2026-12-09）博物馆风格重新设计**：对照大都会艺术博物馆（The Met）藏品检索页与 V&A 藏品页的语言重构——深色展厅首屏、三条策展线索、说明牌式藏品档案、地区索引与「来源与尊重」专章；58 种纹样全部新增可核查来源链接；新增同地区推荐与键盘翻页。
- **v1.0（2026-12-09）初版图库**：58 种世界历史纹样的小方块网格展示，按地区、类型、标签筛选与关键词搜索，详情页无缝平铺预览、7 套配色、SVG / PNG 下载。

完整记录见 [CHANGELOG.md](CHANGELOG.md)。

## 许可证 License

- **纹样本身**：均为历史上流传的公共领域母题（public-domain historical motifs），不受现代版权保护；使用时请按页面标注注明来源与出处。
- **本站代码与设计**：采用 [MIT License](LICENSE) 开源；使用、修改与再发布时请保留原作者信息，并为纹样保留出处标注。

---

*让历史的纹样，继续在今天被使用。May the patterns of history keep being used today.*
