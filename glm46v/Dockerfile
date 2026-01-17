# ---- stage 1: 只用来提供完整 CUDA 12.9 的 dev headers ----
FROM nvidia/cuda:12.9.0-devel-ubuntu22.04 AS cuda_devel

# ---- stage 2: 你的 vLLM 基础镜像 ----
FROM vllm/vllm-openai:nightly-9d7ae3fcdbdecf828c5189f0152808fcbe6dbc86

# 1) 把缺失的 cuBLAS headers 拷进来（关键：cublasLt.h）
#   - 有些发行版头文件在 include/
#   - 有些在 targets/x86_64-linux/include/
COPY --from=cuda_devel /usr/local/cuda/include/cublas* /usr/local/cuda/include/
COPY --from=cuda_devel /usr/local/cuda/targets/x86_64-linux/include/cublas* /usr/local/cuda/targets/x86_64-linux/include/

# 2) （可选但推荐）确保编译时一定能搜到这两个 include 路径
ENV CUDA_HOME=/usr/local/cuda \
    CPATH=/usr/local/cuda/include:/usr/local/cuda/targets/x86_64-linux/include \
    CPLUS_INCLUDE_PATH=/usr/local/cuda/include:/usr/local/cuda/targets/x86_64-linux/include

# 3) 你原本的 transformers 安装
RUN pip install -U --pre "transformers==5.0.0rc0" tokenizers accelerate \
    && python3 -c "import transformers; print('transformers:', transformers.__version__)"

# 4) 你原本的 flashinfer 重装/源码编译
RUN apt-get update && apt-get install -y --no-install-recommends git build-essential \
    && rm -rf /var/lib/apt/lists/* \
    && rm -rf /root/.cache/flashinfer /root/.cache/vllm \
    && pip uninstall -y flashinfer flashinfer-python || true \
    && rm -rf /usr/local/lib/python3.10/dist-packages/flashinfer* || true \
    && rm -rf /usr/local/lib/python3.12/dist-packages/flashinfer* || true \
    && pip install -U --no-cache-dir ninja packaging \
    && pip install -U --no-cache-dir "flashinfer-python @ git+https://github.com/flashinfer-ai/flashinfer.git"
