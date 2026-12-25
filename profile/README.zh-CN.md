## Minigame Labs

[English](README.md) | [中文](README.zh-CN.md)

我们做 **Migo** —— 面向 Canvas / WebGL 小游戏的嵌入式原生运行时。

把它嵌进你的 App，HTML5 与小游戏内容即可原生运行：引擎版本由你自己钉死，而不是随 OEM
与系统更新漂移的系统 WebView。它是**游戏容器，不是浏览器**——没有 DOM、没有 CSS、
没有布局引擎，需要这些的内容不是它的目标。

### 我们发布什么

| | |
|---|---|
| **[migo-runtime](https://github.com/minigame-labs/migo-runtime)** | 运行时的发布仓库。Rust 核心、V8、Skia。Android · iOS · macOS · Linux · Windows · OpenHarmony 的 SDK 包，x86_64 与 arm64，由 CI 构建，附校验和与 SBOM 发布。 |
| **[migo-bench](https://github.com/minigame-labs/migo-bench)** | Migo 对比系统 WebView：同一游戏、同一设备、同一场次。原始行与测量方法都在仓库里。 |
| **[migo-examples](https://github.com/minigame-labs/migo-examples)** | 宿主集成示例。 |
| **[migo-web-adapter](https://github.com/minigame-labs/migo-web-adapter)** | 为假定浏览器环境的引擎提供浏览器式 BOM/DOM 表面。Pixi、Phaser、three.js、Babylon.js、PlayCanvas、Egret 不改一行即可在其上运行，Godot 4 的 Web 导出（WebAssembly、WebGL 2、AudioWorklet）、Defold 1.14 的 HTML5 包，以及 Unity（团结引擎）、Bevy、SDL2、raylib 的 Web 构建也一样；Cocos Creator 的 Web 构建尚未验证，不作声明。 |
| **[migo-wx-adapter](https://github.com/minigame-labs/migo-wx-adapter)** | 发布小游戏形状的全局对象，别名到运行时自己的能力上。Cocos Creator、LayaAir 与 Unity（团结引擎）的小游戏构建在其上运行。 |

引擎只安装一个能力表面 `migo.*`，本身不含任何 adapter 代码。内容期待的其余一切都是独立、
可组合的包——按需选零个、一个或两个。

`migo.*` 对齐小游戏平台的 API：平台文档列出的每个 API，在 Android、iOS、macOS 上都有答案，
Linux 与 Windows 只差少数几个硬件类接口。OpenHarmony 也已覆盖绝大多数接口，但目前只在模拟器上测试过，
蓝牙与相机等尚未验证。每个 API 在每个平台上的情况、
是否经一致性测试验证，见 [API 平台支持](https://minigame-labs.com/docs/capabilities/api-support/)。

不只是测试场景：完整的游戏不改一行、用它们自己的工具链构建，在 Linux 上无未捕获错误地进到标题页。
PixiJS 的 [Bubbo Bubbo 与 Puzzling Potions](https://github.com/pixijs/open-games) 经 web adapter，
网页字体、Spine 动画和声音都在内；Godot 的
[Dodge the Creeps](https://github.com/godotengine/godot-demo-projects/tree/master/2d/dodge_the_creeps)
由 Godot 4.7 导出——40 MB WebAssembly、WebGL 2、音频走 AudioWorklet——同样经 web adapter；
three.js 自带的第一人称示例游戏（games_fps：glTF 关卡、八叉树碰撞、阴影），经 web adapter；
还有为一致性套件用 Cocos Creator 3.8 编写、由编辑器构建到小游戏目标的两个关卡（其中一个用 WebAssembly 版 Box2D、粒子和音效），经小游戏 adapter；
由 LayaAir 自己的构建工具构建到小游戏目标的 LayaAir 3.4.3 关卡（WebAssembly 版 Box2D、音效），经小游戏 adapter；
以及由 Defold 自己的构建工具打包为 HTML5 的 Defold 1.14.1 关卡（Box2D、GUI、音效），经 web adapter。

### 数字，连同它们不成立的地方

Android 上对比系统 WebView，三款真实游戏，同一场次，交错测量、逐格温控：

- **内存：少 27–50%。** WebView 按公平口径计算，含它独立的渲染进程。
- **CPU：低 2.4–2.9×**，按核簇逐个计数的 CPU 周期少 3.7–4.2×。
- **帧率：打平。** 两侧中位数都是 60 fps。两边都跑 V8，所以我们不声称 JavaScript 更快，
  以后也不会。
- **启动：两款游戏首帧明显更快，两款可玩更快——第三款更慢。** 在那款 Phaser 游戏上，本场次 Migo
  到可玩比 WebView 晚 27%，首帧差在噪声本底之内。benchmark 连同区间把这写出来，而不是略过。

以上是 v0.9.20 的数字（2026-12-01/02，华为 Mate 30）。Phaser 那款的内存优势比 v0.9.19 公布的 45% 小，
这是引擎做对了：v0.9.19 根本没分配 Phaser 渲染目标要的深度/模板缓冲（GLES 3 驱动拒绝那个格式，缓冲没有存储）；
v0.9.20 按 WebView 的做法分配了它们，约 60 MB GPU 内存。benchmark 记录了二分定位与重测
（[RESULTS §9.5](https://github.com/minigame-labs/migo-bench/blob/main/RESULTS.md)）。

以上每一个数字都是 Android。OpenHarmony NEXT 上的性能是另一个问题、另一个答案，
它被写下来了，而不是靠暗示。

### 试用

从[发布页](https://github.com/minigame-labs/migo-runtime/releases)取一个 SDK 包，用它的
`SHA256SUMS.txt` 校验，再从 [migo-examples](https://github.com/minigame-labs/migo-examples)
里的宿主示例起步。各平台的接入见[开发者文档](https://minigame-labs.com/docs/)。

---

以 [Migo Binary License 1.0](https://github.com/minigame-labs/migo-runtime/blob/master/LICENSE) 发布：
开发、测试与评估不限规模、免费；年收入不超过 100 万美元、月活不超过 300 万时，可免费嵌入
自己的 App 上线。v0.9.19 及更早的版本仍适用发布时的 BSL 1.1。
许可洽谈：[licensing@minigame-labs.com](mailto:licensing@minigame-labs.com)。
