# GLM-4.7-Flash 本地推理服务

本项目使用 vLLM 部署 Zhipu AI 的 GLM-4.7-Flash 模型。

## 硬件要求

**适用 NVIDIA Blackwell 架构显卡:**
- RTX 5090 / RTX 5090D
- RTX 6000 / RTX 6000 Ada
- DGX Spark
- 其他 Blackwell 架构 GPU

## 软件架构

```
Claude Code → Tailscale VPN → LiteLLM (4000) → vLLM (8000)
```

## 快速启动

```bash
cd glm47-flash
docker compose up -d
```

## 模型规格

- **模型**: zai-org/GLM-4.7-Flash
- **参数规模**: ~30B (3B 激活/token)
- **精度**: Mixed Precision NVFP4
- **专家路由**: 64 位专家，4 激活 + 1 共享

## 配置说明

- `tensor-parallel-size: 4` - 张量并行使用 4 GPU
- `max-model-len: 196608` - 最大上下文长度
- `gpu-memory-utilization: 0.85` - GPU 显存利用率

## 特性

- Speculative Decoding (MTP)
- 工具调用解析 (glm47)
- 推理解析 (glm45)
- 自动工具选择
