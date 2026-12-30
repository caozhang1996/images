# images —— 用 GitHub Actions 自动构建 Docker 镜像并推送到 GHCR

这个仓库演示一套小白可上手的镜像构建流程：

```
你 push 代码到 GitHub
        │
        ▼
GitHub Actions 自动执行 .github/workflows/*.yml
        │  docker build
        ▼
构建结果推送（push）到 GitHub Container Registry：ghcr.io/<用户名>/<镜像名>:<tag>
        │
        ▼
其他机器 docker pull ghcr.io/<用户名>/<镜像名>:latest 即可使用
```

## 目录结构

```
images/                              ← 仓库根目录（仓库名就叫 images）
├── README.md                        ← 本说明
├── .github/
│   └── workflows/
│       ├── build-ubuntu2404.yml     ← 只负责构建 ubuntu2404 镜像
│       └── build-crosscompile.yml   ← 只负责构建 crosscompile 镜像
└── images/
    ├── ubuntu2404/
    │   └── Dockerfile               ← 第 1 个镜像
    └── crosscompile/
        └── Dockerfile               ← 第 2 个镜像
```

规则：**一个镜像一个目录，目录里固定的文件名 `Dockerfile`**。

## 两个镜像互不影响是怎么做到的

每个 workflow 的 `on.push.paths` 只监听自己的目录：

| 你改了什么 | 触发的 workflow | 推送的镜像 |
|---|---|---|
| `images/ubuntu2404/**` | build-ubuntu2404 | `ghcr.io/caozhang1996/ubuntu2404:latest` + `:<commit sha>` |
| `images/crosscompile/**` | build-crosscompile | `ghcr.io/caozhang1996/crosscompile:latest` + `:<commit sha>` |
| 推送 `v*` 标签（如 `v0.1.0`） | 只有 build-crosscompile | `ghcr.io/caozhang1996/crosscompile:v0.1.0` + `:latest` + `:<commit sha>` |

没改的那个目录不会触发对应的 workflow，所以不会重建、不会产生新版本。
两个镜像在 GHCR 上是两个独立的包（Package），各自有独立的 `latest` 和版本历史。

> 注意：`images/crosscompile/Dockerfile` 的 `FROM` 是
> `ghcr.io/caozhang1996/ubuntu2404:latest`，所以构建 crosscompile 前
> ubuntu2404 必须已经成功推送到 GHCR。

## 版本 tag 工作流（例如 v0.1.0）

`build-crosscompile.yml` 监听了 `tags: ['v*']`，而 `build-ubuntu2404.yml`
只监听 `branches: [main]`、没有 `tags`。所以给 crosscompile 打版本标签时：

```bash
# 1. 切开发分支，修改代码
git checkout -b feat/v0.1.0
# ... 修改 images/crosscompile/Dockerfile ...
git add .
git commit -m "Add OpenCV and Eigen to /opt/3rdparty"
git push origin feat/v0.1.0          # 推分支不会触发任何构建（branches 只写了 main）

# 2. 在 GitHub 网页上：仓库 -> Releases/Tags -> Create a new tag
#    输入 v0.1.0，Target 选 feat/v0.1.0 的最新 commit
```

创建 tag 后：
- `build-crosscompile.yml` 被触发（GitHub 对 tag 推送不做 paths 过滤），
  构建并推送 `crosscompile:v0.1.0`（同时有 `:latest` 和 `:<完整commit sha>`）
- `build-ubuntu2404.yml` 不会被触发，不会重新构建 ubuntu2404

如果想验证/使用指定版本：

```bash
docker pull ghcr.io/caozhang1996/crosscompile:v0.1.0
```

> 如果不想让打 tag 时顺便移动 `latest`，把 `build-crosscompile.yml` 里
> metadata-action 的 `type=raw,value=latest` 那一行删掉即可。

## crosscompile 镜像里有什么

- Ubuntu 24.04 基础环境（来自 ubuntu2404 镜像）
- ARM64 交叉编译工具链（`aarch64-linux-gnu-gcc/g++`、cmake、make、ninja 等）
- OpenCV 4.9.0（含 opencv_contrib）和 Eigen 3.3.7，从源码编译并安装到
  `/opt/3rdparty` 下，目录结构与 `/opt/ubt_3rdparty` 一致：
  - `/opt/3rdparty/OpenCV/include/opencv4`、`/opt/3rdparty/OpenCV/lib/libopencv_*.so`
  - `/opt/3rdparty/OpenCV/lib/cmake/opencv4`、`/opt/3rdparty/OpenCV/share/opencv4`
  - `/opt/3rdparty/Eigen3/include/eigen3`、`/opt/3rdparty/Eigen3/share/eigen3/cmake`
  - 已设置 `CMAKE_PREFIX_PATH=/opt/3rdparty/OpenCV:/opt/3rdparty/Eigen3`、
    `LD_LIBRARY_PATH=/opt/3rdparty/OpenCV/lib`，`find_package(OpenCV)` /
    `find_package(Eigen3)` 即可找到。
