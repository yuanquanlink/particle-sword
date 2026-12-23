# Particle Sword · 御剑 (Particle Arsenal)

> An interactive desktop hand-gesture particle-sword visual experience packaged with **Electron**.

## Quick Start

```bash
npm install
npm start
```

Build portable Windows `.exe`:

```bash
npm run dist
```

## Files

- `index.html` — Visual canvas & gesture interaction
- `main.js` — Electron desktop wrapper
- `package.json` — Scripts & electron-builder config
- `生成EXE说明.md` — Packaging notes

## 开发历程

- 2026-07-27：御剑网页版，以及 Electron 桌面封装 1.0.0。
- 2026-07-28、07-29：同一项目目录下的两个手势交互实验版本（群体流动版、飞剑阵版），未进入仓库。
- 2026-12-22：公开发布。

- [开发历程](docs/development-history.md)

**设计文档**

- [交互设计整理](docs/design/interaction-design.md)

**验证记录**

- [验证记录说明](docs/verification/verification-notes.md)

**有意思的小部分**

- [Electron 桌面封装](docs/parts/desktop-packaging.md)
- [手势与状态](docs/parts/gesture-states.md)
