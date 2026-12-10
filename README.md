Merry Christmas · christmas-tree v17.6

一棵会缓慢旋转的圣诞树，单文件纯前端实现（Canvas 2D + 手写 3D 投影），无任何外部依赖、无构建步骤。

## 效果

- 锥形颗粒树身，约 2100 个发光点形成体积感
- 双股螺旋灯串，独立相位闪烁
- 46 颗装饰球，随机配色
- 树顶五角星，呼吸式光晕
- 深度排序 + 远景雾化，旋转时有真实前后遮挡
- 飘雪、地面暖光、暗角

## 交互

- 拖动：旋转 / 俯仰
- 滚轮：缩放
- 松手后带惯性，静止后自动旋转

## 文件

- `index.html` —— 全部内容（HTML + CSS + JS 内联，约 300 行）

## 本地打开

双击 `index.html` 即可，无需服务器。

## 部署

GitHub Pages：仓库 Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` / `root`。
