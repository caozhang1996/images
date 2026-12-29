# 这是第 2 个镜像：crosscompile（交叉编译工具链）
# ------------------------------------------------------------
# 这个镜像演示"另一个独立的 Dockerfile"：
#   - 它有自己的目录 images/crosscompile/
#   - 它有自己的 workflow .github/workflows/build-crosscompile.yml
#   - 它推送到独立的 GHCR 包 ghcr.io/<你的用户名>/crosscompile
# 两个镜像互不干扰：改了这个目录只会重建 crosscompile，不会重建 ubuntu2404。
# ------------------------------------------------------------

# 基础镜像用我们自己推送到 GHCR 的 ubuntu2404 镜像。
# 注意：这会产生依赖 —— 必须先成功构建过 ubuntu2404，才能构建 crosscompile。
FROM ghcr.io/caozhang1996/ubuntu2404:latest

LABEL org.opencontainers.image.title="crosscompile" \
      org.opencontainers.image.description="Ubuntu 24.04 with aarch64 cross-compile toolchain, OpenCV and Eigen in /opt/3rdparty" \
      org.opencontainers.image.source="https://github.com/caozhang1996/images"

ENV DEBIAN_FRONTEND=noninteractive \
    TZ=Asia/Shanghai

# 安装两类东西：
# 1) ARM64 (aarch64) 交叉编译工具链和构建工具
# 2) 稍后从源码编译 OpenCV 所需的编译器、cmake 和图像格式依赖库
#
#   gcc-aarch64-linux-gnu / g++-aarch64-linux-gnu - 在 x86 上编译 ARM64 程序的编译器
#   binutils-aarch64-linux-gnu                   - 配套的 ld / objcopy / strip 等
#   build-essential                              - 本机 gcc/g++/make，编译 OpenCV 用
#   cmake / ninja-build / pkg-config             - 构建系统工具
#   libjpeg-dev / libpng-dev / libtiff-dev       - OpenCV 读写 jpg/png/tiff 图片的依赖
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
        build-essential \
        cmake \
        pkg-config \
        ninja-build \
        libjpeg-dev \
        libpng-dev \
        libtiff-dev \
        file \
    && rm -rf /var/lib/apt/lists/*

# 第三方库的版本号，想升级改这两个参数即可
ARG EIGEN_VERSION=3.4.0
ARG OPENCV_VERSION=4.10.0

# 安装 Eigen 到 /opt/3rdparty。
# Eigen 是纯头文件库（没有 .so），但源码里带了 CMake 配置，
# 用 cmake --install 会把头文件装到 /opt/3rdparty/include/eigen3。
RUN git clone --depth 1 --branch ${EIGEN_VERSION} https://gitlab.com/libeigen/eigen.git /tmp/eigen && \
    cmake -S /tmp/eigen -B /tmp/eigen/build -G Ninja \
        -DCMAKE_INSTALL_PREFIX=/opt/3rdparty \
        -DCMAKE_BUILD_TYPE=Release \
        -DBUILD_TESTING=OFF && \
    cmake --build /tmp/eigen/build && \
    cmake --install /tmp/eigen/build && \
    rm -rf /tmp/eigen

# 从源码编译 OpenCV 并直接安装到 /opt/3rdparty。
# 关键参数说明：
#   -DCMAKE_INSTALL_PREFIX=/opt/3rdparty  -> 安装到 /opt/3rdparty
#       （装完会得到 /opt/3rdparty/include/opencv4、/opt/3rdparty/lib/libopencv_*.so、
#         /opt/3rdparty/lib/cmake/opencv4）
#   -DBUILD_LIST=...   -> 只编译需要的模块，能大幅缩短构建时间；
#                         以后要用别的模块（如 highgui/videoio）加到列表里即可。
#   -DBUILD_SHARED_LIBS=ON -> 生成 .so 动态库
#   -DWITH_xxx=OFF     -> 关掉不需要的第三方后端（FFMPEG/GTK/Qt/OpenCL 等），
#                         避免额外依赖、进一步加快构建
# 注意：在 GitHub Actions 的 arm64 平台上是用 QEMU 模拟编译的，会比较慢，
#       首次构建可能需要较长时间，之后有缓存会快很多。
RUN git clone --depth 1 --branch ${OPENCV_VERSION} https://github.com/opencv/opencv.git /tmp/opencv && \
    cmake -S /tmp/opencv -B /tmp/opencv/build -G Ninja \
        -DCMAKE_INSTALL_PREFIX=/opt/3rdparty \
        -DCMAKE_BUILD_TYPE=Release \
        -DBUILD_LIST=core,imgproc,imgcodecs,calib3d,features2d,flann \
        -DBUILD_SHARED_LIBS=ON \
        -DBUILD_TESTS=OFF \
        -DBUILD_PERF_TESTS=OFF \
        -DBUILD_EXAMPLES=OFF \
        -DBUILD_DOCS=OFF \
        -DBUILD_opencv_python3=OFF \
        -DBUILD_opencv_java=OFF \
        -DWITH_FFMPEG=OFF \
        -DWITH_GSTREAMER=OFF \
        -DWITH_GTK=OFF \
        -DWITH_QT=OFF \
        -DWITH_OPENCL=OFF \
        -DWITH_IPP=OFF \
        -DWITH_V4L=OFF && \
    cmake --build /tmp/opencv/build --parallel && \
    cmake --install /tmp/opencv/build && \
    rm -rf /tmp/opencv

# 把 /opt/3rdparty/lib 加入动态库搜索路径并刷新缓存，
# 这样运行时程序不需要手动设置 LD_LIBRARY_PATH 也能找到 libopencv_*.so
RUN echo "/opt/3rdparty/lib" > /etc/ld.so.conf.d/3rdparty.conf && ldconfig

# 设置环境变量，让 cmake / pkg-config 编译时默认去 /opt/3rdparty 找库：
#   CMAKE_PREFIX_PATH -> cmake find_package(OpenCV) / find_package(Eigen3) 会找到这里
#   PKG_CONFIG_PATH   -> pkg-config --cflags --libs opencv4 能找到这里的 .pc 文件
#   LD_LIBRARY_PATH   -> 运行时加载 .so（和上面的 ldconfig 双保险）
#   CROSS_COMPILE     -> 交叉编译工具链前缀，方便脚本里写 ${CROSS_COMPILE}gcc
ENV CMAKE_PREFIX_PATH=/opt/3rdparty \
    PKG_CONFIG_PATH=/opt/3rdparty/lib/pkgconfig \
    LD_LIBRARY_PATH=/opt/3rdparty/lib \
    CROSS_COMPILE=aarch64-linux-gnu-

# 构建时自检：确认 OpenCV 和 Eigen 真的装进了 /opt/3rdparty；
# 如果哪一条检查失败，docker build 会直接报错停下，方便及早发现问题。
RUN set -eux; \
    test -f /opt/3rdparty/include/opencv4/opencv2/core.hpp; \
    test -d /opt/3rdparty/include/eigen3/Eigen; \
    ls -la /opt/3rdparty/include /opt/3rdparty/lib; \
    echo "OpenCV + Eigen installed to /opt/3rdparty OK"

WORKDIR /workspace

CMD ["bash"]
