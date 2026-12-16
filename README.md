# Room Canvas · 空间画布（GitHub Pages 静态站点）

基于 [wutiangangwtg-art/room-canvas-starter](https://github.com/wutiangangwtg-art/room-canvas-starter) 改造，去除 Node 本机服务依赖，部署为 GitHub Pages 静态站点。

## 本地预览

需要 Node.js 22+，在仓库根目录运行：

```sh
npm install
npx serve .
```

## 改造说明

- 项目数据由原来的 `/api/project` 改为静态读取 `example/project.json`。
- three.js 及几何插件模块内联到 `vendor/`，不再依赖本机 `node_modules`。
- 贴图与内置样板图直接放在 `textures/`、`samples/`。
- 静态站点不提供本机 Blender 精细渲染（`npm run studio` 功能），仅可查看内置样片与实时取景截图。
- 部署由 `.github/workflows/deploy.yml` 推送到 GitHub Pages。
