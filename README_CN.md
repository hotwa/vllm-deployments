# vLLM 模型部署配置

本仓库包含使用 vLLM 和 LiteLLM API 网关部署各种大语言模型的 Docker Compose 配置。

## 模型列表

| 模型 | 目录 | 描述 |
|------|------|------|
| GLM-4.6V-NVFP4 | `glm46v/` | 智谱 AI (GLM) 的视觉语言模型 |
| IQuest-Coder 40B | `IQuest-Coder/instruct/` | Fireworks AI 的代码专用 LLM |
| GPT-OSS 120B | `gpt-oss-120b/` | 120B 参数的开源模型 |
| Qwen3-Coder | `w8a8/qwen3-coder/` | 阿里巴巴的代码模型 (W8A8 量化) |

## 架构

```
Claude Code → LiteLLM (端口 4000) → vLLM (端口 8000) → 模型
```

每个部署包含：
- **vLLM**: 推理后端，通过 OpenAI 兼容 API 提供服务
- **LiteLLM**: API 网关，提供 Anthropic 兼容端点
- **Tailscale** (可选): 分布式网络连接

## 快速开始

1. 进入模型目录：
   ```bash
   cd glm46v/  # 或其他模型目录
   ```

2. 复制 `.env.example` 到 `.env` 并配置：
   ```bash
   cp .env.example .env
   # 编辑 .env 设置 API 密钥和其他配置
   ```

3. 启动服务：
   ```bash
   docker compose up -d
   ```

4. 验证部署：
   ```bash
   curl http://localhost:4000/models
   ```

## 配置说明

### 环境变量

| 变量 | 描述 |
|------|------|
| `HF_TOKEN` | Hugging Face 访问令牌，用于下载模型 |
| `LITELLM_MASTER_KEY` | LiteLLM 网关认证 API 密钥 |
| `TS_AUTHKEY` | Tailscale 认证密钥（如果使用 tailnet） |
| `HEADSCALE_URL` | Headscale 服务器 URL（如果使用自托管） |

### 模型特定端口

| 服务 | 端口 |
|------|------|
| LiteLLM 网关 | 4000 |
| vLLM 后端 | 8000 |

## 目录结构

```
vllm-deployments/
├── glm46v/                    # GLM-4.6V 部署
│   ├── .env                   # 环境变量
│   ├── .env.litellm          # LiteLLM 特定配置
│   ├── litellm-config.yaml   # LiteLLM 模型路由
│   ├── docker-compose.yml    # 服务编排
│   └── Dockerfile            # vLLM 镜像构建
├── IQuest-Coder/
│   ├── instruct/             # IQuest-Coder 40B 部署
│   │   ├── .env
│   │   ├── litellm-config.yaml
│   │   └── docker-compose.yml
│   └── loop/                 # 附加配置
├── gpt-oss-120b/             # GPT-OSS 120B 部署
│   ├── .env
│   └── docker-compose.yml
└── w8a8/
    └── qwen3-coder/          # Qwen3-Coder 部署
```

## 环境要求

- Docker 和 Docker Compose
-  NVIDIA GPU，显存充足
- CUDA 驱动
- （可选）Tailscale/Headscale 用于网络连接

## 许可证

[在此添加许可证信息]
