# WebGPU rainy-night pelican cycling particle short

A GPT-6.3 Astra motion design video by [@Densitylucky](https://x.com/Densitylucky). [Original post](https://x.com/Densitylucky/status/2131481879480340545) · [Watch on MotionVideo](https://motionvideo.xyz/videos/densitylucky-173c3f?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)

[![WebGPU rainy-night pelican cycling particle short](https://assets.motionvideo.xyz/motion/densitylucky-173c3f/poster-50d9319f08.jpg)](https://motionvideo.xyz/videos/densitylucky-173c3f?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)

- **Creator:** [@Densitylucky](https://x.com/Densitylucky)
- **Model:** GPT-6.3 Astra
- **Stack:** WebGPU
- **Rounds:** One-shot
- **Categories:** Particles and generative motion, Characters and illustration
- **Posted:** 2026-12-11

## Prompt

```text
请生成一个独立的单文件 HTML 3D 视觉奇观：《流体光影 · WebGPU 12 万粒子雨夜鹈鹕骑行（WebGPU Pelican）》。

核心技术栈（零外部库，纯粹 WebGPU 炫技）：
- 严禁引入 Three.js 或任何外部库、贴图、模型或音频文件。
- 100% 使用浏览器原生 WebGPU API（`navigator.gpu`）与纯手写 **WGSL（Compute Shader + Vertex/Fragment Shader）** 实现，稳定 60fps 流畅运行。

一、核心主角：高精度 3D 程序化「鹈鹕骑自行车」（必须一眼辨识、绝不抽象成一团光点）
- 用纯代码程序化构建清晰、立体的 3D 几何模型（支持高光 PBR 与菲涅尔边缘光 Fresnel Rim Light）：
  1. **机械准确的 3D 自行车**：菱形车架、车把、座管、牙盘、前后带旋转辐条的车轮、以及前灯（射出柔和的暖金色体积光锥）。
  2. **形态传神的 3D 鹈鹕**：标志性的修长带钩鸟喙、饱满大喉囊、微倾迎风的流线身体、握住车把的翅膀、随踩踏循环上下蹬踏的双腿，以及身后迎风剧烈飘动的流光红围巾。
  3. **高级材质对比**：车架采用暗拉丝金属 + 霓虹微光勾边，鹈鹕呈温润半透明陶瓷/玉石光泽（带强烈的冷青与暖金双色边缘光），坚决避免廉价塑料感。

二、WGSL Compute Shader 核爆特效：120,000 颗（12 万）实时 GPU 物理粒子
使用 WGSL Compute Shader（`workgroup_size(64)`）实时并行驱动 12 万颗动态发光粒子，分为三层物理联动特效：
1. **气动尾流与流光气旋（约 6 万粒子）**：粒子从鹈鹕的鸟喙、翅膀尖、红围巾与高速旋转的车轮边缘不断剥离，受 3D Curl-Noise 湍流场与向后风速驱动，在空中拉出极其丝滑、如流体丝绸般的暖金与冰蓝速度气旋长尾。
2. **雨夜疾风与车轮飞溅水花（约 4 万粒子）**：斜落穿透车灯光锥的密集雨丝，落到湿润路面瞬间反弹成微光水花；后轮高速滚动持续向后甩出带重力抛物线的发光水雾弧线。
3. **「粒子解构 / 能量过载」一键炫技大招（约 2 万核心粒子 + 交互）**：按住空格键或点击按钮，鹈鹕车身周围爆发出强烈的电磁流光脉冲，整片 12 万粒子瞬间被高速卷入螺旋气流并触发加速冲刺，松开后丝滑回流贴合车身。

三、电影级雨夜镜面公路与镜头语言
- **实时镜面湿润路面**：鹈鹕下方是一条无限向后高速流动的深色雨夜湿润柏油路面，呈现清晰的**鹈鹕与车灯镜像倒影**、流动的路灯色块反光以及不断向两侧掠过的速度光轨。
- **相机与交互**：
 - 默认采用极富电影张力的**低机位侧面跟拍 + 缓慢动态环绕运镜**，同时支持鼠标左键 360° 自由环绕观察、滚轮推拉特写。
 - 鼠标在空中划过时，会对周围的 12 万粒子产生真实的**风场扰动/引力拨动**效果。
 - 画面极简干净：右上角保留硬核技术角标 `WebGPU · 120,000 Particles · 60 FPS`，底部仅留极简两键：`[能量冲刺 / 解构]` `[视角切换：侧面跟拍 / 自由环绕]`。

WebGPU 工程健壮性要求（务必严格遵守）：
- 所有 Uniform 与 Storage Buffer 结构体严格遵循 WGSL 16 字节对齐（统一用 `vec4<f32>` 打包），避免任何对齐或绑定组校验错误。
- 使用 `depth24plus` 深度缓冲渲染 3D 鹈鹕与单车实体，粒子与车灯光锥采用关闭深度写入的加法混合（Additive Blending）与柔和圆形辉光片元，并开启 ACES 色调映射与高分屏 DPR 适配；不支持 WebGPU 的浏览器显示简洁提示。以及给我录制成视频
```

More GPT-6.3 Astra motion design: [motionvideo.xyz/model/gpt-6-3-astra](https://motionvideo.xyz/model/gpt-6-3-astra?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)
