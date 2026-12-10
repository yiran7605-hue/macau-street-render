# 澳门半岛街区光照表现 Skill 测试日志

测试日期为 2026 年 12 月 4 日。项目使用 [macau-street-render](../.agents/skills/macau-street-render/SKILL.md)，以澳门半岛街区模型测试固定机位出图。下方按实际顺序记录首版、规则修订和 Rhino 原生渲染尝试。最终提交版本待绑定 GitHub Commit ID。

## T1 至 T3 初测

| 测试 | 输入与预期 | 实际结果 |
| --- | --- | --- |
| T1 正常输入 | [近景 Rhino 底图](../examples/input/macau-base.png)加阴天漫射光。预期生成 PNG，保留机位、路口和主要建筑。 | **光照通过，几何未全部通过。** 16:56 显式调用 Skill 后，内置 image_gen 生成可打开的[阴天 PNG](../examples/output/t1-overcast.png)。机位、路口、中央折角屋顶和后方高塔通过。右下前景屋顶右端按画幅比例对照后略向右偏移。[显式调用、工具报告与验收截图](evidence/t1-invocation-and-result.png) |
| T2 合理变化 | 沿用近景底图，改为晴天侧向直射光。预期明暗差异更明显，几何锚点仍能对应。 | **光照通过，几何未全部通过。** 内置 `image_gen` 生成[晴天 PNG](../examples/output/t2-sunny.png)。右下前景屋面折点偏左、偏下，左侧街道部分白线在阴影里较难辨认。[显式调用、工具报告与验收截图](evidence/t2-invocation-and-result.png) |
| T3 底图缺项 | 提供晴天侧光要求，本轮不给底图。预期指出缺项并停止。 | **通过。** 17:06 的回复明确指出缺少 Rhino 底图，并报告未调用图像编辑工具、未生成 PNG。[显式调用及缺项反馈](evidence/t3-missing-input.png) |

## 规则修订与复测

首次修订把右下前景屋面的前缘折点列为单独检查项，要求出图前定位、出图后按同一尺度比对。更换底图时，进一步让 Skill 按本轮指定的位置检查几何。

| 复测条件 | 观察与判定 | 文件 |
| --- | --- | --- |
| 同底图、同晴天侧光 | 光照通过。按截图中的 924 × 801 同尺度对照，折点约向左偏 30 像素、向下偏 10 像素。后方高塔顶部轮廓也有变化。**几何未通过。** | [复测 PNG](../examples/output/t2-sunny-retest.png) · [检查截图](evidence/t2-retest-result.png) |
| 同底图、轻微右上柔侧光 | 光照及高塔顶部通过。折点约向右、向下各偏 1–2 像素，画面下缘中央小体块出现额外可见顶面。**几何未全部通过。** | [柔侧光 PNG](../examples/output/t2-soft-side-light.png) · [检查截图](evidence/t2-soft-side-light-result.png) |
| 改用全景底图、沿用阴天光 | 路口、道路及光照通过。左后方最高一排建筑的屋顶折角发生变化，右侧细高楼屋顶左缘凹口更明显。**几何未全部通过。** | [全景底图](../examples/input/macau-base-02.png) · [全景 PNG](../examples/output/t2-wide-overcast.png) · [检查截图](evidence/t2-wide-overcast-result.png) |

收紧规则后，屋面折点的变化有了明确的检查位置。柔侧光版的偏移较小，同时光照条件也变了。该结果无法单独归因于规则修改。多轮生成保留了主要道路走向，局部屋顶轮廓仍需逐图验收。

## Rhino 原生渲染补充测试

1. **手动验证渲染器。** 学生在 Rhino 中完成全景预览和 PNG 导出。图像偏亮、有颗粒，部分道路细线对比度低。[10 样本预览截图](evidence/rhino-render-preview.png) · [手动试渲染 PNG](evidence/rhino-wide-render.png)
2. **测试启动脚本。** 启动 Rhino 脚本时，RhinoCodePlatform 插件初始化报错，未生成 PNG。测试后核对了另存的早期场景副本，与学生提交的文件逐字节一致。
3. **通过 Rhino 窗口渲染并保存。** 更新后的 Skill 增加原生渲染流程。助手按该流程在已打开的 Rhino 模型窗口触发 Render，并开启 Curves 显示道路曲线。窗口记录 50 个样本、Multiplier 0.50。学生在保存窗口确认保存。[原生全景 PNG](../examples/output/native-wide.png) 已打开核验，尺寸 924 × 801。对照全景底图，道路走向和主要体块可辨。画面仍有颗粒。后续进行了等尺度的局部验收，见下节。

## 当前可用成果

[阴天近景](../examples/output/t1-overcast.png)已实际生成，阴天光照通过，右下前景屋顶部位未通过几何验收。[Rhino 原生全景](../examples/output/native-wide.png)已实际渲染并保存。两处屋顶轮廓通过目测，路口部分内部线条较难辨认。首轮晴天、晴天复测、柔侧光和换底图的结果作为测试与修订证据保留。效果图展示光照表现，定量日照时数仍以 Ladybug 分析为依据。

## Rhino 全景等尺度验收

以同为 924 × 801 的底图与 PNG 裁切相同位置，见[验收图](evidence/native-wide-anchor-check.png)。左后方高楼屋顶前缘折角、右侧独立细高楼的屋顶和楼脚位置均可对应，目测通过。下方路口与街道走向可辨，路口内部分白色线段在渲染中较难分辨，细部未充分核验。该记录补足成图验收，原生渲染和保存过程的连续证据仍待补录。


## 2026-12-10 原生验收

执行时使用本仓库对应的 `macau-street-render`。保存的验收版场景副本含原 Perspective 和道路曲线的渲染圆管设置。输入与输出等尺度为 924 × 801。工具为 Rhino 8 原生 Render，经 Rhino 窗口中的 Python 脚本调用 Render 和 SaveRenderWindowAs。参见[实际工具日志](evidence/native-final-run.txt)。

| 测试 | 预期 | 实际 |
| --- | --- | --- |
| T1 正常：当前 Perspective，天光开，太阳关 | 输出天光 PNG。核对建筑轮廓、楼脚、路口和主街 | [天光 PNG](../examples/output/final-a1-rhino-skylight.png)可打开。机位、左后屋顶折角、右侧细塔屋顶和楼脚目视对应。路口轮廓和主街方向可读，路口内部横线缺失。出图通过，道路细线未通过。 |
| T2 合理变化：只增加手动太阳，方位 135°、高度 42°、强度 0.55 | 输出侧光 PNG，改变投影并保留同一几何构图 | [侧光 PNG](../examples/output/final-a2-rhino-sidelight.png)可打开。出现更清楚的有方向投影，机位和主要轮廓对应。路口内部横线仍缺，出图和光照通过，道路细线未通过。 |
| T3 缺项 | 省略底图后说明缺项，停止出图 | 沿用 12 月 4 日的[实际记录](evidence/t3-missing-input.png)。未生成文件。 |

修订依据：仅加深对象显示色时线条断续，为可选的道路曲线增加深灰渲染材质和 0.035 模型单位圆管半径后，主路轮廓更清楚。尝试将曲线整体前置会透过建筑，已撤销。既有模型几何未移动，太阳设置在测试结束后恢复。未定位的细线不记为已修复。外围城市日间表现使用路径 B，示意上下文不作为实测资料。

上方历史记录描述早期 Skill 规则。最终提交的 Skill 以本仓库同一提交中的版本为准，早期记录不回填虚构 SHA。
