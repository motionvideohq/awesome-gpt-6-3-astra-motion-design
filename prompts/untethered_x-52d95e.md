# Dune-style starship descent over brutalist desert temple

A GPT-6.3 Astra motion design video by [@Untethered_X](https://x.com/Untethered_X). [Original post](https://x.com/Untethered_X/status/2131659527212966205) · [Watch on MotionVideo](https://motionvideo.xyz/videos/untethered_x-52d95e?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)

[![Dune-style starship descent over brutalist desert temple](https://assets.motionvideo.xyz/motion/untethered-x-52d95e/poster-7fef07346b.jpg)](https://motionvideo.xyz/videos/untethered_x-52d95e?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)

- **Creator:** [@Untethered_X](https://x.com/Untethered_X)
- **Model:** GPT-6.3 Astra
- **Stack:** Blender
- **Categories:** Shapes and abstract loops, Particles and generative motion
- **Posted:** 2026-12-12

## Prompt

```text
请编写一个完整的、可直接运行的 Blender 4.x Python 脚本（bpy），零外部模型和贴图，纯程序化建模并渲染一段 20 秒（24fps，共 480 帧，1920x816 电影宽银幕 2.35:1）的《沙丘》风格宏大电影镜头：「巨型野兽派沙漠神殿与星舰降临」。

核心建模与场景要求（必须体现极致的巨物压迫感）：
1. 程序化沙漠地形：
   - 生成大片起伏的沙丘地形（使用细分网格 + 多层噪波/波浪纹理置换，做出风吹沙脊的锐利棱线）。
   - 赋予带有细微颗粒感与暖橙金色反光的沙地 PBR 材质。

2. 野兽派巨型建筑群（Brutalist Megastructure）：
   - 在画面中远景构建一座高达数百米、呈梯形斜坡切面的巨型野兽派神殿/要塞。
   - 建筑表面不能是光秃秃的方块，必须用代码生成密集的几何细节（Greebles）：巨型竖向肋条、凹陷的通风巨口、阶梯状基座、以及极细小的暖色发光缝隙灯带，用来反衬建筑的庞大尺度。

3. 降临的巨型星舰与比例尺参照物：
   - 画面上方云雾中，一艘巨型黑色哑光圆柱/菱形巨舰（带金属接缝细节和底部微弱引擎蓝白光晕）在 20 秒内缓缓垂直降落。
   - 在神殿与巨舰之间，程序化生成 5-8 架极微小的护航扑翼机/穿梭艇（带微小尾灯），沿贝塞尔曲线缓慢盘旋飞行——这是建立“巨物感”的关键。

4. 电影级大气与光影（丹尼斯·维伦纽瓦美学）：
   - 全局配置低角度暖金色太阳光（Sun Light），配合高密度的世界体积散射（Principled Volume），营造漫天黄沙迷雾与穿透云层的厚重光影层次。
   - 在星舰降落下方加入缓缓扩散的程序化沙尘环（噪波体积团），随星舰下降逐渐扩大。
   - 启用 AgX 色彩管理与合成器（Compositor）里的轻微 Glare（Fog Glow）和暗角。

5. 20 秒电影级运镜与输出配置：
   - 帧率 24fps，总帧数 1-480 帧。
   - 镜头设计：前 8 秒从沙漠低角度贴地缓缓推进并向上仰拍，穿过前景沙丘露出巨型神殿全貌；第 8-20 秒镜头缓慢拉升并微幅推进，锁定从沙雾中压顶而下的巨型星舰；全程给摄像机加入极轻微的低频噪声震动（模拟引擎次声波震感）。
   - 渲染引擎配置为 EEVEE Next（开启光线追踪、体积光阴影和运动模糊，保证在单机上能快速跑出 20 秒成片），输出格式设为 FFmpeg Video (MP4 / H.264) 保存到脚本同级目录 `dune_20s_render.mp4`。

工程要求：
- 严格兼容 Blender 4.2+ API（注意 EEVEE Next 引擎名称为 `BLENDER_EEVEE_NEXT`，Principled BSDF 输入端口名称不要用旧版废弃字段）。
- 脚本开头自动清空默认场景，确保无报错一次跑通。
```

More GPT-6.3 Astra motion design: [motionvideo.xyz/model/gpt-6-3-astra](https://motionvideo.xyz/model/gpt-6-3-astra?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)
