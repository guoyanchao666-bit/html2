# Credits

本仓库全部内容自行编写，不含外部图片、3D 资产或付费素材。以下为使用的第三方代码、字体与参考项目。

## 运行依赖

### 手控粒子花（`particle-flowers/`）

| 依赖 | 版本 | 授权 | 位置 / 来源 |
| --- | --- | --- | --- |
| Three.js | r180 | MIT | `particle-flowers/vendor/three/`（本地副本） |
| GSAP | 3.15 | GreenSock Standard License | `particle-flowers/vendor/gsap/gsap.min.js`（本地副本，仅用于界面入场） |
| @mediapipe/tasks-vision | 1.2.0 | Apache-2.0 | `particle-flowers/vendor/mediapipe/vision_bundle.mjs`（本地副本） |
| MediaPipe WASM + Hand Landmarker 模型 | 1.2.0 / float16-1 | Apache-2.0 | **不在本仓库**，运行时从官方 CDN 加载（见下） |

本仓库**不提交** 41 MB 的 MediaPipe WASM 与 7.5 MB 的手部模型，运行时的实际加载地址集中在
`particle-flowers/versions/{rose,lotus}/src/gesture.js`：

- WASM：`https://unpkg.com/@mediapipe/tasks-vision@1.2.0/wasm/`
- 模型：`https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task`

需要完全离线的是姊妹仓库 [particle-flora](https://github.com/guoyanchao666-bit/particle-flora)，
它提交了这些资源并提供 `scripts/fetch-assets.sh`。

GSAP 采用 GreenSock Standard License：一般网站在其免费使用范围内，商业授权见
<https://gsap.com/licensing/>。

### 星光圣诞（`christmas-tree.html`）

- 无运行时依赖。单文件，不加载任何外部脚本、样式、图片或字体。
- 手写的 `Merry Christmas` 笔画形状参考 **Pinyon Script**（SIL Open Font License 1.1，
  The Pinyon Project Authors，<https://github.com/SorkinType/Pinyon>）。
  页面内嵌的是按该字形轮廓**重建的绘图路径**，不是字体文件本身；许可证全文随页面保留。
- 其余文字使用系统字体（PingFang SC / 微软雅黑 / Noto Serif SC / 宋体），不下载字体。

### 隐零点估算（`隐零点估算_可视化讲解.html`）

- 无任何第三方依赖，纯手写 HTML / CSS / 内联 SVG。

## 视觉与实现

- 两个粒子花版本的花瓣、花苞、星场、配色、界面图形均由代码程序化生成。
- 圣诞树的极光、冰湖、粒子树、丝带、挂件、雪与星尘同样为程序化绘制。
- 摄像头画面不显示、不上传；粒子花只在本地用 MediaPipe 提取 21 个手部关键点。

## 参考项目

以下项目用于比较交互架构，实现代码均为本项目重写：

- [sukikeeling/gesture-blooming-flower](https://github.com/sukikeeling/gesture-blooming-flower) — MIT —
  「花信」的形态基线：静态部署、MediaPipe + Three.js、开合度驱动单朵粒子花。
- [FIQTOR/particle-handtracker](https://github.com/FIQTOR/particle-handtracker) — MIT —
  参考了「无摄像头时用滑块降级」的产品思路。
- [ppongtong/gesture-particle](https://github.com/ppongtong/gesture-particle) — MIT —
  参考了弹簧动力学与手势稳定化的思路。
- [longzheng268/Gesture-Controlled-Particles](https://github.com/longzheng268/Gesture-Controlled-Particles) — MIT —
  参考了「粒子从形态散开成场」的状态组织方式。
