# html2

几个可以**在浏览器里直接打开观看**的 Christmas / 可视化小页面。零构建静态页面；圣诞树基础动画可离线使用，摄像头手控需联网与 HTTPS。

## 🎄 星光圣诞 · 手控心意版

> 极光冰湖上，一颗会弹跳的星星用星尘一笔一笔画出圣诞树；你可以在右侧「定制」抽屉里换色、换树顶、调辉光与飘雪，最后填上「To 某某某」，把这份心意保存成 HTML 直接发给对方。

**👉 在线观看：[guoyanchao666-bit.github.io/html2/christmas-tree.html](https://guoyanchao666-bit.github.io/html2/christmas-tree.html)**

| 项目 | 说明 |
| --- | --- |
| 画面 | 全 WebGL2 粒子圣诞树 + Canvas2D 自动回退，极光、冰湖、丝带螺旋、树冠生长时间轴 |
| 操作界面 | 右滑定制抽屉：6 套预设配色、自由取色、色彩混合、辉光/闪烁/极光明暗、树顶造型、挂件与飘雪三档 |
| 心意 | 「To · 收件人」默认「特别的你」，留空自动隐藏；展示模式（H 键）纯净观看 |
| 互动 | 左右拖动跟手旋转树、点击重播、空格暂停、照片星环、本地背景音乐 |
| 导出 | 「保存定制 HTML」把配色、照片、音乐、收件人一起打包成单文件，发给谁都能直接打开 |

打开后建议**横屏**观看，保留原作 16:9 构图。

## ✋ 摄像头手控怎么玩

**👉 [点这里直接观看并体验手控](https://guoyanchao666-bit.github.io/html2/christmas-tree.html)**

1. 打开「定制」导入照片，再点击「启用手控」，允许前置摄像头。
2. 张开手掌左右移动，树会跟着旋转；原有触屏拖动仍可用。
3. 手掌绕手腕转约 30° 再回正，每次切换一张预选照片；预选照片边沿有流动星星粒子。
4. 拇指与食指捏合，选中照片放大到屏幕中央；松开后再次捏合关闭，也可点 × 或按 Escape。

手控采用 MediaPipe Hands、One Euro 平滑、腕转防抖、按掌宽归一的捏合滞后；丢手后重新校准，减少跳变和误触。仅主动启用后联网加载模型，摄像头画面只在本机处理；停止、退后台或离页关闭摄像头。首次加载需要下载模型与 WASM，请保持联网。

手部识别参考：[particle-flora 手势实现](https://github.com/guoyanchao666-bit/particle-flora/blob/main/versions/rose/src/gesture.js)。已通过合成手势/DOM 回归检查，真实设备上的相机、性能与识别效果仍需体验验证。

## 📄 其他页面

- [手控粒子花 · particle-flowers](https://guoyanchao666-bit.github.io/html2/particle-flowers/) — 摄像头手势驱动的 GPU 粒子花
- [隐零点估算 · 可视化讲解](https://guoyanchao666-bit.github.io/html2/%E9%9A%90%E9%9B%B6%E7%82%B9%E4%BC%B0%E7%AE%97_%E5%8F%AF%E8%A7%86%E5%8C%96%E8%AE%B2%E8%A7%A3.html) — 数学小课件

> 所有页面均为纯静态资源，无后端、无追踪。
