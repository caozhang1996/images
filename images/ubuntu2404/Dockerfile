# 这是第 1 个镜像：ubuntu2404
# ------------------------------------------------------------
# 目录规则（小白必读）：
#   images/<镜像名>/Dockerfile
#   - 一个镜像 = 一个目录 = 一个名字叫 "Dockerfile" 的文件（不要叫 Dockerfile1）
#   - 本目录下所有文件都会被一起发送给 docker 构建，所以辅助脚本也可以放这里
#   - 镜像名建议只用小写字母、数字、连字符（GHCR 要求镜像名全小写）
# ------------------------------------------------------------

# FROM：指定基础镜像，也就是"从哪个现成系统开始装东西"。
# 这里用 Docker Hub 官方提供的 ubuntu:24.04（任何人都能拉）。
# 如果是给 ARM64 机器（如 Jetson / Thor）用，官方镜像自带多架构支持，
# 构建时用 --platform 或在 workflow 的 platforms 里指定即可，不需要写死 arm64v8/ubuntu。
FROM ubuntu:24.04

# LABEL：给镜像加说明信息，在 GHCR 网页上能看到，纯给人和工具看的，不影响功能。
LABEL org.opencontainers.image.title="ubuntu2404" \
      org.opencontainers.image.description="Ubuntu 24.04 base image with common dev tools" \
      org.opencontainers.image.source="https://github.com/caozhang1996/images"

# 设置时区和避免 apt 安装过程中弹交互式提问卡住构建
ENV DEBIAN_FRONTEND=noninteractive \
    TZ=Asia/Shanghai

# RUN：在构建镜像时执行命令。
# 这一条把常用工具装进镜像：
#   bash   - 交互 shell（容器启动命令是 bash）
#   git    - 版本管理
#   vim    - 编辑器
#   curl   - 下载工具
#   ca-certificates - HTTPS 证书，curl 和 apt 访问 https 需要
# 注意：
#   1) apt-get update 和 install 写在同一条 RUN 里（用 && 连接）
#   2) 装完 rm -rf /var/lib/apt/lists/* 清掉缓存，否则镜像会白白变大几十 MB
#   3) --no-install-recommends 只装需要的包，减少体积
RUN apt-get update && apt-get install -y --no-install-recommends \
        bash \
        ca-certificates \
        curl \
        git \
        vim \
    && rm -rf /var/lib/apt/lists/*

# WORKDIR：设置后续命令（以及进入容器时）所在的目录，相当于 cd。
# 目录不存在会自动创建。
WORKDIR /workspace

# CMD：容器启动且没有指定命令时默认执行的命令。
# 这里开一个 bash；你 metafile 里的 command: bash 也是同样的效果。
CMD ["bash"]
