# 生成可直接运行的 EXE

前提：在 Windows 安装 Node.js LTS（安装时保持默认选项即可）。

1. 在本文件夹空白处按住 Shift 并右键，选择“在终端中打开”。
2. 依次执行：

```powershell
npm install
npm run dist
```

3. 完成后，`dist` 文件夹中会生成 `御剑-Particle-Arsenal-1.0.0.exe`。
4. 将该 EXE 发给对方即可。对方双击运行后允许摄像头权限即可使用。

说明：应用的 Three.js 与 MediaPipe 手势模型目前通过网络加载，因此首次启动和使用时需要可访问网络。
