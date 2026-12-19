## Build

1、Build Environment

- Node.js [link](https://nodejs.org/en)

- pnpm ：`npm i -g pnpm`

- Go [link](https://go.dev/)

- Wails [link](https://wails.io/) ：`go install github.com/wailsapp/wails/v2/cmd/wails@latest`

2、Pull and Build

```bash
git clone https://github.com/assassin321/SingBoxGUI.git

cd SingBoxGUI/frontend

pnpm install --frozen-lockfile && pnpm build

cd ..

wails build
```

## 开源协议与项目支持

本项目遵循 **GPL-3.0** 开源许可协议发布。

SingBoxGUI 的稳定运行与高性能表现离不开以下卓越的开源项目支持，特此致谢：

* [GUI.for.SingBox](https://github.com/GUI-for-Cores/GUI.for.SingBox) - 基于 Wails 构建的 SingBox 桌面控制端
* [sing-box](https://github.com/SagerNet/sing-box) - 通用代理平台
* [Wails](https://wails.io/) - 跨平台原生框架体系