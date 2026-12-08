---
layout: post
title: "Running PyTorch Locally on a 4GB GPU: uv Indexes, Caching Pools, and Loop Hygiene"
date: 2026-12-08 00:00:00-0000
categories: 
---

## 1. Introduction

Services like Colab or SageMaker give you a ready to use GPU environment. It's convenient, but how is that stuff set up under the hood? What if you want to use your own on-prem hardware?

Doing it locally with `uv` on a 4 GB laptop GPU card forces those details into the open.

I already wrote up the case for using a small laptop GPU and the landlord/warehouse/boxes model for VRAM in my previous post "[Running TensorFlow Locally on a 4GB GPU: uv Setup, CPU/GPU Toggling, and How VRAM Actually Works](https://k-candidate.github.io/2026/12/05/tensorflow-vram.html)", so I won't repeat some of the stuff in this PyTorch post. This post is my notes on the PyTorch side:
- How do I get a PyTorch wheel that still supports Pascal (`6.1`) inside a `uv` project, without breaking the rest of my dependencies?
- How do I verify that real operations execute on this GPU, not just that CUDA initialized?
- What does PyTorch's caching allocator hold onto, and what does `torch.cuda.empty_cache()` actually give back?
- Which training-loop habits quietly eat into a 4 GB ceiling?

### My Setup

If you try to replicate this and see different behavior, compare against what I ran on:
- Operating System: Ubuntu 24.04 LTS
- GPU: NVIDIA Quadro P2000 (Pascal, 4096 MiB VRAM, Compute Capability `6.1`)
- NVIDIA Driver: `580.196.07`
- Python Package Manager: `uv` `0.13.6` (`requires-python = ">=3.11"`)

You can pull the GPU fields in one command:
```bash
nvidia-smi --query-gpu=name,memory.total,compute_cap,driver_version --format=csv
```

## 2. `uv`, Wheel Indexes, and PyTorch Packages

