# Container GPU Access

Running GPU-accelerated llama.cpp inference inside containers on the Pixel Fold phones. Uses containerd + nerdctl (not Docker).

**Runtime:** containerd 1.7.24 + nerdctl 2.0.4
**Base image:** `debian:sid` (glibc >= 2.38 required)
**Performance:** 15.02 t/s text generation (-4.7% vs host baseline)

---

## Critical Warnings

### `--pid=host` is MANDATORY for GPU access

Without it, the kernel crashes and the phone reboots. This has been confirmed 4 times. The Mali GPU driver firmware IPC requires host PID namespace visibility.

**Always include `--pid=host` in any GPU container command.**

### Root partition is only 3.9 GB

Container images and layers eat into this fast. Always use `--rm` for ephemeral containers. Monitor with `df -h /`.

### Must use `debian:sid` or `debian:trixie`

The Mali GPU driver (`libmali.so`) requires glibc >= 2.38. `debian:bookworm` ships glibc 2.36 and will fail with:
```
GLIBC_2.38 not found (required by libmali.so)
```

### Must use `sudo nerdctl` for GPU workloads

Rootless nerdctl cannot access `/dev/mali0`. Use `sudo` for any GPU container.

---

## Host Setup (One-Time)

```bash
# Verify iptables is in legacy mode (NOT nf_tables)
iptables --version
# Fix if needed:
sudo update-alternatives --set iptables /usr/sbin/iptables-legacy
sudo update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy

# Verify containerd storage points to /userdata (not root)
sudo cat /etc/containerd/config.toml | grep root
# Should point to /userdata/containerd
```

## Per-Session Setup

```bash
# Enable PMU counter access (for hardware measurement)
sudo -n sysctl kernel.perf_event_paranoid=0

# Enable debugfs GPU metrics
sudo -n chmod 755 /sys/kernel/debug
```

---

## Running GPU Inference in a Container

### Basic GPU inference

```bash
sudo nerdctl run --rm --pid=host \
  --device /dev/mali0 \
  -v /usr/lib/aarch64-linux-gnu/libmali.so.0.54.2:/usr/lib/aarch64-linux-gnu/libmali.so:ro \
  -v /usr/share/vulkan/icd.d/mali.json:/usr/share/vulkan/icd.d/mali.json:ro \
  -v /userdata/rduenas/llama.cpp/build/bin:/opt/llama:ro \
  -v /userdata/rduenas/models:/models:ro \
  -v /lib/aarch64-linux-gnu/libgomp.so.1.0.0:/lib/aarch64-linux-gnu/libgomp.so.1:ro \
  -e LD_LIBRARY_PATH=/opt/llama \
  junkyard/vulkan-sid:latest \
  /opt/llama/llama-completion \
    -m /models/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf \
    -p "The meaning of life is" \
    -n 64 -ngl 23 --simple-io
```

**Important:** Use `llama-completion`, NOT `llama-cli`. The `llama-cli` binary fills the disk with `>` characters when run without a TTY.

### GPU inference with hardware measurement

Add these flags for Heisenberg measurement support:

```bash
  -v /userdata/rduenas/heisenberg/heisenberg_snap:/opt/heisenberg_snap:ro \
  -v /sys:/sys:ro \
  -v /sys/kernel/debug:/sys/kernel/debug:ro \
  -v /tmp:/output \
  --cap-add PERFMON \
```

### Non-GPU utility container (rootless)

```bash
nerdctl run --rm --net=host debian:sid bash -c "echo hello"
```

No `sudo` needed. No GPU flags needed. Use `--net=host` because CNI bridge fails in rootless mode.

---

## Container Flag Reference

Every flag exists for a reason. Removing any of them will break something specific.

| Flag | Why Required |
|------|-------------|
| `sudo nerdctl` | Rootless cannot access GPU devices |
| `--rm` | Prevent stale containers filling the 3.9 GB root partition |
| `--pid=host` | **Prevent kernel crash on GPU access** |
| `--device /dev/mali0` | Grant GPU device access |
| `-v libmali.so` | Host GPU driver library (proprietary blob) |
| `-v mali.json` | Vulkan ICD loader configuration |
| `-v libgomp.so` | OpenMP runtime dependency |
| `-e LD_LIBRARY_PATH=/opt/llama` | Linker finds bind-mounted llama.cpp libs |
| `--cap-add PERFMON` | Enable PMU counter access (measurement only) |
| `-v /sys/kernel/debug` | Access debugfs GPU metrics (measurement only) |

---

## Cleanup

```bash
# List all containers
sudo nerdctl ps -a

# Remove all containers
sudo nerdctl rm -f $(sudo nerdctl ps -aq)

# Check disk usage
df -h /          # Root partition (keep < 80%)
df -h /userdata  # Data partition

# Nuclear option if nerdctl is stuck
sudo rm -rf /userdata/containerd/io.containerd.runtime.v2.task/default/*
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Phone reboots on container start | Missing `--pid=host` | Add `--pid=host` |
| `GLIBC_2.38 not found` | Wrong base image | Use `debian:sid` not `debian:bookworm` |
| `EACCES` on `/dev/mali0` | Running rootless | Use `sudo nerdctl` |
| Wall of `>` characters, disk fills | Using `llama-cli` | Use `llama-completion` instead |
| `no space left on device` | Root partition full | Clean containers, use `--rm` |
| PMU columns all zeros | `perf_event_paranoid` not set | `sudo sysctl kernel.perf_event_paranoid=0` + `--cap-add PERFMON` |
| `libgomp.so.1: cannot open` | Missing bind mount | Add `-v /lib/.../libgomp.so.1.0.0:...` |
| `libllama.so: cannot open` | Missing LD_LIBRARY_PATH | Add `-e LD_LIBRARY_PATH=/opt/llama` |
