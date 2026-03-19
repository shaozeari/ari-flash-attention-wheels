# ARI Flash Attention Wheels

Prebuilt [flash-attention](https://github.com/Dao-AILab/flash-attention) wheels for ARI infrastructure.

## Available Wheels

| flash-attn | Python | PyTorch | CUDA | CXX11 ABI | Platform |
|-----------|--------|---------|------|-----------|----------|
| 2.8.3 | 3.10 | 2.10 | 13.0 | TRUE | linux_x86_64 |

## Installation

```bash
pip install https://github.com/shaozeari/ari-flash-attention-wheels/releases/download/v2.8.3-cu130-torch2.10/flash_attn-2.8.3+cu130torch2.10cxx11abiTRUE-cp310-cp310-linux_x86_64.whl
```

## Build Info

- Built from [Dao-AILab/flash-attention v2.8.3](https://github.com/Dao-AILab/flash-attention/tree/v2.8.3)
- Compiled on NVIDIA B300 SXM6 (Blackwell, sm_103a) with CUDA 13.0 toolkit
- PyTorch 2.10.0+cu130, Python 3.10
