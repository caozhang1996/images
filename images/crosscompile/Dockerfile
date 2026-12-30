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
      org.opencontainers.image.description="Ubuntu 24.04 with aarch64 cross-compile toolchain, OpenCV 4.9.0 and Eigen 3.3.7 in /opt/3rdparty" \
      org.opencontainers.image.source="https://github.com/caozhang1996/images"

ENV DEBIAN_FRONTEND=noninteractive \
    TZ=Asia/Shanghai

# 安装两类东西：
# 1) ARM64 (aarch64) 交叉编译工具链
# 2) 从源码编译 OpenCV（含 opencv_contrib）所需的构建工具和依赖库
#
#   gcc-aarch64-linux-gnu / g++-aarch64-linux-gnu - 在 x86 上编译 ARM64 程序的编译器
#   binutils-aarch64-linux-gnu                   - 配套的 ld / objcopy / strip 等
#   build-essential / cmake / ninja-build / pkg-config / git - 编译 OpenCV 用
#   libgtk-3-dev          - highgui 模块（窗口显示）需要
#   libavcodec-dev / libavformat-dev / libswscale-dev / libavutil-dev - videoio(FFmpeg)
#   libjpeg-dev / libpng-dev / libtiff-dev / libwebp-dev / libopenexr-dev - imgcodecs
#   libfreetype-dev       - freetype 模块（文字渲染）
#   libv4l-dev            - 摄像头视频采集（V4L2）
#   libvtk9-dev / libgl1-mesa-dev / libglu1-mesa-dev - viz 模块（3D 可视化）需要 VTK + OpenGL
#   file                  - 查看生成文件的架构（file a.out 看是不是 ARM aarch64）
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
        libgtk-3-dev \
        libavcodec-dev \
        libavformat-dev \
        libswscale-dev \
        libavutil-dev \
        libjpeg-dev \
        libpng-dev \
        libtiff-dev \
        libwebp-dev \
        libopenexr-dev \
        libfreetype-dev \
        libv4l-dev \
        libvtk9-dev \
        libgl1-mesa-dev \
        libglu1-mesa-dev \
        file \
    && rm -rf /var/lib/apt/lists/*

# 第三方库版本号，与 /opt/ubt_3rdparty 里的版本保持一致：
#   /opt/ubt_3rdparty/OpenCV 是 4.9.0，/opt/ubt_3rdparty/Eigen3 是 3.3.7
ARG EIGEN_VERSION=3.3.7
ARG OPENCV_VERSION=4.9.0

# 目录布局按照 /opt/ubt_3rdparty 的结构来，只是根目录换成 /opt/3rdparty：
#   /opt/3rdparty/OpenCV/   -> include/opencv4, lib, bin, share
#   /opt/3rdparty/Eigen3/   -> include/eigen3, share/eigen3/cmake, share/pkgconfig

# 安装 Eigen 到 /opt/3rdparty/Eigen3。
# Eigen 是纯头文件库（没有 .so），cmake --install 会装出
# /opt/3rdparty/Eigen3/include/eigen3 和 share/eigen3/cmake/Eigen3Config.cmake。
RUN git clone --depth 1 --branch ${EIGEN_VERSION} https://gitlab.com/libeigen/eigen.git /tmp/eigen && \
    cmake -S /tmp/eigen -B /tmp/eigen/build -G Ninja \
        -DCMAKE_INSTALL_PREFIX=/opt/3rdparty/Eigen3 \
        -DCMAKE_BUILD_TYPE=Release \
        -DBUILD_TESTING=OFF && \
    cmake --build /tmp/eigen/build && \
    cmake --install /tmp/eigen/build && \
    rm -rf /tmp/eigen

# 从源码编译 OpenCV 4.9.0 + opencv_contrib，安装到 /opt/3rdparty/OpenCV。
#
# 关键参数：
#   -DCMAKE_INSTALL_PREFIX=/opt/3rdparty/OpenCV  -> 安装到 /opt/3rdparty/OpenCV
#   -DOPENCV_EXTRA_MODULES_PATH=.../opencv_contrib/modules -> 引入 contrib 扩展模块
#   -DBUILD_LIST=...  -> 只编译下面列出的模块（对照 /opt/ubt_3rdparty/OpenCV/lib
#                         里已有的 .so 列表，补齐之前缺的：
#                         主模块 dnn / videoio / highgui / ml / objdetect / photo /
#                         stitching / video / videostab，以及全部非 CUDA 的 contrib
#                         模块 aruco / face / xfeatures2d / ximgproc / viz 等）。
#                         注意：参考环境里的 libopencv_cuda*（cudaarithm/cudabgsegm/
#                         cudacodec/cudafeatures2d/cudafilters/cudaimgproc/cudalegacy/
#                         cudaobjdetect/cudaoptflow/cudastereo/cudawarping/cudev）
#                         需要 CUDA Toolkit 和 NVIDIA GPU，这里 -DWITH_CUDA=OFF 不编译；
#                         若以后在带 CUDA 的 Jetson 上构建可改回 ON 并把它们加进列表。
#   -DBUILD_SHARED_LIBS=ON -> 生成 .so 动态库
#   -DWITH_EIGEN=ON -DEIGEN_INCLUDE_DIR=... -> 让 OpenCV 使用刚装好的 Eigen3
#   -DWITH_GTK=ON / WITH_FFMPEG=ON / WITH_FREETYPE=ON / WITH_VTK=ON -> 打开对应模块依赖
#   -DWITH_QT=OFF -DWITH_GSTREAMER=OFF -DWITH_OPENCL=OFF -DWITH_IPP=OFF -> 关掉不需要的后端
#
# 注意：在 GitHub Actions 的 arm64 平台上是用 QEMU 模拟编译的，全部模块编译量很大，
#       首次构建会非常慢（几十分钟到数小时），之后有 GHA 缓存会快很多。
RUN git clone --depth 1 --branch ${OPENCV_VERSION} https://github.com/opencv/opencv.git /tmp/opencv && \
    git clone --depth 1 --branch ${OPENCV_VERSION} https://github.com/opencv/opencv_contrib.git /tmp/opencv_contrib && \
    cmake -S /tmp/opencv -B /tmp/opencv/build -G Ninja \
        -DCMAKE_INSTALL_PREFIX=/opt/3rdparty/OpenCV \
        -DCMAKE_BUILD_TYPE=Release \
        -DOPENCV_EXTRA_MODULES_PATH=/tmp/opencv_contrib/modules \
        -DBUILD_LIST=core,calib3d,features2d,flann,imgproc,imgcodecs,videoio,highgui,objdetect,photo,stitching,video,dnn,ml,aruco,bgsegm,bioinspired,ccalib,datasets,dnn_objdetect,dnn_superres,dpm,face,freetype,fuzzy,hfs,img_hash,intensity_transform,line_descriptor,mcc,optflow,phase_unwrapping,plot,quality,rapid,reg,rgbd,saliency,shape,stereo,structured_light,superres,surface_matching,text,tracking,videostab,viz,wechat_qrcode,xfeatures2d,ximgproc,xobjdetect,xphoto \
        -DBUILD_SHARED_LIBS=ON \
        -DBUILD_TESTS=OFF \
        -DBUILD_PERF_TESTS=OFF \
        -DBUILD_EXAMPLES=OFF \
        -DBUILD_DOCS=OFF \
        -DBUILD_opencv_python2=OFF \
        -DBUILD_opencv_python3=OFF \
        -DBUILD_opencv_java=OFF \
        -DWITH_CUDA=OFF \
        -DWITH_EIGEN=ON \
        -DEIGEN_INCLUDE_DIR=/opt/3rdparty/Eigen3/include/eigen3 \
        -DWITH_GTK=ON \
        -DWITH_QT=OFF \
        -DWITH_FFMPEG=ON \
        -DWITH_GSTREAMER=OFF \
        -DWITH_FREETYPE=ON \
        -DWITH_VTK=ON \
        -DWITH_OPENCL=OFF \
        -DWITH_IPP=OFF \
        -DWITH_V4L=ON && \
    cmake --build /tmp/opencv/build --parallel && \
    cmake --install /tmp/opencv/build && \
    rm -rf /tmp/opencv /tmp/opencv_contrib

# 把 /opt/3rdparty/OpenCV/lib 加入动态库搜索路径并刷新缓存，
# 这样运行时程序不需要手动设置 LD_LIBRARY_PATH 也能找到 libopencv_*.so
RUN echo "/opt/3rdparty/OpenCV/lib" > /etc/ld.so.conf.d/3rdparty.conf && ldconfig

# 设置环境变量，让 cmake / pkg-config 编译时默认去 /opt/3rdparty 下对应目录找库：
#   CMAKE_PREFIX_PATH -> cmake find_package(OpenCV) / find_package(Eigen3) 会找到这里
#   PKG_CONFIG_PATH   -> pkg-config --cflags --libs opencv4 能找到 .pc 文件
#   LD_LIBRARY_PATH   -> 运行时加载 .so（和上面的 ldconfig 双保险）
#   CROSS_COMPILE     -> 交叉编译工具链前缀，方便脚本里写 ${CROSS_COMPILE}gcc
ENV CMAKE_PREFIX_PATH=/opt/3rdparty/OpenCV:/opt/3rdparty/Eigen3 \
    PKG_CONFIG_PATH=/opt/3rdparty/OpenCV/lib/pkgconfig:/opt/3rdparty/Eigen3/share/pkgconfig \
    LD_LIBRARY_PATH=/opt/3rdparty/OpenCV/lib \
    CROSS_COMPILE=aarch64-linux-gnu-

# 构建时自检：确认 OpenCV 和 Eigen 真的装进了各自的目录；
# 如果哪一条检查失败，docker build 会直接报错停下，方便及早发现问题。
RUN set -eux; \
    test -f /opt/3rdparty/OpenCV/include/opencv4/opencv2/core.hpp; \
    test -f /opt/3rdparty/OpenCV/lib/libopencv_core.so; \
    test -f /opt/3rdparty/OpenCV/lib/libopencv_dnn.so; \
    test -f /opt/3rdparty/OpenCV/lib/libopencv_videoio.so; \
    test -f /opt/3rdparty/OpenCV/lib/libopencv_highgui.so; \
    test -f /opt/3rdparty/OpenCV/lib/libopencv_xfeatures2d.so; \
    test -f /opt/3rdparty/OpenCV/lib/cmake/opencv4/OpenCVConfig.cmake; \
    test -d /opt/3rdparty/Eigen3/include/eigen3/Eigen; \
    test -f /opt/3rdparty/Eigen3/share/eigen3/cmake/Eigen3Config.cmake; \
    ls -la /opt/3rdparty /opt/3rdparty/OpenCV /opt/3rdparty/OpenCV/lib /opt/3rdparty/Eigen3; \
    echo "OpenCV + Eigen installed to /opt/3rdparty OK"

WORKDIR /workspace

CMD ["bash"]
