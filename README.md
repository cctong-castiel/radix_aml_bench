# Radix AML Bench

Benchmark client that compares **SGLang** and **vLLM** on structured AML (anti-money laundering) wire-transfer audits. It sends concurrent OpenAI-compatible chat requests with a shared system prompt and JSON-schema constrained output, then reports throughput, TTFT, end-to-end latency, and schema validity. Inference servers are packaged as Docker images and can be deployed on EKS.

| Component | Role |
| --- | --- |
| `radix_aml_bench` | Python benchmark runner (`openai`, `pydantic`, `python-dotenv`) |
| `docker/` | CUDA images for SGLang (`0.5.23`) and vLLM (`0.32.0`) serving `Qwen/Qwen2.5-7B-Instruct` |
| `k8s/` | `eksctl` cluster config plus SGLang (workers + router) and vLLM stacks |
| `docs/` | Notes comparing vLLM and SGLang |

## Folder structure

```text
.
├── README.md
├── pyproject.toml
├── uv.lock
├── .env.template
├── .python-version
├── docker/
│   ├── Dockerfile.sglang
│   ├── Dockerfile.vllm
│   └── README.md
├── docs/
│   ├── vllm_sglang_explained.md
│   └── assets/
├── k8s/
│   ├── README.md
│   ├── cluster.yaml
│   ├── sglang-stack.yaml
│   └── vllm-stack.yaml
├── policies/
│   └── eksctl-policy.json
└── src/
    └── radix_aml_bench/
        ├── __init__.py
        ├── __main__.py
        ├── main.py
        ├── settings.py
        ├── core/
        │   ├── engine.py
        │   └── llm_worker.py
        ├── domains/
        │   └── aml_domain.py
        └── prompts/
            └── aml_templates.py
```

## Architecture diagram of the repository

```mermaid
flowchart LR
    main["main.py"] --> Engine["core.Engine"]
    Engine --> Worker["core.run_llm_request"]
    Worker --> Prompts["prompts registries"]
    Worker --> Domains["domains registries"]
    Worker --> SGLang["SGLang OpenAI API"]
    Worker --> vLLM["vLLM OpenAI API"]
    DockerS["Dockerfile.sglang"] --> SGLang
    DockerV["Dockerfile.vllm"] --> vLLM
    K8sS["k8s/sglang-stack.yaml"] --> SGLang
    K8sV["k8s/vllm-stack.yaml"] --> vLLM
    Cluster["k8s/cluster.yaml"] --> K8sS
    Cluster --> K8sV
```

## Benchmark
SGLang inference is stronger than vLLM inference on frequently reusable prompts calling tasks.
![benchmark result](./docs/assets/sglang_vllm_results.png)

## Setup GPU instances with vast.ai
Setup SGLang and vLLM GPU servers with similar infrastructure specification for closer comparision.
![instances specification](./docs/assets/infrastructure_sglang_vllm.png)

## Commands

### Install dependencies and create the environment

Requires Python `>=3.12` (see `.python-version` / `pyproject.toml`). This project is managed with `uv` (`uv.lock`, `uv_build`).

```bash
uv sync
```

### Configure environment variables

Copy `.env.template` to `.env` and fill in values. `settings.py` loads `.env` via `python-dotenv` and reads:

| Variable | Purpose |
| --- | --- |
| `VLLM_API_KEY` | API key for the vLLM client |
| `SGLANG_API_KEY` | API key for the SGLang client |
| `MODEL_NAME` | Model id sent in chat completions (default `Qwen/Qwen2.5-7B-Instruct`) |
| `SGLANG_BASE_URL` | SGLang OpenAI base URL (default `http://localhost:30000/v1`) |
| `VLLM_BASE_URL` | vLLM OpenAI base URL (default `http://localhost:8000/v1`) |
| `CONCURRENCY` | Max concurrent requests (default `64`) |
| `TOTAL_REQUESTS` | Benchmark request count (default `528`) |
| `WARMUP_REQUESTS` | Warmup requests before timing (default `4`) |
| `MAX_TOKENS` | `max_tokens` per completion (default `128`) |

`.env.template` also lists `AWS_REGION`, `AWS_ACCESS_KEY`, and `AWS_SeCRET_KEY` for AWS tooling used with Docker/EKS docs; the Python package does not read them.

```bash
cp .env.template .env
```

### Start the application

Run the console script defined in `pyproject.toml` (benchmarks both engines and logs a comparison table):

```bash
uv run radix-aml-bench
```

Equivalent entrypoints:

```bash
uv run python -m radix_aml_bench
```

### Run inference servers locally (Docker)

From `docker/README.md` (replace `<YOUR_REGISTRY>`):

```bash
# Create a multi-arch builder once on macOS
docker buildx create --use --name amd64-builder

# Build and push SGLang image
docker buildx build --platform linux/amd64 \
  -f docker/Dockerfile.sglang \
  -t <YOUR_REGISTRY>/radix-aml-sglang:v1 \
  --push .

# Build and push vLLM image
docker buildx build --platform linux/amd64 \
  -f docker/Dockerfile.vllm \
  -t <YOUR_REGISTRY>/radix-aml-vllm:v1 \
  --push .
```

```bash
# Run SGLang container on GPU 0
docker run --gpus all --rm -p 30000:30000 \
  --shm-size=16g \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  <YOUR_REGISTRY>/radix-aml-sglang:v1

# Or run vLLM container on GPU 0 (or simultaneously on GPU 1 via --gpus '"device=1"')
docker run --gpus all --rm -p 8000:8000 \
  --shm-size=16g \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  <YOUR_REGISTRY>/radix-aml-vllm:v1
```

### Build and push images to AWS ECR

From `docker/README.md`:

```bash
export AWS_REGION="ap-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export ECR_URI="${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"

aws ecr get-login-password --region $AWS_REGION | \
  docker login --username AWS --password-stdin $ECR_URI

aws ecr create-repository --repository-name radix-aml-sglang --region $AWS_REGION
aws ecr create-repository --repository-name radix-aml-vllm --region $AWS_REGION

docker buildx build --platform linux/amd64 -f docker/Dockerfile.sglang \
  -t ${ECR_URI}/radix-aml-sglang:v1 --push .

docker buildx build --platform linux/amd64 -f docker/Dockerfile.vllm \
  -t ${ECR_URI}/radix-aml-vllm:v1 --push .
```

### Create the EKS cluster

From `k8s/README.md` (cluster name/region in that doc; `k8s/cluster.yaml` sets `metadata.region` to `ap-south-1`):

```bash
eksctl create cluster -f k8s/cluster.yaml
aws eks update-kubeconfig --name radix-aml-eks --region ap-east-1
```

### etc.

No test, lint, or format scripts are defined in this repository. Background on engine differences is in `docs/vllm_sglang_explained.md`. Stack manifests live at `k8s/sglang-stack.yaml` and `k8s/vllm-stack.yaml`.
