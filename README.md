# 星球骑士 · Planet Knight

一个 2D 像素风的单页小游戏原型（纯 HTML + Canvas，无构建依赖），代码全部在 `index.html` 的 `<script>` 里，视频素材在 `assets/voyage.mp4`。

## 本地运行

```bash
npm install
npm run dev      # 打开 http://localhost:5173
```

## 协作方式

1. 仓库为唯一真源，所有修改通过分支 + Pull Request 或直接推送。
2. 实时共同编辑：装 **Live Share** 扩展 → 打开本项目文件夹 → `Share (Read/Write)` → 把 join 链接发给同伴。
3. 云端环境：`https://codespaces.new/yyyang929-cloud/planet-knight`，创建后 `npm run dev`，5173 端口自动开预览。

## 目录

```
index.html                 # 全部页面结构 / 样式 / 游戏逻辑
assets/voyage.mp4          # 过场演出视频
devcontainer/              # Codespaces 配置（Node20 + 自动装依赖 + 端口预览）
```
