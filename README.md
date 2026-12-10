# 澳门半岛街区固定机位出图

Skill 名称：`macau-street-render`。用于同一 Rhino 机位下的街区体块、路口几何与光照表现比较。固定机位与主要轮廓，按本轮要求改变光照，另存 PNG 并逐项验收。

- [Skill 源文件](.agents/skills/macau-street-render/SKILL.md)
- [测试日志与证据](tests/test-log.md)
- [固定机位底图](examples/input/macau-base-02.png)
- [Rhino 8 验收场景副本](examples/input/macau-render-acceptance.3dm)

## 路径 A：原生 Rhino 8 渲染

1. 打开验收场景副本，选择当前 Perspective，保留机位。确认 Rhino Render 为当前渲染器，并确认 Curves 开启。原版项目文件不参与写入。
2. 在可以控制 Rhino 窗口的 Codex 环境中显式调用 `$macau-street-render`，说明场景、原生路线、光照和一个新的输出路径。例如：“使用原生 Rhino，保留当前 Perspective，保持天光开启、关闭太阳，把结果另存为 examples/output/repro-a1.png。对照 macau-base-02.png 核验主街、左后屋顶、右塔屋顶和楼脚。”
3. 使用 Rhino Render，在 924 × 801 导出 PNG 并重新打开检查。验证变化条件可开启手动太阳，方位 135°、高度 42°、强度 0.55。测试后恢复原场景设置。
4. [天光成图](examples/output/final-a1-rhino-skylight.png)与[侧光成图](examples/output/final-a2-rhino-sidelight.png)保存了真实运行结果。已有道路主轮廓可读，路口部分内部线条仍缺失。复跑依赖 Rhino 8、可用的 Rhino Render 及当前环境有权限的应用控制工具。

## 路径 B：固定视图图像编辑

给出原始 Rhino PNG、目标光照和新的 PNG 路径。Codex 须有可处理实际图像参考的图像编辑工具。机位和几何锚点逐图比对。缺少必要输入时停止。日间背景表现为设计示意，局部曲线与屋顶存在生成偏差。

## 来源与限制

- 街区底图、模型与原始分析源于个人课程项目。作品使用 Codex 协助组织 Skill、测试和验收，图像由 Rhino Render 或内置图像工具真实输出。
- [McNeel 渲染帮助](https://docs.mcneel.com/rhino/8/help/en-us/commands/render.htm)与[渲染后处理文档](https://docs.mcneel.com/rhino/8/help/en-us/information/renderwindowpostprocess.htm)用于核对命令和 Curves 行为。
- [Ladybug Direct Sun Hours](https://docs.ladybug.tools/ladybug-primer/components/3_analyzegeometry/direct_sun_hours)是直射日照时数方法参考。两类效果图用于空间与灯光表现，日照时数依据独立的模拟分析。
- 同学演示仅供学习汇报组织，未把其 Skill、图像或文档纳入本仓库。
