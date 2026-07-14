# Self-Hosted LLM Server

Local LLM inference server using [llama.cpp](https://github.com/ggml-org/llama.cpp) behind an nginx reverse proxy with HTTPS.

## Architecture

```
Client (HTTPS) → nginx (proxy) → llama.cpp server (CUDA)
```

## Prerequisites

- Docker & Docker Compose
- NVIDIA GPU with drivers
- NVIDIA Container Toolkit (`nvidia-docker`)

## Setup

### 1. Download Models

Place your `.gguf` model files in the `models/` directory. Models are **not** tracked in git due to their size.

### 2. Generate SSL Certificates

Create self-signed certificates (update the IP/DNS in `openssl.cnf` first):

```bash
# Edit openssl.cnf and set your server's IP or hostname in [dn] and [alt_names]

mkdir -p certs
openssl req \
-x509 \
-nodes \
-days 365 \
-newkey rsa:2048 \
-keyout llama.key \
-out llama.crt \
-config openssl.cnf
```

### 3. Configure the Model

Edit `docker-compose.yml` and set `LLAMA_ARG_MODEL` to point to your desired model. Tune other parameters as needed:

- `LLAMA_ARG_CTX_SIZE` — context window size
- `LLAMA_ARG_N_GPU_LAYERS` — GPU offload layers (use `0` for full GPU, `999` is also common)
- `LLAMA_ARG_THREADS` — CPU thread count
- `LLAMA_ARG_CACHE_TYPE_K/V` — KV cache quantization

### 4. Start

```bash
docker compose up -d
```

The server will be available at `https://<your-server-ip>`.

## API

The llama.cpp server exposes the OpenAI-compatible API at `https://<your-server-ip>/`. Example:

```bash
curl https://localhost/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "local-model",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": true
  }'
```

## Notes

- The llama.cpp container runs with `read_only: true` filesystem for security
- nginx handles HTTP→HTTPS redirect and large request body buffering for streaming
