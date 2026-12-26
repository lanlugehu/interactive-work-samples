# 折页工作室　/　Selected studies

A mirrored puzzle game, three editable product studies and a geometry animation. Each entry pairs an image with a measurable change to the underlying work. These are original work samples. The numbers come from local checks, with the results linked below.

这里展示独立制作的样例。点击图片可以放大，点击「检查记录」可查看数值。原生工程和委托题包单独交付，本仓库只收录预览、检测输出和注明可复跑的演示。

| [Harbor 24](#harbor-24) | [Kite 52](#kite-52) | [Tessera](#tessera) |
|:---:|:---:|:---:|
| [![微波炉整机](harbor/front.png)](harbor/front.png) | [![双臂台灯](kite/hero.png)](kite/hero.png) | [![三种釉色](tessera/palette.png)](tessera/palette.png) |
| Product modeling | Articulated lamp | Procedural glaze |

## Twin Lights

**同一组方向键，两位守塔人。** 横向操作互为镜像。玩家要借礁石让其中一位停下，再让两人同时抵达星形灯座。第二关中，踏板亮起后的下一步才允许进门。

Three puzzle boards with shortest solutions of 8, 13 and 20 moves. A second coordinate-based implementation checks all 5,580 reachable state and input pairs. The [test report](twin-lights/results.txt) includes five deliberately broken variants. The frames below are rendered from the game code.

![Crescent Bay](twin-lights/bay.png)

| Plate held at Latch Reef | North Cape |
|---|---|
| ![石门打开](twin-lights/press.png) | ![北斗岬](twin-lights/north.png) |

## Harbor 24

**门绕轴旋转，转盘留在原位。** 改动门轴的开度属性，16 个门组件一起运动。0° 到 90° 时，把手中心从 (131, −238, 165) 移至 (−300, −567, 165) mm。换一项编辑，将单排侧面通风槽从 19 片调为 16 片，求值网格由 4,104 顶点变为 3,456 顶点。

A countertop microwave with a hinged door, turntable and editable vent arrays. Three cameras share the same scene. The open view uses a 95° door angle. [检查记录 / Measurements](harbor/check.json)

| Open at 95° | Control panel |
|---|---|
| ![内腔与门把手](harbor/open.png) | ![控制面板](harbor/detail.png) |

## Kite 52

**升高灯头，保持光照方向。** 下臂和上臂从 112°、32° 转到 100°、49° 时，腕点高度从 444.3320 增至 521.0568 mm，灯罩的世界角度保持 −12°。亮度调至 40% 后，面光源和扩散罩的发光强度同步缩放，摄影棚灯不受影响。

Two rigid arms, a spun metal shade and an independently aimed task light. The elevation render shows the raised pose at full power. The second row in the check file measures that pose at 40% power. [检查记录 / Pose samples](kite/check.json)

| Elevation | Joint detail |
|---|---|
| ![高位姿态](kite/tall.png) | ![金属关节与连接](kite/joint.png) |

## Tessera

**只加宽青瓷主球的裂纹。** 同一节点组有三个独立实例。局部相机与照明固定，改变主球的 Vein width。另用线性蒙版在 256 × 256 像素上复测，均值从 0.07948 增至 0.19081。其余两球保留 0.017 和 0.026。

This reusable shader group exposes ten inputs and four outputs. Its crack mask can be measured without reflections. The mask mean grew by a factor of 2.40 across 65,536 samples. [检查记录 / Mask comparison](tessera/check.json)

| Width 0.030 | Width 0.075 |
|---|---|
| ![窄裂纹](tessera/detail.png) | ![宽裂纹](tessera/wide.png) |

## Circular sectors

**把圆排成一行。** 将扇形交错排列，比较 8、16、32、64 等分时形状的变化。画面中的扇形保持半径和圆弧，通过平移与旋转重新排布。

A silent 24-second geometry study at 24 frames per second. The contact sheet shows frames from the animation. [几何记录 / Geometry](sectors/geometry.txt) · [视频规格 / Stream data](sectors/probe.json)

![圆面积教学动画分镜](sectors/frames.png)

---

The three Blender studies were evaluated in Blender 4.5.18 LTS. Each check file includes a SHA-256 fingerprint of the corresponding local project. A fingerprint identifies a version and does not constitute independent certification. All displayed models, materials and drawings were created for these studies.
