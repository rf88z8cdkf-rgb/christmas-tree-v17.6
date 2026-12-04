# christmas-tree v17.6

单文件 3D 粒子圣诞树页面（Canvas 2D 渲染，无外部依赖）。

- 线上访问：https://rf88z8cdkf-rgb.github.io/
- 最新源码：https://github.com/rf88z8cdkf-rgb/rf88z8cdkf-rgb.github.io/blob/main/index.html

## ⚠️ 版本说明

本仓库的 `index.html` 是 v17.6 初版快照，不带音乐和照片。
带「背景音乐开关 + 环绕相框」的最新版以上面链接的仓库为准。

## 特性（最新版）

- 2200+ 粒子构成的分层树冠，随屏幕尺寸自适应密度
- 螺旋灯带追逐灯效、108 颗彩灯闪烁
- 顶端五角星旋转星芒 + 呼吸光晕
- 飘雪与星空背景，鼠标/手指拖动旋转整棵树
- 距离今年圣诞节的实时倒计时
- 背景音乐开关（浏览器合成音乐盒《Jingle Bells》，无需音频文件）
- 照片相框环绕圣诞树（在 `PHOTOS` 数组里填图片地址即可）

## 怎么换成自己的照片

在 `index.html` 里找到：

```js
var PHOTOS = [];
```

换成：

```js
var PHOTOS = [
  { src: "photos/us-1.jpg", caption: "2024 冬天" },
  { src: "https://example.com/a.jpg", caption: "杭州" }
];
```

图片可以是仓库内的相对路径，也可以是外部 URL；不填则不显示任何相框。
