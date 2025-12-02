Full Aware - AI Homelab

# Hardware Overview:
##  MacBook Pro M4 Pro 24GB RAM

  Model Name:	MacBook Pro
  Model Identifier:	Mac16,8
  Model Number:	G1FBDLL/A
  Chip:	Apple M4 Pro
  Total Number of Cores:	12 (8 performance and 4 efficiency)
  Total Number of GPU Cores:	16
  Unified Memory:	24 GB
  Metal Support:	Metal 3
  Capacity:	500.28 GB


# VRAM
We will need to modify the VRAM beyond the 16GB default to fit some models with max context.

```
# Modify VRAM to 17GB out of 24GB Unified Memory 
sudo sysctl iogpu.wired_limit_mb=17408
```
```
# Modify VRAM to 18GB out of 24GB Unified Memory; may not allow enough system RAM.
sudo sysctl iogpu.wired_limit_mb=18432
```

# Models to test

* qwen/qwen3-14b, Q4, 8.32 GB, max tokens 40960
* mlx-community/gpt-oss-20b, MXFP4, 12.10 GB, max tokens 131072
* mistralai/magistral-small-2509, Q4, 14.12 GB, max tokens 131072

# Testing
We will use a combination of Python and bash scripts to repeat speed tests against LM Studio API as well as llama.cpp.

Tokens per second is the primary measure but time to first response (prompt processing) is also a concern.  

We will be leveraging `llama-bench` for benchmarking LLM inference speeds.

```bash
brew install llama.cpp
```

```bash
# Provide server on http://127.0.0.1:8080 and set the maximum token size for gpt-oss-20b
llama-server -hf ggml-org/gpt-oss-20b-GGUF --n-cpu-moe 12 -c 132096 --jinja --no-mmap
```

```bash
llama-bench -m ~/Library/Caches/llama.cpp/ggml-org_gpt-oss-20b-GGUF_gpt-oss-20b-mxfp4.gguf -t 1 -fa 1 -b 2048 -ub 2048 -p 2048,8192,16384,32768
```