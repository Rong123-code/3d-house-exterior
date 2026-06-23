# 3D House Exterior

一个基于 Three.js 的单文件 3D 房屋外部展示页面，支持旋转查看和 24 小时时间光照调节。

## Features

- 完整 3D 房屋外观建模
- 庭院、车库、围栏、树木、花坛、路灯、门窗灯光
- 鼠标旋转和缩放查看
- 24h 时间滑杆
- 早晨 / 中午 / 傍晚 / 夜晚快捷光照切换
- 只有一个 `index.html`，可直接部署到 GitHub Pages

## Preview Locally

直接打开 `index.html`，或在项目目录启动一个静态服务：

```bash
python -m http.server 4173
```

然后访问：

```txt
http://127.0.0.1:4173/index.html
```

## Deploy With GitHub Pages

1. 打开仓库的 `Settings`
2. 进入 `Pages`
3. `Source` 选择 `Deploy from a branch`
4. `Branch` 选择 `main`
5. 文件夹选择 `/root`
6. 保存后等待 GitHub Pages 发布

发布后页面通常会出现在：

```txt
https://Rong123-code.github.io/3d-house-exterior/
```
