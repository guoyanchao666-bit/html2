# html2

三个**打开浏览器就能看**的小作品：一棵粒子圣诞树、两朵手势粒子花、一份数学课件。

全部为零构建的纯静态资源——没有后端、没有数据库、没有追踪、没有 npm 依赖需要安装。

**👉 在线总入口：<https://guoyanchao666-bit.github.io/html2/christmas-tree.html>**

---

## 目录

| 作品 | 在线地址 | 形态 | 需要摄像头 |
| --- | --- | --- | --- |
| 🎄 星光圣诞 | [christmas-tree.html](https://guoyanchao666-bit.github.io/html2/christmas-tree.html) | 单文件 HTML，离线可用 | 否 |
| 🌸 手控粒子花 | [particle-flowers/](https://guoyanchao666-bit.github.io/html2/particle-flowers/) | 静态子站点（含 vendor） | 是（可降级手动） |
| 📄 隐零点估算 | [隐零点估算_可视化讲解.html](https://guoyanchao666-bit.github.io/html2/%E9%9A%90%E9%9B%B6%E7%82%B9%E4%BC%B0%E7%AE%97_%E5%8F%AF%E8%A7%86%E5%8C%96%E8%AE%B2%E8%A7%A3.html) | 单文件 HTML，离线可用 | 否 |

---

## 🎄 星光圣诞 · 融合版

> 极光冰湖上，一颗会弹跳的星星用星尘一笔一笔画出圣诞树；你可以在右侧「定制」抽屉里换色、换树顶、调辉光与飘雪，最后填上「To 某某某」，把这份心意保存成 HTML 直接发给对方。

| 项目 | 说明 |
| --- | --- |
| 画面 | WebGL2 粒子圣诞树 + Canvas2D 自动回退；极光、冰湖、丝带螺旋、树冠生长时间轴 |
| 操作界面 | 右滑定制抽屉：6 套预设配色、自由取色、色彩混合、辉光/闪烁/极光明暗、树顶造型、挂件与飘雪三档 |
| 心意 | 「To · 收件人」默认「特别的你」，留空自动隐藏；展示模式（`H` 键）纯净观看 |
| 互动 | 左右拖动跟手旋转树；`R` 或底部「开始演出」重播；`空格` 暂停；`H` 纯净展示；照片星环、本地背景音乐 |
| 导出 | 「保存定制 HTML」把配色、照片、音乐、收件人一起打包成单文件，发给谁都能直接打开 |

**建议横屏观看**，页面保留原作 16:9 构图，竖屏时上下留黑不裁切。

- 单文件体积 200,933 字节，无 CDN、无外部字体、无网络请求。
- 详细功能清单、限制与审查坐标见 [docs/christmas-tree.md](docs/christmas-tree.md)。
- 版本谱系（融合版 → 心意版 → 跟手修正版）见 [CHANGELOG.md](CHANGELOG.md)。

---

## 🌸 手控粒子花 · 粒子花谱

两朵由摄像头手势驱动的 GPU 粒子花，共用一套 WebGL 运行时。

| 版本 | 说明 | 进入 |
| --- | --- | --- |
| 花信 | 粉玫瑰：握拳收成花苞，张开散作星场 | [versions/rose/](particle-flowers/versions/rose/) |
| 莲境 | 八万粒子莲花：握拳收拢，张开铺成一池 | [versions/lotus/](particle-flowers/versions/lotus/) |

```bash
# 从仓库根目录起服务（浏览器禁止 file:// 加载 ESM 模块）
python3 -m http.server 8080
# 打开 http://localhost:8080/particle-flowers/
```

- 摄像头只在本地用 MediaPipe 提取 21 个手部关键点，不显示、不上传画面。
- 拒绝摄像头或不支持 WebGL2 时自动回到手动模式（滑块控制）。
- `?still=1` 可冻结动画便于截图。
- 手势依赖从官方 CDN 加载；完整说明与目录见 [particle-flowers/README.md](particle-flowers/README.md)。

---

## 📄 隐零点估算 · 可视化讲解

一份讲 `f(x) = x² − x − x·ln x` 隐零点估算的单页课件：公式推导、可拖动的图形、分步高亮和答案卡。

- 单文件 9,100 字节，无依赖，双击即可打开。
- 说明见 [docs/隐零点估算.md](docs/隐零点估算.md)。

---

## 本地运行

```bash
git clone https://github.com/guoyanchao666-bit/html2.git
cd html2

# 两个单文件作品：直接双击，或用任意静态服务
python3 -m http.server 8080
# 圣诞树  http://localhost:8080/christmas-tree.html
# 数学课件 http://localhost:8080/隐零点估算_可视化讲解.html

# 粒子花（必须走 HTTP，需 localhost 或 HTTPS 才能拿到摄像头）
# http://localhost:8080/particle-flowers/
```

没有安装步骤，没有构建步骤。

## 目录结构

```
html2/
├─ christmas-tree.html              星光圣诞（单文件，最新交付版）
├─ 隐零点估算_可视化讲解.html        数学可视化课件（单文件）
├─ particle-flowers/                手控粒子花
│  ├─ index.html                    入口页（两张卡片）
│  ├─ README.md                     子项目说明
│  ├─ assets/                       入口页样式
│  ├─ versions/rose/                花信：index.html + src/ + assets/ + creative/
│  ├─ versions/lotus/               莲境：index.html + src/ + assets/ + creative/
│  └─ vendor/                       three.js r180 / GSAP 3.15 / MediaPipe 1.2.0
├─ docs/                            作品说明与变更记录
├─ CHANGELOG.md                     版本谱系
└─ CREDITS.md                       第三方库与字体授权
```

## 技术栈

- 原生 HTML / CSS / JavaScript，全部手写在单文件或静态目录里。
- WebGL2 着色器 + Canvas2D 回退；单 draw call 粒子系统。
- Three.js r180、GSAP 3.15、MediaPipe Tasks Vision 1.2.0（仅粒子花使用）。
- 部署：GitHub Pages（`main` 分支根目录，直接构建，无 CI）。

第三方内容与授权见 [CREDITS.md](CREDITS.md)。

## 姊妹仓库

`particle-flowers/` 是「粒子花谱」的**在线优化副本**：手势依赖走官方 CDN，仓库因此只有 2.4 MB。

[**guoyanchao666-bit/particle-flora**](https://github.com/guoyanchao666-bit/particle-flora) 是该项目的**完整自托管版本**：包含 41 MB MediaPipe WASM、7.5 MB 手部模型、`scripts/fetch-assets.sh` 下载脚本，以及更完整的 `docs/` 与 `CHANGELOG`。需要离线运行粒子花时请用那个仓库。
