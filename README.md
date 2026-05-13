# ik_llama CUDA 12 sm_61 builder

GitHub Actions builder for a CUDA 12 `ik_llama.cpp` image targeting Pascal GPUs, specifically the GTX 1070 Ti / compute capability `sm_61`.

Why this exists: the upstream prebuilt `ghcr.io/ikawrakow/ik-llama-cpp:cu12-server-4480` image loads the Qwen3.6 35B A3B IQ4 model on David's Unraid box, but fails on first CUDA compute with:

```text
ggml_cuda_compute_forward: FUSED_RMS_NORM failed
CUDA error: no kernel image is available for execution on the device
```

That points to the image lacking kernels for the GTX 1070 Ti's architecture. This repo builds the upstream CUDA server image with:

```text
CUDA_VERSION=12.6.2
CUDA_DOCKER_ARCH=61-real
GGML_NATIVE=OFF
```

## Published image

After the workflow succeeds, use:

```text
ghcr.io/team-volt/ik-llama-cpp:cu12-sm61-server
```

A commit-pinned tag is also pushed:

```text
ghcr.io/team-volt/ik-llama-cpp:cu12-sm61-server-<upstream-sha>
```

## Unraid settings

Repository:

```text
ghcr.io/team-volt/ik-llama-cpp:cu12-sm61-server
```

Extra Parameters:

```text
--runtime=nvidia
```

Environment variables:

```text
NVIDIA_VISIBLE_DEVICES=all
NVIDIA_DRIVER_CAPABILITIES=compute,utility
GGML_CUDA_NO_PINNED=1
```

Port mapping:

```text
9292:8080
```

Model path:

```text
/mnt/user/appdata/ik_llama/models:/models:rw
```

Post Arguments for the AboveSpec IQ4 model:

```text
--model /models/Qwen3.6-35B-A3B-IQ4_K_R4.gguf --alias qwen3.6-35b-a3b-iq4 --host 0.0.0.0 --port 8080 -ngl 99 --n-cpu-moe 99 -fa 1 -ctk q4_0 -ctv q4_0 -c 131072 -t 12 --jinja
```

If `-fa 1` still hits a Pascal-incompatible fused kernel, retry with:

```text
-fa 0
```

## Manual build trigger

The workflow supports `workflow_dispatch` inputs:

- `upstream_ref`: upstream branch/tag/SHA, default `main`
- `cuda_version`: default `12.6.2`
- `cuda_arch`: default `61-real`
- `target`: default `server`

