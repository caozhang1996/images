# 这是第 2 个镜像：crosscompile（交叉编译工具链）
# ------------------------------------------------------------
# 这个镜像演示"另一个独立的 Dockerfile"：
#   - 它有自己的目录 images/crosscompile/
#   - 它有自己的 workflow .github/workflows/build-crosscompile.yml
#   - 它推送到独立的 GHCR 包 ghcr.io/<你的用户名>/crosscompile
# 两个镜像互不干扰：改了这个目录只会重建 crosscompile，不会重建 ubuntu2404。
# ------------------------------------------------------------

# 从 Docker Hub 官方 ubuntu:24.04 开始构建。
# （如果以后想复用上一个镜像里的环境，可以改成
#   FROM ghcr.io/caozhang1996/ubuntu2404:latest
#  但那样必须先成功推送 ubuntu2404 才能构建这个，且两边产生依赖关系，
#  需要在 workflow 里追加触发条件，初学阶段先用独立基础镜像更简单。）
FROM ghcr.io/caozhang1996/ubuntu2404:latest

LABEL org.opencontainers.image.title="crosscompile" \
      org.opencontainers.image.description="Ubuntu 24.04 with aarch64 cross-compile toolchain" \
      org.opencontainers.image.source="https://github.com/caozhang1996/images"

ENV DEBIAN_FRONTEND=noninteractive \
    TZ=Asia/Shanghai

# 安装 ARM64 (aarch64) 交叉编译工具链和构建工具：
#   gcc-aarch64-linux-gnu / g++-aarch64-linux-gnu - 在 x86 上编译 ARM64 程序的编译器
#   binutils-aarch64-linux-gnu                   - 配套的 ld / objcopy / strip 等
#   cmake / make / ninja-build                   - 构建系统工具
#   pkg-config                                   - 查找依赖库
#   file                                         - 查看生成文件的架构（file a.out 看是不是 ARM aarch64）
RUN apt-get update && apt-get install -y --no-install-recommends \
        bash \
        ca-certificates \
        curl \
        git \
        vim \
        gcc-aarch64-linux-gnu \
        g++-aarch64-linux-gnu \
        binutils-aarch64-linux-gnu \
        cmake \
        make \
        ninja-build \
        pkg-config \
        file \
    && rm -rf /var/lib/apt/lists/*

# 可选：设置交叉编译工具链的默认前缀，方便脚本里写 ${CROSS_PREFIX}gcc。
# 用 ARG 传前缀编译器的名字，方便以后换工具链。
ENV CROSS_COMPILE=aarch64-linux-gnu-

WORKDIR /workspace

CMD ["bash"]
