# christmas-tree

一棵用**金色灯线**做成的圣诞树，单文件网页。

> 目前线上版本：`christmas-tree-v17.6`（仓库名沿用了旧链接，内容已全部重做）

## 效果

- 深夜里先亮起一颗星，星光划过夜空落到树尖
- 灯线一圈一圈从顶上垂下来，最后长成一棵完整的金色圆锥圣诞树
- 树身是 46 圈缠绕的灯带 + 螺旋灯线 + 闪烁碎钻，配礼球、树顶星芒、地面光池
- 背景：远处林线、地平线薄雾、星空、飘雪，偶尔有金色烟花在树后炸开
- 底部手写体文案：`yeye happy everyday`（单色金色，改字只改一行）

## 跑起来

```bash
open index.html     # macOS
start index.html    # Windows
xdg-open index.html # Linux
```

单文件、无框架、无构建，`index.html` 双击就能看。

## 部署（GitHub Pages）

1. 推到 `main` 分支
2. Settings → Pages → Source: **Deploy from a branch** → **main** / **/(root)**
3. 一分钟后访问 `https://<用户名>.github.io/<仓库名>/`

## 想改哪里

| 想改 | 位置 |
| --- | --- |
| 文案 | `<p class="tagline">` 里的字 |
| 单色（金 / 粉 / 蓝） | 把 `rgba(255,xxx,xxx,…)` 里的灯线颜色统一换掉；`#ffe9c6` 是文案色 |
| 树高 / 树宽 | `TREE_H` / `R_MAX` |
| 灯带圈数 | `RINGS` |
| 生长速度 | 环的 `start = 1.05 + t * 3.55`，把 `3.55` 调小就是长得更快 |
| 旋转速度 | `rot += 0.105 * dt` |
| 定帧截图 | 在链接后加 `?t=9.5`，画面会停在 9.5 秒 |