**PyTorch encodes the accelerator target in the wheel's local version (`+cpu`, `+cu126`, `+cu130`) and publishes each variant on its own index**.  
Per the [uv PyTorch guide](https://docs.astral.sh/uv/guides/integration/pytorch/), running `uv add torch torchvision` with no index on Linux pulls from PyPI, which serves CUDA `13.0` builds (`+cu130`).

That default misses older cards:
- PyTorch's CUDA `12.8+` builds dropped Pascal (`sm_61`). See [the official announcement](https://dev-discuss.pytorch.org/t/cuda-toolkit-version-and-architecture-support-update-maxwell-and-pascal-architecture-support-removed-in-cuda-12-8-and-12-9-builds/3128) and its corresponding [tracking issue in GitHub](https://github.com/pytorch/pytorch/issues/157517).
- PyTorch phased out CUDA `12.6` wheels starting in `2.15`. See [the official announcement](https://dev-discuss.pytorch.org/t/notice-cuda-12-6-wheels-will-no-longer-be-published-from-pytorch-2-15-drops-maxwell-pascal-volta/3432) and the [tracking RFC](https://github.com/pytorch/pytorch/issues/190385).
- That leaves the `cu126` index with `torch<2.15`.

For a moment, imagine having to deal with hunting for this compatibility information without version pinning and lock files...

So the solution is to point `uv` at `cu126` when adding PyTorch instead of fixing PyPI wheels afterward:
```bash
uv add ipykernel numpy pillow
uv add "torch<2.15" torchvision --index pytorch-cu126=https://download.pytorch.org/whl/cu126
```

That produces this `pyproject.toml`:
```toml
[project]
name = "pytorch"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.11"
dependencies = [
    "ipykernel>=7.4.0",
    "numpy>=2.4.6",
    "pillow>=13.0.0",
    "torch<2.15",
    "torchvision>=0.29.1",
]

[tool.uv.sources]
torch = { index = "pytorch-cu126" }
torchvision = { index = "pytorch-cu126" }

[[tool.uv.index]]
name = "pytorch-cu126"
url = "https://download.pytorch.org/whl/cu126"
explicit = true
```

I had to manually add that last line `explicit = true`.

In there, there are 2 important things:
- `explicit = true` keeps `pytorch-cu126` off everything except packages mapped to it in `[tool.uv.sources]`, as recommended in the [uv PyTorch guide](https://docs.astral.sh/uv/guides/integration/pytorch/). Generic packages like `numpy` and `pillow` also exist on the PyTorch index; without `explicit = true`, future `uv add` calls can resolve there instead of PyPI.
- Both `torch` and `torchvision` belong in `[tool.uv.sources]`. Leaving `torchvision` on PyPI invites version mismatches against a `+cu126` `torch` wheel.

And here's what ended up landing in `.venv`:
```bash
uv run python -c "import torch, torchvision, numpy; print('torch:', torch.__version__, '| cuda:', torch.version.cuda, '| torchvision:', torchvision.__version__, '| numpy:', numpy.__version__)"
```

```text
torch: 2.14.1+cu126 | cuda: 12.6 | torchvision: 0.29.1+cu126 | numpy: 2.4.6
```

**No system-wide CUDA Toolkit needed**. The driver (`580.196.07`) handles the kernel side, and **the wheel brings the CUDA runtime libraries**. Beautiful! I remember when I had to deal with this nightmare of installing CUDA and dealing with its symlinks.

### Which PyTorch Packages Do What

| Package | Role | Needed for vision |
| --- | --- | --- |
| `torch` | Tensors, autograd, `nn`, CUDA runtime bindings | Yes |
| `torchvision` | Vision datasets, transforms, pretrained models | Yes |
| `torchaudio` | Audio I/O and transforms | No |
| `torchinfo` | Layer shapes and parameter counts | Optional |

`torchsummary` is unmaintained. `torchinfo` is the new replacement.

## 3. Verification and Explicit Devices

`torch.cuda.is_available()` only checks that CUDA initialized. I check which GPU architectures the wheel was compiled for, then run a real convolution:

```bash
uv run python -c "import torch; print('device:', torch.cuda.get_device_name(0), '| cap:', torch.cuda.get_device_capability(0), '| arch_list:', torch.cuda.get_arch_list())"
```

```text
device: Quadro P2000 | cap: (6, 1) | arch_list: ['sm_50', 'sm_60', 'sm_70', 'sm_75', 'sm_80', 'sm_86', 'sm_90']
```

```bash
uv run python -c "import torch; x = torch.randn(1, 3, 64, 64, device='cuda'); print(torch.__version__, torch.cuda.get_device_capability(), torch.nn.Conv2d(3, 8, 3).cuda()(x).shape)"
```

```text
2.14.1+cu126 (6, 1) torch.Size([1, 8, 62, 62])
```

### What `sm_60` and `sm_61` Mean

`sm` stands for Streaming Multiprocessor (NVIDIA's compute block). The digits match the GPU's compute capability: `(6, 1)` maps to `sm_61`.

CUDA builds split into 2 layers:
- PTX: virtual, forward-compatible intermediate assembly.
- SASS (Streaming ASSembler): GPU machine code compiled for a concrete `sm_XX` target.

My card is `sm_61`, while `arch_list` shows `sm_60`, not `sm_61`. Prebuilt wheels do not bundle SASS for every minor revision. Within the same major architecture (`6.x`, Pascal), `sm_60` binaries still run on `6.1`. If the wheel also includes PTX for `compute_60`, the driver can JIT-compile it for `sm_61` (with a one-time startup delay); without compatible SASS or PTX, kernels fail with "no kernel image is available for execution on the device."

Where to check both sides:
- Hardware: `nvidia-smi --query-gpu=compute_cap --format=csv` or `torch.cuda.get_device_capability(0)`.
- Wheel: `torch.cuda.get_arch_list()`.
- Architecture mapping: NVIDIA's [CUDA GPUs compute capability list](https://developer.nvidia.com/cuda/gpus). The [legacy ones (my case) have their own dedicated page](https://developer.nvidia.com/cuda/gpus/legacy).

My advice with NVIDIA tooling is simple: pin versions and use lock files wherever you can. Otherwise you end up chasing compatibility tables by hand.

### Why I used `nn.Conv2d` for the verification

`nn.Conv2d(3, 8, 3)` is a 2D convolutional layer: 3 input channels (RGB), 8 output feature maps, and a 3x3 filter. With no padding on a 64x64 input, each edge loses a pixel, leaving 62x62. So `(1, 3, 64, 64)` comes back as `(1, 8, 62, 62)`.

I use it instead of a matrix multiply because vision models lean on cuDNN convolution kernels, and that is where old-architecture mismatches show up first.

**CUDA ops are also asynchronous:** Python gets control back once a kernel is queued, not when it finishes. I call `torch.cuda.synchronize()` before stopping a timer or reading memory counters.

### Nothing Moves to the GPU on Its Own

Now we're moving inside the Jupyter notebook (or the python file).

New tensors and modules start on CPU. Moving the model is not enough. **Every tensor that touches it has to live on the same device:**
```python
import torch

m = torch.nn.Linear(4, 2).cuda()
x = torch.randn(1, 4)  # still on CPU
m(x)
```

```text
RuntimeError -> Expected all tensors to be on the same device, but got mat1 is on cpu, different from other tensors on cuda:0 (when checking argument in method wrapper_CUDA_addmm)
```

So, in actual code, I just pick the device once and pass it everywhere instead of scattering `.cuda()` calls:
```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model = model.to(device)
x = x.to(device)
```

`model.to(device)` moves parameters and buffers in place and returns `self`, which is why both `model.to(device)` and `model = model.to(device)` work. `x.to(device)` returns a tensor without mutating `x`, so reassigning `x` is what actually moves it.

## 4. How PyTorch Holds VRAM

Using the landlord/warehouse/boxes model from [my TensorFlow post](https://k-candidate.github.io/2026/12/05/tensorflow-vram.html), PyTorch still sits inside the same NVIDIA driver lease (Layer 1). What changes is the warehouse manager (Layer 2).

Calling the driver to allocate and free memory on every tensor op is too slow, so PyTorch runs its own caching allocator. Three counters separate the layers:
- `torch.cuda.memory_allocated()`: bytes backing live tensors (Layer 3).
- `torch.cuda.memory_reserved()`: bytes held by PyTorch's caching pool (Layer 2).
- `torch.cuda.max_memory_allocated()`: high-water mark for live tensor bytes.

`nvidia-smi` sits below all of them (Layer 1). It includes the CUDA context, cuDNN handles, and anything else sharing the card.

I ran a single `Conv2d` batch (`32 x 3 x 224 x 224` into `64` channels), deleted the references, and then flushed the cache:
```python
import gc
import torch

def stats(label):
    torch.cuda.synchronize()
    mb = 1024 ** 2
    print(
        f"{label:18s} | alloc={torch.cuda.memory_allocated()/mb:6.1f} MiB"
        f" | resv={torch.cuda.memory_reserved()/mb:6.1f} MiB"
        f" | peak={torch.cuda.max_memory_allocated()/mb:6.1f} MiB"
    )

stats("start")
buf = torch.randn(32, 3, 224, 224, device="cuda")
conv = torch.nn.Conv2d(3, 64, 3, padding=1).cuda()
out = conv(buf)
stats("after conv")

del buf, conv, out
gc.collect()
stats("after del")

torch.cuda.empty_cache()
stats("after empty_cache")
```

```text
start              | alloc=   0.0 MiB | resv=   0.0 MiB | peak=   0.0 MiB
after conv         | alloc= 410.4 MiB | resv= 414.0 MiB | peak= 410.7 MiB
after del          | alloc=   0.0 MiB | resv= 414.0 MiB | peak= 410.7 MiB
after empty_cache  | alloc=   0.0 MiB | resv=   0.0 MiB | peak= 410.7 MiB
```

`after del` is the tricky part. Live tensor memory dropped to `0.0 MiB`, while `resv` stayed at `414.0 MiB`. That is not a leak. PyTorch kept the blocks so the next step can reuse them without asking the driver again.

`torch.cuda.empty_cache()` changes what happens next. **Unlike TensorFlow's BFC pool, PyTorch lets me hand unused blocks back mid-process**: `resv` dropped to `0.0 MiB`. Afterward, `nvidia-smi` showed `63 MiB` used on the card (`56 MiB` for the Python process, `4 MiB` for Xorg) for the CUDA context and cuDNN state, not a `414 MiB` pool.

Two limits keep us from overusing it:
- `empty_cache()` **only releases _free_ cached blocks**. If a live variable still points to a tensor or model, `alloc` stays up and nothing moves.
- **Fragmentation** still matters. One small live tensor pinned inside a large segment can keep that segment from going back.

Treat `empty_cache()` as a **boundary call between runs**, after `del`. Calling it inside a training loop just makes PyTorch reserve the same blocks again on the next batch.

## 5. Loop Hygiene and Troubleshooting

Writing the training loop is where the 4 GB might disappear. There is no `fit()` wrapper hiding state between steps, so three habits decide whether memory stays flat:
- **Extract scalars with `loss.item()`.** `running_loss += loss` adds a tensor with autograd history attached, not a Python float. Each step pins another node in the graph.
- **Separate `torch.no_grad()` from `model.eval()`.** They do different jobs and neither implies the other. `torch.no_grad()` stops autograd from saving forward activations for a backward pass I am not running. `model.eval()` disables `Dropout` and tells `BatchNorm` to use running stats instead of batch stats. Validation needs both.
- **Call `optimizer.zero_grad()` every step.** PyTorch accumulates into `.grad` instead of overwriting it. That breaks updates first, and keeps `.grad` buffers live until cleared.

I ran 25 steps on a `Linear(1280, 10)` layer to see the graph-retention pattern directly:
```python
import gc, torch

mb = 1024 ** 2
layer = torch.nn.Linear(1280, 10).cuda()
x = torch.randn(32, 1280, device="cuda")

leaky = 0.0
for step in range(25):
    loss = layer(x).pow(2).mean()
    leaky = leaky + loss  # keeps the autograd graph per step
    if step in (0, 12, 24):
        print(f"leaky step {step:2d} | alloc={torch.cuda.memory_allocated()/mb:6.2f} MiB")

del leaky, loss
gc.collect()
torch.cuda.empty_cache()

clean = 0.0
with torch.no_grad():
    for step in range(25):
        loss = layer(x).pow(2).mean()
        clean += loss.item()
        if step in (0, 12, 24):
            print(f"clean step {step:2d} | alloc={torch.cuda.memory_allocated()/mb:6.2f} MiB")

del layer, x, loss
gc.collect()
torch.cuda.empty_cache()
```

```text
leaky step  0 | alloc=  8.33 MiB
leaky step 12 | alloc=  8.35 MiB
leaky step 24 | alloc=  8.37 MiB
clean step  0 | alloc=  8.33 MiB
clean step 12 | alloc=  8.33 MiB
clean step 24 | alloc=  8.33 MiB
```

`+0.04 MiB` across 25 steps looks harmless on one linear layer. But it's to prove the concept.  
It climbs because each step keeps a small autograd node alive. On a deep backbone with saved intermediates (or validation missing `torch.no_grad()`) the same habit turns into **hundreds of megabytes**.

As a solution, one can, between runs, drop references first and flush the pool second:
```python
del model, optimizer
gc.collect()
torch.cuda.empty_cache()
```

One host-side trap worth separating from VRAM: `DataLoader(num_workers=...)` multiplies system RAM, not GPU memory. `pin_memory=True` also claims page-locked host RAM for faster copies, so I leave it off when host memory is tight.

### Troubleshooting Cheat Sheet


| Symptom | Cause | Fix |
| --- | --- | --- |
| `RuntimeError` naming `cpu` and `cuda:0` | Model moved, input or target stayed on CPU | Move both with `.to(device)` and reassign tensors |
| `torch.cuda.is_available()` is `True`, conv fails | Wheel lacks matching `sm_XX` / PTX for older GPU | Check `get_arch_list()` and switch wheel index |
| `alloc` is `0`, `resv` stays high | Caching allocator kept freed blocks | Expected; call `empty_cache()` between runs |
| `empty_cache()` barely moves `nvidia-smi` | Live variable still holds refs, or fragmentation | `del` objects + `gc.collect()` first |
| `alloc` climbs step by step | `loss` kept as tensor, or missing `torch.no_grad()` | Use `loss.item()`; wrap validation in `torch.no_grad()` |
| Validation metrics jitter or drift | `torch.no_grad()` set, `model.eval()` missing | Call `model.eval()` for val, `model.train()` after |
