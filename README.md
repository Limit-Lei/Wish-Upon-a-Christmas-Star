# 圣诞星愿 · Wish Upon a Christmas Star

> 用手势点亮一颗由光、粒子与回忆构成的圣诞树。
>
> An interactive 3D Christmas tree built with Three.js and MediaPipe Hands.

![圣诞星愿 · 合拢态](docs/preview.jpg)

## ✨ 项目简介

这是一个**纯前端、单文件应用**：所有 HTML / CSS / JavaScript 都写在 `index.html` 中，Three.js 与 MediaPipe Hands 以本地 vendor 资源的形式随仓库提供，不依赖任何 CDN，也不需要构建步骤。打开页面即可看到由约 1.9 万颗粒子、实例化挂饰、糖果杖和照片云组成的圣诞树。

- **合拢态**：所有元素聚合成一棵圣诞树，缓慢旋转。
- **散开态**：树化作无序星云，照片与挂饰在空间中漂浮，可用手掌转动视角。
- **照片放大态**：抓取一张照片拉到镜头前，背景保持散开态并压暗，画框带有金色辉光。
- **原创配乐**：Web Audio API 实时合成的圣诞氛围音乐，首次交互淡入，可一键静音。

| 散开态 | 照片放大态 |
| :---: | :---: |
| ![散开态](docs/scatter.jpg) | ![照片放大态](docs/focus.jpg) |

照片支持上传，并保存在浏览器 IndexedDB 中，刷新后仍然保留；图片不会上传到任何服务器。

## 🖐 手势与操作

| 手势 | 动作 | 效果 |
| --- | --- | --- |
| ✊ 握拳 | 合拢 | 所有元素重新聚合成圣诞树 |
| 🖐 张开五指 | 散开 | 圣诞树散落为漂浮星云 |
| ↻ 转动手掌 / 横向移动 | 环视 | 散开态下调整相机方位、俯仰与轻微滚转 |
| 🤏 拇指 + 食指捏合 | 抓取 | 放大最近的/指向的照片，松开回到星云 |
| ♪ 右侧音符按钮 | 音乐 | 开启 / 静音原创背景配乐 |

没有摄像头也可以完整体验：

- 鼠标拖拽：旋转视角
- 滚轮：缩放
- 点击照片：放大 / 退出
- 右侧栏：合拢、散开、开启摄像头、上传照片、说明
- 键盘：`1` 合拢 · `2` 散开 · `U` 上传 · `C` 摄像头 · `ESC` 退出放大

首次开启手势时，浏览器会加载约 16 MB 的手势引擎资源（wasm + 模型），通常需要 10–20 秒；之后会被浏览器缓存。

## 🎵 背景音乐

页面内置一段原创的圣诞氛围配乐 **「Wish Upon a Star」**，由 Web Audio API 实时合成：

- 不包含任何录音制品、外部音频文件或受版权保护的旋律，可随仓库一起分发；
- 首次点击 / 触摸 / 按键后柔和淡入，右侧音符按钮可随时静音；
- 进入照片放大态时会自动降低音量，退出后恢复。

如果你想替换成自己的音乐，请使用你拥有版权或已获得授权的音频文件，并自行承担版权责任。**请勿将商业歌曲或未授权音频提交到公开仓库。**

## 📸 照片

- 点击「上传你的照片」或把图片拖入页面。
- 最多 14 张；首次上传时会自动替换内置示例照片。
- 图片在本地 Canvas 中缩放后作为纹理使用，并写入 IndexedDB。
- 「恢复示例」可清空上传并恢复示例照片。

## 🧊 状态切换

所有状态之间通过弹簧阻尼与位置/四元数插值平滑过渡：

```text
closed（合拢） ⇄ scatter（散开） ⇄ focus（照片放大）
```

- 握拳始终回到 `closed`，并自动退出放大态。
- 张手进入 `scatter`，相机手势仅在散开态生效。
- 捏合在散开态抓取照片进入 `focus`；松开或按 `ESC` 返回。
- 照片云、挂饰、礼物盒、粒子分别使用独立的插值路径，避免生硬的整体缩放。

## 🛠 技术栈

- **Three.js r160**：场景、相机、材质、InstancedMesh、EffectComposer
- **GLSL / ShaderMaterial**：粒子树、背景、照片画框、电影感后期
- **UnrealBloomPass**：辉光；自定义 ShaderPass：暗角、颗粒、轻微色差
- **InstancedMesh**：金色/绿色/红色挂饰球、方块、糖果杖（约 300+ 实例）
- **MediaPipe Hands**：21 点手部关键点、握拳/张手/捏合识别、手掌旋转与位移映射
- **Web Audio API**：原创程序化配乐，PAD / 铃铛 / 雪橇铃 / 低频实时合成
- **IndexedDB**：上传照片持久化
- 无构建工具、无框架、无 CDN

## 🚀 本地运行

由于使用了 ES Modules 与 `fetch`，请通过 HTTP 服务访问，不要直接双击 `index.html`。

```bash
cd Wish-Upon-a-Christmas-Star
python -m http.server 8080
# 或者：npx serve .
```

打开 `http://localhost:8080`。

> 摄像头在非安全上下文下不可用。`localhost` 属于安全上下文；部署到服务器时请使用 **HTTPS**。

推荐使用最新版 Chrome / Edge（需要 WebGL2）。移动端浏览器也可运行，但建议在桌面端体验手势。

## 📁 目录结构

```text
.
├── index.html                  # 应用本体：HTML + CSS + JS（单文件）
├── vendor/
│   ├── three/                  # Three.js r160 与所需 addons
│   └── hands/                  # MediaPipe Hands：wasm / tflite / 资源
├── docs/                       # README 预览图
├── LICENSE
├── THIRD_PARTY_NOTICES.md
└── .gitignore
```

## 🔒 隐私

- 摄像头画面只在本地浏览器中处理，不会上传。
- 上传的照片只保存在当前浏览器的 IndexedDB 中，不会发送到服务器。
- 背景音乐由浏览器实时合成，不请求任何外部音频。
- 页面不包含统计脚本、第三方请求或远程字体。

## 📄 License

本项目代码以 [MIT License](LICENSE) 开源。

第三方依赖及模型版权见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

---

如果这棵树让你想起某个人，欢迎把它分享给对方。🎄
