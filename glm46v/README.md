# GLM-4.6V-NVFP4 Docker Deployment

Deploy GLM-4.6V-NVFP4 model using vLLM in Docker with full GPU utilization.

## Requirements

- NVIDIA GPU with 64GB+ VRAM (tested on RTX PRO 6000 96GB)
- Docker + NVIDIA runtime
- WSL2 (Windows) or native Linux

## Quick Start

### 1. Download Model Weights

```bash
# Using huggingface-cli
pip install huggingface_hub
huggingface-cli download GadflyII/GLM-4.6V-NVFP4 --local-dir ~/.cache/huggingface/hub/models--GadflyII--GLM-4.6V-NVFP4
```

### 2. Fix Missing Processor Config

> **NVFP4 version does not require this step.** The model repository already includes the complete `preprocessor_config.json`.

```bash
# This step only applies to AWQ quantized version (deprecated)
MODEL_DIR=$(find ~/.cache/huggingface/hub/models--cyankiwi--GLM-4.6V-AWQ-4bit/snapshots -maxdepth 1 -type d | tail -1)
cp preprocessor_config.json "$MODEL_DIR/"
```

### 3. Build and Run

**Option A: Local Deployment (Default)**

For local development, exposing LiteLLM port (4000), vLLM runs in container network only.

```bash
docker compose build
docker compose up -d
docker logs -f glm-4.6v-nvfp4
```

**Option B: Tailscale Remote Access**

For remote servers, access via Tailscale internal network, no public ports exposed.

```bash
# Ensure TS_AUTHKEY is configured in .env
docker compose -f docker-compose-tailscale.yml build
docker compose -f docker-compose-tailscale.yml up -d
docker logs -f glm-4.6v-nvfp4
```

Wait for `Application startup complete` in logs.

## API Usage

### Health Check
```bash
curl http://localhost:8000/health
```

### Text Chat
```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "GadflyII/GLM-4.6V-NVFP4",
    "messages": [{"role": "user", "content": "Hello, please introduce yourself"}],
    "max_tokens": 512
  }'
```

### Image Understanding
```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "GadflyII/GLM-4.6V-NVFP4",
    "messages": [{
      "role": "user",
      "content": [
        {"type": "image_url", "image_url": {"url": "https://example.com/image.png"}},
        {"type": "text", "text": "Describe this image"}
      ]
    }],
    "max_tokens": 1024
  }'
```

## Configuration

| Parameter | Value | Description |
|-----------|-------|-------------|
| `--max-model-len` | 131072 | 128K context length |
| `--gpu-memory-utilization` | 0.95 | GPU memory utilization |
| `--tensor-parallel-size` | 1 | Single GPU |

## Troubleshooting

### 1. `Expected ProcessorMixin but found PreTrainedTokenizerFast`

**Cause:** vLLM image has outdated transformers version that doesn't support GLM-4.6V.

**Solution:** Dockerfile has been updated to transformers 5.0.0rc0.

### 2. Missing `preprocessor_config.json`

**Cause:** Old AWQ quantized model repository didn't include this file (NVFP4 version includes it).

**Solution:** Copy `preprocessor_config.json` from this repository to your model directory.

### 3. Slow Inference with `--enforce-eager`

**Cause:** Eager mode disables CUDA Graph.

**Solution:** docker-compose.yml has removed `--enforce-eager`. First startup requires graph compilation (~2-3 min), then inference is faster.

## Stop Services

```bash
# Local mode
docker compose down

# Tailscale mode
docker compose -f docker-compose-tailscale.yml down
```

## License

This deployment configuration is provided as-is. GLM-4.6V model is subject to its own license terms.
