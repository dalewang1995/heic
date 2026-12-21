# 图片格式转换 · HEIC 转 JPG / PNG

[English](README.md) | 简体中文

纯浏览器图片格式转换工具。拖进 iPhone 拍的 HEIC，或者任何 PNG / JPG / WebP / AVIF / GIF，选好目标格式直接下载。文件全程留在你的设备上——不上传、不排队、不用注册。

[打开在线工具](https://heic.dalewang1995.workers.dev/)

![图片格式转换界面](docs/screenshot-zh.png)

## 功能

- 支持 HEIC / HEIF、PNG、JPG、WebP、AVIF、GIF、BMP，单张最大 64MP
- HEIC 解码在本地通过 WebAssembly 解码器（约 700KB，首次转换时加载）和 Canvas 完成，图片不离开设备
- 批量转换在本地排队执行，不会撑爆内存；支持单张下载和一键打包下载
- 输出文件不带 EXIF，位置信息一并清掉
- 中英文界面切换，首次访问按浏览器语言自动选择
- 没有服务器，没有数据库，关掉页面什么都不留

## 仓库说明

这个仓库保存的是线上部署的静态构建产物，没有构建步骤：`index.html` 直接加载 `assets/` 下带哈希的 CSS / JS 文件，首次转换 HEIC 时才按需加载解码器分块。

```text
.
├── index.html
├── favicon.svg
├── assets/
│   ├── index-DtsBs515.js           # 应用主包
│   ├── react-Br0ptrPz.js           # React 运行包
│   ├── rolldown-runtime-4tVxZq34.js
│   ├── style-Dv1QfNO_.css
│   └── heic-decoder-DW_0uCfD.js    # 按需加载的 HEIC 解码器（WebAssembly）
├── docs/
│   ├── screenshot-en.png
│   └── screenshot-zh.png
├── .assetsignore
├── wrangler.toml                   # Cloudflare Worker 静态资源部署配置
├── README.md
└── README.zh-CN.md
```

## 本地运行

用任意静态文件服务器打开仓库根目录即可：

```bash
npx serve .
```

项目使用原生 ES Modules 并会请求静态资源，直接双击 `index.html` 以 `file://` 打开无法运行。

## 部署

站点就是纯静态文件。部署到 Cloudflare Workers 静态资源：

```bash
npx wrangler deploy
```

`wrangler.toml` 把资源目录设为仓库根目录；`.assetsignore` 会把 README、截图和配置文件排除在上传的站点之外。

## 技术栈

原生 HTML / CSS / JS（React + Vite / Rolldown 构建），WebAssembly HEIC 解码器加 Canvas 重新编码，托管在 Cloudflare，无后端。
