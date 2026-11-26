# 发布指南（永久公网托管）

这个目录已经是「可直接上传」的纯静态站点：`index.html` 在根目录，所有资源都是相对路径，放在子路径（如 `https://xxx.github.io/仓库名/`）下也能正常跑，已实测通过。
`.nojekyll` 已包含，防止 GitHub Pages 的 Jekyll 过滤文件。
体积 27 MB / 47 个文件，最大单文件 8.3 MB（MediaPipe WASM），没有超过各家的单文件限制。

## 方案 A：GitHub Pages（推荐，免费永久）

1. 在 GitHub 新建仓库，比如 `christmas-tree`，可见性选 Public
2. 进入仓库 → **Add file → Upload files**
3. 把本目录里的**所有文件和文件夹**一起拖进去（是「目录里的内容」，不是把整个文件夹拖进去）
4. 底部写个提交说明，点 **Commit changes**
5. 仓库 **Settings → Pages** → Source 选 **Deploy from a branch** → Branch 选 `main` + `/ (root)` → Save
6. 等 1–2 分钟，地址是：`https://你的用户名.github.io/仓库名/`

以后要改内容，重新上传同名文件提交一次即可，Pages 会自动重新发布。

## 方案 B：Cloudflare Pages（上传更快，国内访问更稳）

1. 打开 Cloudflare Dashboard → **Workers & Pages → Create → Pages → Upload assets**
2. 把本目录直接拖进去，项目名随意
3. 部署完成后得到 `https://项目名.pages.dev`

不需要构建命令，Build command 留空、Output directory 填 `/`。

## 上传前的自查（已替你做过）

- 无绝对路径（没有 `/lib/...` 这种写法），子路径部署已验证：canvas 正常、WebGL 正常、MediaPipe 输出 `Graph successfully started running`
- importmap 里 three 与 addons 都指向本地 `./lib/`
- 仅有的两个 404 是 `favicon.ico` 和按设计不存在的 `images/manifest.json`，不影响运行

## 想换自己的照片

改完 `images/` 和 `images/manifest.json` 后重新上传这两个文件即可。

## 可选瘦身

`lib/mediapipe/wasm/vision_wasm_nosimd_internal.js/.wasm` 约 8.7 MB，只有极老的浏览器（不支持 WebAssembly SIMD）才会用到。删掉可把体积降到 18 MB 左右，现代浏览器不受影响。
