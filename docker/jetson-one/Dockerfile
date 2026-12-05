# ROS One (ROS 1 of ros.packages.techfak.net) with OpenCV and opencv_contrib built with CUDA and cuDNN, and opencv_apps
# built with it (catkin), for NVIDIA Jetson (arm64): the dnn nodes of ROS One run on the GPU of the Jetson, e.g. by
# use_cuda:=true of the ROS 1 launch files (scripts/run_in_docker), and the container does not use the OpenCV of
# JetPack of the host (4.8, without opencv_contrib and CUDA). From the top of opencv_apps, on the Jetson (or an arm64
# machine), about an hour or more:
#   JetPack 6.2 (Orin, CUDA 12.6, Ubuntu 22.04), the default:
#     docker build -f docker/jetson-one/Dockerfile -t opencv_apps:jetson-one-jammy .
#   JetPack 7.2 (Orin and Thor, CUDA 13.2, Ubuntu 24.04):
#     docker build -f docker/jetson-one/Dockerfile --build-arg BASE_IMAGE=nvcr.io/nvidia/cuda:13.2.1-cudnn-devel-ubuntu24.04 \
#       --build-arg CUDA_ARCH_BIN="8.7;11.0" -t opencv_apps:jetson-one-noble .
#   x86_64 with the GPUs of the desktops (CUDA 12.6, the NVIDIA driver of CUDA 12.6 or later, e.g. 7.5 of RTX 20 series):
#     docker build -f docker/jetson-one/Dockerfile --build-arg BASE_IMAGE=nvidia/cuda:12.6.3-cudnn-devel-ubuntu22.04 \
#       --build-arg CUDA_ARCH_BIN="7.5;8.6;8.9;9.0" -t opencv_apps:one-cuda .
# (JetPack on the same base images as jetson-humble and jetson-jazzy of docker/jetson/Dockerfile of ROS 2),
# and run a launch file of opencv_apps of ROS One on the host with the node in the container, e.g.
#   roslaunch opencv_apps dnn_object_detection.launch image:=/camera/color/image_raw use_cuda:=true \
#     cuda_image:=opencv_apps:jetson-one-jammy
# or the node by itself, with the GPU (--runtime nvidia), and the network of the host for the ROS master of the host
#   docker run --rm -it --runtime nvidia --net=host -e ROS_MASTER_URI opencv_apps:jetson-one-jammy \
#     roslaunch opencv_apps dnn_object_detection.launch image:=/camera/color/image_raw
ARG BASE_IMAGE=nvcr.io/nvidia/l4t-jetpack:r36.4.0
FROM ${BASE_IMAGE}