- OpenCV 编译的模块（`BUILD_LIST`）：主模块 `core,calib3d,features2d,flann,imgproc,
  imgcodecs,videoio,highgui,objdetect,photo,stitching,video,dnn,ml`，contrib 模块
  `aruco,bgsegm,bioinspired,ccalib,datasets,dnn_objdetect,dnn_superres,dpm,face,
  freetype,fuzzy,hfs,img_hash,intensity_transform,line_descriptor,mcc,optflow,
  phase_unwrapping,plot,quality,rapid,reg,rgbd,saliency,shape,stereo,structured_light,
  superres,surface_matching,text,tracking,videostab,viz,wechat_qrcode,xfeatures2d,
  ximgproc,xobjdetect,xphoto`。
  参考环境 `/opt/ubt_3rdparty/OpenCV/lib` 里的 `libopencv_cuda*`（含 `cudev`）需要
  CUDA Toolkit + GPU，本 Dockerfile 中 `-DWITH_CUDA=OFF` 未编译。

编译时 `find_package(OpenCV)` / `find_package(Eigen3)` 会自动找到；
也可以显式指定 `-DCMAKE_PREFIX_PATH=/opt/3rdparty/OpenCV:/opt/3rdparty/Eigen3`。

## 首次使用要做的 3 件事

1. **确认默认分支是 `main`**
   两个 workflow 里写的是 `branches: [main]`。如果仓库默认分支是 `master`，
   把两个文件里的 `main` 改成 `master`，或者把分支改名。
2. **推送代码触发构建**
   ```bash
   git add .
   git commit -m "Add Dockerfiles and workflows"
   git push origin main
   ```
   然后打开 GitHub 仓库页面 → **Actions** 标签页，可以看到两个 workflow 运行；
   第一次运行完，去个人主页 → **Packages** 标签页，就能看到 `ubuntu2404`、`crosscompile` 两个包。
3. **把包改成 Public（如果其他机器不想登录就能拉）**
   在 GitHub 网页 → 你的头像 → **Packages** → 点某个包 →
   **Package settings** → **Change visibility** → Public。
   默认是 Private，其他机器拉取时需要先 `docker login ghcr.io`。

## 在其他机器上拉取镜像

```bash
# 公开包：直接拉，无需登录
docker pull ghcr.io/caozhang1996/ubuntu2404:latest
docker pull ghcr.io/caozhang1996/crosscompile:latest

# 私有包：先登录（密码填 GitHub Personal Access Token，需要 read:packages 权限）
echo <TOKEN> | docker login ghcr.io -u caozhang1996 --password-stdin
docker pull ghcr.io/caozhang1996/ubuntu2404:latest
```

在 metafile（如 `thor-jp7.0_crosscompile.yml`）里把 `image:` 改成
`ghcr.io/caozhang1996/crosscompile:latest` 即可；`volumes_from` 里的镜像同理，
需要自己构建并推到自己的 GHCR 后再替换。

## 以后想加第 3 个镜像

1. 新建目录 `images/<新镜像名>/`，里面放 `Dockerfile`
2. 复制 `.github/workflows/build-ubuntu2404.yml` 改名为 `build-<新镜像名>.yml`
3. 把这个文件里的三处改掉：
   - `paths` 里的 `images/ubuntu2404/**` → `images/<新镜像名>/**`
   - `context: images/ubuntu2404` → `images/<新镜像名>`
   - `tags` 里的 `ubuntu2404` → `<新镜像名>`
4. push 即可

## 常见问题

- **Actions 报错 `denied: permission_denied`**：检查 workflow 里有没有
  `permissions: packages: write`，以及仓库 Settings → Actions → General 权限是否允许。
- **`docker pull` 报 401/unauthorized**：包还是 Private 且没有 `docker login ghcr.io`。
- **镜像名/用户名含大写**：GHCR 要求全小写。GitHub 用户名有大写时，ghcr 地址里要手写成小写。
- **只想改构建的平台**：改 workflow 里的 `platforms:`，
  给 Thor/Jetson（ARM64）用就保留 `linux/arm64`。
- **构建太慢**：workflow 已配置 `cache-from/cache-to: type=gha`，重复构建会复用缓存；
  不需要 x86 的话删掉 `linux/amd64` 只构建 `linux/arm64`。
