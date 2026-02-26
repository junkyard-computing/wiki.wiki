# GPU Inference with llama.cpp

LLM inference on Pixel Fold phones using llama.cpp with Vulkan GPU acceleration.

**Repo:** [github.com/Ray149s/junkyard-gpu](https://github.com/Ray149s/junkyard-gpu)
**Phones used:** fold-gpu-3, fold-gpu-6, fold-gpu-9, fold-gpu-10, fold-gpu-11
**Hardware:** Google Tensor G2, ARM Mali-G710 MP7 (Valhall, 7 cores), Vulkan 1.4.313

---

## Performance Summary

| Mode | Prompt Processing | Text Generation | Notes |
|------|-------------------|-----------------|-------|
| CPU (ngl=0) | 65.25 t/s | 32.59 t/s | ARM optimized build |
| GPU full offload (ngl=23) | 76.24 t/s | 17.10 t/s | Vulkan backend |
| 2-node replication (CPU) | — | 64.05 t/s aggregate | 1.97x near-linear scaling |
| Container GPU | — | 15.02 t/s | -4.7% vs host |

**Workload guidance:**
- Use **GPU** for prompt-heavy workloads (RAG, embeddings, batch processing) — 1.17x faster than CPU
- Use **CPU** for text generation (chat, streaming) — 1.91x faster than GPU
- **Never use partial GPU offload** (ngl 1-22). Causes 91-96% text generation collapse due to per-token CPU/GPU sync overhead. Only ngl=0 (full CPU) or ngl=23 (full GPU) are viable.

---

## Building llama.cpp with Vulkan

### Prerequisites

**Install Vulkan headers:**
```bash
mkdir -p ~/local/vulkan/include
cd ~/local/vulkan
git clone --depth 1 https://github.com/KhronosGroup/Vulkan-Headers.git
export VULKAN_SDK=$HOME/local/vulkan/Vulkan-Headers
```

**Install glslc (shader compiler):**
```bash
cd /tmp
busybox wget http://deb.debian.org/debian/pool/main/s/shaderc/glslc_2024.3-1_arm64.deb
mkdir -p ~/local
dpkg-deb -x glslc_2024.3-1_arm64.deb ~/local/
export PATH=$HOME/local/usr/bin:$PATH
glslc --version  # Expected: shaderc v2024.3
```

**Verify Vulkan runtime:**
```bash
export VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/mali.json
vulkaninfo --summary
# Expected: GPU0: apiVersion = 1.4.313, deviceName = Mali-G710
```

### Build

```bash
export PATH=$HOME/local/usr/bin:$PATH
export VULKAN_SDK=$HOME/local/vulkan/Vulkan-Headers
export VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/mali.json

cd /userdata/rduenas
rm -rf llama.cpp
git clone --depth 1 https://github.com/ggerganov/llama.cpp.git
cd llama.cpp

mkdir -p build && cd build
cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_FLAGS="-march=armv8.2-a+dotprod+fp16 -O3" \
    -DCMAKE_CXX_FLAGS="-march=armv8.2-a+dotprod+fp16 -O3" \
    -DGGML_NATIVE=OFF \
    -DGGML_CPU=ON \
    -DGGML_VULKAN=ON \
    -DGGML_OPENMP=OFF \
    -DCMAKE_PREFIX_PATH=$HOME/local/vulkan/Vulkan-Headers

cmake --build . -j4  # ~5 minutes
```

**Verify:**
```bash
export LD_LIBRARY_PATH=/userdata/rduenas/llama.cpp/build/bin:$LD_LIBRARY_PATH
./bin/llama-bench --list-devices
# Expected: Vulkan0: Mali-G710 (11844 MiB, 10 CUs) | uma: 1 | fp16: 1
```

### Build Flags Explained

| Flag | Purpose |
|------|---------|
| `-march=armv8.2-a+dotprod+fp16` | Explicit ARM optimizations for Tensor G2 (+24% speedup) |
| `-DGGML_NATIVE=OFF` | Disable auto-detection (explicit flags instead) |
| `-DGGML_VULKAN=ON` | Enable Vulkan GPU backend |
| `-DGGML_OPENMP=OFF` | Avoids dependency issues on Debian |

### Required Environment Variables

```bash
export VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/mali.json
export LD_LIBRARY_PATH=/userdata/rduenas/llama.cpp/build/bin:$LD_LIBRARY_PATH
```

---

## Distributed Inference (2-Node)

Two modes have been validated. llama.cpp replication is recommended.

### llama.cpp Replication (Recommended)

Each phone runs the full model independently. Requests are distributed across phones for aggregate throughput.

**Result:** 1.97x scaling with 2 phones (64.05 t/s aggregate vs 32.59 t/s single)

```bash
# Health check
python scripts/orchestration/multi_phone_runner.py check

# Run benchmark on all phones
python scripts/orchestration/multi_phone_runner.py benchmark --ngl 0
```

**Determinism verification:**
```bash
PROMPT="The quick brown fox"
SEED=42

# Run on both phones — output should be identical
ssh fold-gpu-3 "cd /userdata/rduenas/llama.cpp && \
  taskset -c 4-7 ./build-optimized/bin/llama-cli \
  -m ../models/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf \
  -p '$PROMPT' -n 20 --seed $SEED 2>/dev/null | tail -5"

ssh fold-gpu-6 "cd /userdata/rduenas/llama.cpp && \
  taskset -c 4-7 ./build-optimized/bin/llama-cli \
  -m ../models/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf \
  -p '$PROMPT' -n 20 --seed $SEED 2>/dev/null | tail -5"
```

### distributed-llama (CPU Only)

Tensor-parallel mode works for CPU but scaling is poor (1.05x). Vulkan mode is **broken** on Mali-G710 (shader bug produces corrupted output). Not recommended.

---

## Thermal Validation

Both phones are thermally stable under sustained GPU load:
- Peak GPU temperature: 66-67°C (28-33°C below Mali-G710 thermal limit)
- GPU max frequency maintained 93-94% of inference time
- 12/12 deterministic runs with no thermal throttling
- Cross-device thermal profiles convergent (max 2°C delta)

---

## Further Reading

- Full runbooks: [`docs/runbooks/`](https://github.com/Ray149s/junkyard-gpu/tree/master/docs/runbooks) in the project repo
- Container GPU setup: See the [Container GPU Access](Container-GPU-Access) wiki page
- Known issues catalog: [`docs/reference/container_known_issues.md`](https://github.com/Ray149s/junkyard-gpu/blob/master/docs/reference/container_known_issues.md)