ENV DEBIAN_FRONTEND=noninteractive TZ=Etc/UTC LANG=C.UTF-8

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential cmake ninja-build git curl ca-certificates gnupg lsb-release \
      libcurl4-openssl-dev libjpeg-dev libpng-dev libtiff-dev libavcodec-dev libavformat-dev libswscale-dev \
      libgtk-3-dev python3-numpy python3-dev libboost-python-dev \
    && rm -rf /var/lib/apt/lists/*

# OpenCV and opencv_contrib with CUDA and cuDNN for cv::dnn, for the GPU of Orin (8.7; "8.7;11.0" for Thor of CUDA 13),
# as docker/jetson/Dockerfile; the CUDA image processing modules of opencv_contrib are not used by opencv_apps and
# skipped
ARG OPENCV_VERSION=4.14.0
ARG CUDA_ARCH_BIN=8.7
RUN git clone --depth 1 -b ${OPENCV_VERSION} https://github.com/opencv/opencv.git /src/opencv \
    && git clone --depth 1 -b ${OPENCV_VERSION} https://github.com/opencv/opencv_contrib.git /src/opencv_contrib \
    && cmake -S /src/opencv -B /src/opencv/build -G Ninja \
      -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/opencv \
      -DOPENCV_EXTRA_MODULES_PATH=/src/opencv_contrib/modules \
      -DWITH_CUDA=ON -DWITH_CUDNN=ON -DOPENCV_DNN_CUDA=ON -DCUDA_ARCH_BIN=${CUDA_ARCH_BIN} -DCUDA_ARCH_PTX= \
      -DBUILD_opencv_cudaarithm=OFF -DBUILD_opencv_cudabgsegm=OFF -DBUILD_opencv_cudacodec=OFF \
      -DBUILD_opencv_cudafeatures2d=OFF -DBUILD_opencv_cudafilters=OFF -DBUILD_opencv_cudaimgproc=OFF \
      -DBUILD_opencv_cudalegacy=OFF -DBUILD_opencv_cudaobjdetect=OFF -DBUILD_opencv_cudaoptflow=OFF \
      -DBUILD_opencv_cudastereo=OFF -DBUILD_opencv_cudawarping=OFF \
      -DBUILD_TESTS=OFF -DBUILD_PERF_TESTS=OFF -DBUILD_EXAMPLES=OFF -DBUILD_opencv_python3=OFF -DBUILD_JAVA=OFF \
    && cmake --build /src/opencv/build \
    && cmake --install /src/opencv/build \
    && rm -rf /src/opencv /src/opencv_contrib
ENV LD_LIBRARY_PATH=/opt/opencv/lib:${LD_LIBRARY_PATH}

# ROS One of ros.packages.techfak.net (ROS_ONE_SUITE: <codename> for the stable packages, <codename>-testing for the
# newest), catkin_tools, and the dependencies of opencv_apps but cv_bridge and image_view, which pull the cv_bridge of
# apt linked with the OpenCV of Ubuntu
ARG ROS_ONE_SUITE=""
RUN mkdir -p /etc/apt/keyrings \
    && curl -sSL https://ros.packages.techfak.net/gpg.key -o /etc/apt/keyrings/ros-one-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/ros-one-keyring.gpg] https://ros.packages.techfak.net ${ROS_ONE_SUITE:-$(lsb_release -cs)} main" > /etc/apt/sources.list.d/ros1.list \
    && apt-get update && apt-get install -y --no-install-recommends \
      ros-one-ros-base ros-one-catkin python3-catkin-tools \
      ros-one-dynamic-reconfigure ros-one-image-transport ros-one-message-generation ros-one-message-runtime \
      ros-one-nodelet ros-one-roscpp ros-one-class-loader ros-one-geometry-msgs ros-one-nav-msgs \
      ros-one-sensor-msgs ros-one-std-msgs ros-one-std-srvs ros-one-tf2-ros ros-one-vision-msgs \
      ros-one-visualization-msgs \
    && rm -rf /var/lib/apt/lists/*
ENV ROS_DISTRO=one

# cv_bridge (the noetic branch, which ROS One builds) built with the OpenCV above, and opencv_apps, by catkin_tools into
# /ws/install (the executables in /ws/install/lib/opencv_apps)
ARG VISION_OPENCV_VERSION=noetic
RUN mkdir -p /ws/src && git clone --depth 1 -b ${VISION_OPENCV_VERSION} https://github.com/ros-perception/vision_opencv.git /ws/src/vision_opencv \
    && touch /ws/src/vision_opencv/image_geometry/CATKIN_IGNORE /ws/src/vision_opencv/vision_opencv/CATKIN_IGNORE \
    && . /opt/ros/one/setup.sh && cd /ws \
    && catkin config --extend /opt/ros/one --install --install-space /ws/install \
      --cmake-args -DCMAKE_BUILD_TYPE=Release -DCATKIN_ENABLE_TESTING=OFF -DOpenCV_DIR=/opt/opencv/lib/cmake/opencv4 \
    && catkin build --no-status --summarize cv_bridge
COPY . /ws/src/opencv_apps
RUN . /opt/ros/one/setup.sh && cd /ws && catkin build --no-status --summarize opencv_apps

# the commands of docker run (e.g. roslaunch, rosrun) with ROS One and opencv_apps; ROS_HOME (the logs and the
# downloaded models) in /tmp when the home of the user (e.g. --user of the host) is not writable
RUN printf '#!/bin/bash\nset -e\nsource /ws/install/setup.bash --\nif [ -z "$ROS_HOME" ] && ! [ -w "${HOME:-/}" ]; then export ROS_HOME=/tmp/.ros; mkdir -p "$ROS_HOME"; fi\nexec "$@"\n' \
      > /ros_entrypoint.sh && chmod +x /ros_entrypoint.sh
ENTRYPOINT ["/ros_entrypoint.sh"]
CMD ["bash"]
WORKDIR /ws
