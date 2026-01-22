# ---- stage 1: 提供 CUDA 12.9 Dev Headers ----
FROM nvidia/cuda:12.9.0-devel-ubuntu22.04 AS cuda_devel

# ---- stage 2: 基于官方 vllm 构建 ----
FROM vllm/vllm-openai:nightly-b4f64e5b02a949c8856c9f81990b77ca56296cdc

# 1) 拷贝缺失的头文件和库文件
# 复制所有 CUDA 开发头文件（编译需要完整的头文件）
COPY --from=cuda_devel /usr/local/cuda/include/ /usr/local/cuda/include/
COPY --from=cuda_devel /usr/local/cuda/targets/x86_64-linux/include/ /usr/local/cuda/targets/x86_64-linux/include/
# 复制编译所需的库文件
COPY --from=cuda_devel /usr/local/cuda/lib64/libnvrtc* /usr/local/cuda/lib64/
COPY --from=cuda_devel /usr/local/cuda/lib64/libcudart* /usr/local/cuda/lib64/
COPY --from=cuda_devel /usr/local/cuda/lib64/libcusparse* /usr/local/cuda/lib64/

# 2) 安装编译所需的系统依赖
RUN apt-get update && apt-get install -y --no-install-recommends \
    git build-essential ninja-build python3-dev \
    && rm -rf /var/lib/apt/lists/* \
    && pip install --no-cache-dir cmake>=3.26

# 3) 卸载预装的 vllm，准备从 Gadflyii 源码重新编译
RUN pip uninstall -y vllm

ENV MAX_JOBS=64
ENV TORCH_CUDA_ARCH_LIST="12.0"
ENV VLLM_INSTALL_PUNT_CUDNN=1
# 4) 关键步骤：克隆并编译 Gadflyii 的 vLLM 分支
# 注意：VLLM_TARGET_DEVICE=cuda 是必须的，同时为了 5090 建议指定 TORCH_CUDA_ARCH_LIST
RUN git clone --depth 1 -b main https://github.com/Gadflyii/vllm.git /opt/vllm-source && \
    cd /opt/vllm-source && \
    pip install -e . --no-build-isolation

RUN pip install --no-cache-dir -U git+https://github.com/huggingface/transformers.git \
    huggingface_hub tokenizers accelerate tiktoken

# 6) 设置运行时环境变量
ENV NCCL_P2P_DISABLE=0
ENV NCCL_IB_DISABLE=1
ENV FLASHINFER_DISABLE_VERSION_CHECK=1
ENV VLLM_USE_V1=1