# 基础镜像为 universe-devel-cuda-jazzy，固定版本并按需更新
ARG BASE_IMAGE=ghcr.io/autowarefoundation/autoware:universe-devel-cuda-jazzy-20261223
FROM ${BASE_IMAGE}

# 将后续 Dockerfile 指令的执行用户切换为 root
USER root
# 更改环境变量，USER 为当前用户名称，LOGNAME 为登录用户名称，USERNAME 为用户名变量
ENV USER=root LOGNAME=root USERNAME=root
# 设置默认工作目录
WORKDIR /root

# apt 安装软件示例
# RUN apt-get update && apt-get install -y --no-install-recommends \
#     package1 \
#     package2 \
#     && apt-get clean \
#     && rm -rf /var/lib/apt/lists/*

# pip 安装 python 软件包示例，默认安装到 autoware 的 python 虚拟环境 /opt/autoware-venv
# RUN python3 -m pip install --no-cache-dir \
#     package1 \
#     package2

# 安装基础软件
RUN apt-get update && apt-get install -y --no-install-recommends \
    vim \
    usbutils \
    pciutils \
    iputils-ping \
    tree \
    unzip \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# 安装 XXX


# 配置 root 的 .bashrc
# 1.打开彩色提示符，将 #force_color_prompt=yes 的 # 去掉
# 2.启用 bash tab 补全，将以 #if [ -f /etc/bash_completion ] 开头到以 #fi 开头的3行的 # 去掉
# 3.交互式 bash 自动加载 ros2 和 autoware 环境
RUN sed -i \
      -e 's/^#force_color_prompt=yes/force_color_prompt=yes/' \
      -e '/^#if \[ -f \/etc\/bash_completion \]/,/^#fi/ s/^#//' \
      /root/.bashrc && \
    echo "source /opt/ros/jazzy/setup.bash" >> /root/.bashrc && \
    echo "source /opt/autoware/setup.bash" >> /root/.bashrc

