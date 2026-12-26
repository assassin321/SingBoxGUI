<h1 align="center">
  <img src="./build/appicon.png" alt="Clash" width="128" />
</h1>

<h1 align="center">SingBoxGUI</h1>

<h3 align="center">Modern <a href="https://github.com/SagerNet/sing-box">SingBox</a> GUI</h3>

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

## Acknowledgement

SingBoxGUI was based on or inspired by these projects and so on:

* [GUI.for.SingBox](https://github.com/GUI-for-Cores/GUI.for.SingBox) - 基于 Wails 构建的 SingBox 桌面控制端
* [sing-box](https://github.com/SagerNet/sing-box) - 通用代理平台
* [Wails](https://wails.io/) - 跨平台原生框架体系

## License

GPL-3.0 License. See [License here](./LICENSE) for details.