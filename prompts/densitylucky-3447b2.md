# WebGPU Dyson sphere construction cinematic

A GPT-6.3 Astra motion design video by [@Densitylucky](https://x.com/Densitylucky). [Original post](https://x.com/Densitylucky/status/2131502013624229932) · [Watch on MotionVideo](https://motionvideo.xyz/videos/densitylucky-3447b2?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)

[![WebGPU Dyson sphere construction cinematic](https://assets.motionvideo.xyz/motion/densitylucky-3447b2/poster-0f8239347c.jpg)](https://motionvideo.xyz/videos/densitylucky-3447b2?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)

- **Creator:** [@Densitylucky](https://x.com/Densitylucky)
- **Model:** GPT-6.3 Astra
- **Stack:** WebGPU
- **Rounds:** One-shot
- **Categories:** Particles and generative motion, Shapes and abstract loops
- **Posted:** 2026-12-11

## Prompt

```text
请生成一个独立的单文件 HTML 宇宙级 3D 巨构奇观：《戴森球星际工程 · WebGPU 20 万镜阵吞噬恒星（Dyson Swarm WebGPU）》。

核心技术栈（零外部库，纯粹原生 WebGPU 算力极限）：
- 严禁引入 Three.js 或任何外部库、贴图、模型或音频文件。
- 100% 使用浏览器原生 WebGPU API（`navigator.gpu`）与纯手写 **WGSL（Compute Shader + Vertex/Fragment Shader）** 实现，稳定 60fps 流畅运行。

一、四大史诗级宇宙视觉层级
1. **炽烈等离子恒星与磁力日珥（中心核心）**：
 - 高细分恒星本体采用 3D 多层动态湍流噪波着色器，呈现出真实沸腾的光球层米粒对流、暗色太阳黑子与极亮白金内核。
 - 外围包裹柔和的体积日冕光晕（Volumetric Corona Halo）以及数道缓慢翻涌、弧形喷发的炽热磁力日珥（Solar Prominence Loops）。
2. **200,000 片（20 万）WGSL Compute Shader 黄金戴森镜阵（算力核心）**：
 - 使用 WGSL Compute Shader（`workgroup_size(64)`）实时并行驱动 **200,000 片 Instanced 3D 六边形黄金太阳能镜面单元**，分布在 6 层不同轨道半径与倾角、**交错反向旋转的嵌套球壳轨道**上，按开普勒速度公转。
 - **实时朝向与金属高光闪烁**：每片镜面在着色器中自动朝向恒星中心；面向恒星的内侧面呈现极具质感的鎏金高光反射与炽热镜面反光，背向恒星的外侧面呈深邃冷暗的金属剪影并点缀微弱的青蓝色超导能量回路，远看如同整颗恒星被无数闪耀的黄金星环层层吞噬。
3. **巨型轨道主干环与高能聚能激光矩阵（巨物尺度感）**：
 - 建造 3 道巨大无比、交叉环绕恒星的宏伟工业骨架主环（带无数细密闪烁的工业警示航灯，瞬间拉出史诗级巨物比例尺）。
 - 实时渲染数百道动态生灭的**高能聚能激光束（蓝白 / 金白能量光束）**，从密集镜阵汇聚射向轨道主环与外围深空中的 4 座巨型能源中继站。
4. **深空星海与高级电影色调**：
 - 克制细腻的深空繁星与极淡银河尘埃带，开启 ACES 电影级色调映射与克制辉光（Bloom），让强光恒星与暗黑巨构剪影形成极致明暗对比。

二、极具震撼力的交互与「吞噬恒星」建造演示
- **戴森球建造进度滑块（0% → 100%）**：支持手动实时拖动或点击「自动建造演示」，看着 20 万片黄金镜面从零开始逐层展开、锁定轨道，将炽烈恒星一步步包裹吞噬，恒星耀眼的光芒从无数六边形巨构缝隙间迸射而出。
- **「触发恒星超级耀斑」按钮**：一键引发剧烈日冕物质抛射与高能粒子风暴，整片 20 万面戴森镜阵瞬间进入满载充能状态，镜面回路与聚能激光束同步爆亮。
- **双镜头模式（支持鼠标随时接管）**：
 - `[史诗穿梭运镜]`：镜头从极远深空俯瞰整个巨构，随后一路丝滑加速、**直接从旋转的黄金六边形镜阵缝隙之间穿行逼近沸腾的恒星表面**，再拉升俯瞰激光能量网。
 - `[自由环绕]`：左键 360° 自由环绕、滚轮无极缩放（可拉远看全貌，也可拉近看单片旋转镜面与主环航灯）。
- **原生 Web Audio API 宇宙声景**（首次交互自动解锁，角落留极小静音开关）：宏大低沉的恒星等离子轰鸣与空灵的戴森能量共振和弦。
- 界面极简克制：右上角保留硬核技术角标 `WebGPU · 200,000 Dyson Mirrors · 60 FPS`；底部居中单行半透明磨砂玻璃浮岛栏放置进度条与模式按钮。

三、WebGPU 工程健壮性要求（务必严格遵守）
- 所有 Uniform 与 Storage Buffer 结构体严格遵循 WGSL 16 字节对齐（统一用 `vec4<f32>` 打包每个镜面实例的轨道参数、相角、倾角与激活阈值），避免任何对齐或绑定组校验错误。
- 使用 `depth24plus` 深度缓冲正确渲染恒星、巨型轨道环与 20 万 Instanced 六边形镜面的前后遮挡关系；日冕、激光束与耀斑粒子采用关闭深度写入的加法混合（Additive Blending），开启高分屏 DPR 适配；不支持 WebGPU 的浏览器给出简洁提示。

四、内置高码率纯净视频录制功能（必须完整可用）
- 在底部浮岛栏末尾集成原生视频录制模块（基于 `canvas.captureStream(60)` 与 `MediaRecorder`）：
  1. 提供 **`[开始录制 / 停止并下载]`** 以及 **`[一键录制建造+穿梭大片（20s）]`**（点击后自动将建造进度归零、切换至史诗穿梭运镜并立即开启 60fps 录制，在 20 秒内完整呈现「0%→100% 吞噬恒星 + 穿行镜阵 + 超级耀斑爆发」后自动停止并下载）。
  2. 优先选用 `video/webm;codecs=vp9`（自动兼容降级至 `vp8` 或 `video/mp4`），设置 20Mbps（`20_000_000` bps）高码率，确保 20 万片高速旋转镜面的锐利细节与激光束不糊。
  3. 仅捕获 `<canvas>` 画面，所有 HTML 控栏与红色录制计时点（`● REC 00:08`）均**不会被录进成片**，停止后自动触发下载（如 `dyson-swarm-webgpu-60fps.webm`）。
```

More GPT-6.3 Astra motion design: [motionvideo.xyz/model/gpt-6-3-astra](https://motionvideo.xyz/model/gpt-6-3-astra?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)
