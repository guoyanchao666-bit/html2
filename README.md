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

先打开「定制」导入照片，再点「启用手控」并允许前置摄像头。

| 动作 | 效果 |
| --- | --- |
| 手掌左右移动（照片贴在彩带上） | 整棵树跟着转，照片随彩带一起走 |
| 手掌合上再展开 | 照片从彩带展开成一圈，进入选照片模式 |
| 手掌左右移动（照片成环） | 转动照片环挑选，选中照片有流动星星粒子围边 |
| 再次合上再展开 | 照片回到树上彩带 |
| 拇指食指捏合并**保持** | 选中照片全屏到屏幕中央 |
| 松开手指 | 自动恢复原画面 |

手控采用 MediaPipe Hands，加入 One Euro 平滑、按掌宽归一的捏合阈值、开合切换带滞后防抖，丢手后自动重新校准。手势采样与渲染解耦：手掌旋转只更新角度、不触发整帧重绘；星粒子选框复用同一批节点、切换照片不再重建 DOM；照片布局缓存舞台尺寸，避免每帧读取布局。

隐私：只在主动启用后联网加载模型，摄像头画面仅在本机识别、不上传；停止、退后台或离开页面会立即关闭摄像头，重新打开页面不会自动启用。基础动画、定制、保存仍可完全离线使用。

手部识别参考：[particle-flora 手势实现](https://github.com/guoyanchao666-bit/particle-flora/blob/main/versions/rose/src/gesture.js)。已通过 53 项合成手势 / DOM / 渲染桩回归测试；真实设备上的相机、识别准确度与运行帧率仍需体验验证。
## 🎄 版本档案馆

这个页面从「看得见」一路迭代到「用手势玩」，共 5 个版本，每个版本都是单文件 HTML，可单独在线打开。

| 版本 | 名称 | 在线观看 | 体积 |
| --- | --- | --- | --- |
| v1 | 融合版 | [打开](https://guoyanchao666-bit.github.io/html2/christmas-tree/versions/v1-fusion/) | 197,993 B |
| v2 | 心意版 | [打开](https://guoyanchao666-bit.github.io/html2/christmas-tree/versions/v2-heart/) | 200,933 B |
| v3 | 跟手修正版 | [打开](https://guoyanchao666-bit.github.io/html2/christmas-tree/versions/v3-drag-fix/) | 200,933 B |
| v4 | 手控心意版 | [打开](https://guoyanchao666-bit.github.io/html2/christmas-tree/versions/v4-hand/) | 215,271 B |
| v5 | 手控丝带版 | [打开](https://guoyanchao666-bit.github.io/html2/christmas-tree/versions/v5-hand-ribbon/) | 219,444 B |

**详细版本区别、开发历程、以及「想自己做一个」的思路与避坑指南，看 [版本档案馆](https://github.com/guoyanchao666-bit/html2/blob/main/christmas-tree/README.md)。**
## 📄 其他页面

- [手控粒子花 · particle-flowers](https://guoyanchao666-bit.github.io/html2/particle-flowers/) — 摄像头手势驱动的 GPU 粒子花
- [隐零点估算 · 可视化讲解](https://guoyanchao666-bit.github.io/html2/%E9%9A%90%E9%9B%B6%E7%82%B9%E4%BC%B0%E7%AE%97_%E5%8F%AF%E8%A7%86%E5%8C%96%E8%AE%B2%E8%A7%A3.html) — 数学小课件

> 所有页面均为纯静态资源，无后端、无追踪。
