# vLLM forks (RDNA2 / gfx1030)

This page answers which repo to clone, which kernels exist at the 4 Dec audit pin `32d4cd85`, and how a recipe picks them. Live `rdna_extras` tip is [`4569f249`](https://github.com/opengfx1030/vllm-rdna/commit/4569f249bdfbecd2959912cdd384e5a457fbafca). This fork is the secondary vLLM path; main engine is [Radiance](../radiance.md).

Source: [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna) `rdna_extras` @ [`32d4cd85`](https://github.com/opengfx1030/vllm-rdna/commit/32d4cd8589dc655794d33ea8959e54f16069f123). Dated Hub-vs-HEAD notes: [Fork progress](fork-progress.md). Merges after this pin (Qwen4 `#264`–`#270`, Flash-Next `#267`/`#269`) are listed on [fork progress](fork-progress.md#after-the-4-dec-pin). The kernel sections below stay the 4 Dec pin.

## Fork landscape {#fork-landscape}

| Repo / branch | Role |
|---|---|
| **[`opengfx1030/vllm-rdna` @ `rdna_extras`](https://github.com/opengfx1030/vllm-rdna)** | Secondary vLLM tree. Upstream vLLM **v0.34.0** plus the RDNA port ([README @ `4569f249`](https://github.com/opengfx1030/vllm-rdna/blob/4569f249bdfbecd2959912cdd384e5a457fbafca/README.md)). File PRs here. |
| **GHCR `ghcr.io/opengfx1030/vllm-rdna`** | Images of this tree (`nightly`, `nightly-0.34.0-rocm7.14.0`). Built from `docker/Dockerfile.rdna` in the same repo. The README says the separate `vllm-rdna-docker` repo is not part of these builds. |
| **Hub `blivioniag/vllm-rdna:v0.31.0-extras`** | 11 Oct 2026 extras bake (ROCm 7.14, torch 2.12, Triton 3.7.1). Historical relative to this tip. Older tags `v0.27.1-extras*` / `v0.28.0-extras` are A/B only. |
| **[`leapdragon/vllm-rdna2-qwen`](https://github.com/leapdragon/vllm-rdna2-qwen)** | Older Flash-Next container. Not the moving kernel tree. |
| **`blivioniag/vllm` @ `rdna2_extras`** | Predecessor. Public repo is gone. Do not file PRs there. |
| **[`7mxy/vllm-rdna`](https://github.com/7mxy/vllm-rdna)** | Personal DeepSeek V4 / V4.1 Flash fork of this tree. `#vllm-rdna` (14 Dec). **Not** Hub, **not** day-to-day extras. [DeepSeek](flash-next-serve.md#deepseek-v4-flash). |

Companion recipe notes also live in [`leapdragon/vllm-rdna2-recipe`](https://github.com/leapdragon/vllm-rdna2-recipe) (mirror [`opengfx1030/vllm-rdna2-recipe`](https://github.com/opengfx1030/vllm-rdna2-recipe)). The launcher that this wiki serves with is `tools/rdna/serve_rdna.sh` in the official tree.

### Progress snapshot {#progress-snapshot}

[Fork progress](fork-progress.md) is the short Hub vs HEAD list, including FITQ (`#261`, `#263`) and the `fa_rdna2` prefill upgrade (`#256`).

### Consolidation status {#consolidation-status}

Current tree, not a second chronicle:

| Item | At `32d4cd85` |
|---|---|
| Version | README: upstream **v0.34.0** + RDNA port. |
| Day-to-day Flash-Next file | `tools/rdna/recipes/flashnext-mtp2.env` — TP=4, MTP=2, `ATTN=fa`, `FULL_AND_PIECEWISE`, `VLLM_RDNA2_W4A8_SDOT4=1`. The file sets `VLLM_RDNA_AR=1`. Library default stays **0**. |
| FA-RDNA2 | On when `ATTN=fa` (`rdna_select_attention` exports `VLLM_USE_RDNA2_FA=1` and `--attention-backend RDNA_ATTN`). `#256` rewrote the prefill. `#257` ([`315fcb70`](https://github.com/opengfx1030/vllm-rdna/commit/315fcb7045283f8be0ee1697e64d4ca18f971042)) deleted `csrc/rocm/fa_rdna2.cu` and split it. The default GQA prefill kernel is in `csrc/rocm/fa_rdna2_prefill_gqa.cuh`. The older “FA is disabled after `#17`” note is not true of this tip. |
| QSA (Flash-Next full attention) | Decode HIP is default (`VLLM_RDNA_QSA_HIP` defaults to 1). Prefill sparse split-K is still Triton. See [attention backends](#attention-backends). |
| EXL3 | `27b-exl3` is **mul1**, `EAGER=0`. |
| Images of HEAD | GHCR nightly from this repo. Hub `v0.31.0-extras` is the October bake. |
| Pin | ROCm **7.14**, torch **2.12.0+rocm7.14.0**, Triton **3.7.1**. Do not bump it. |

Per-PR tok/s that had no named receipt file were removed in the fact audit.

## The `rdna_extras` fork {#the-rdna_extras-fork}

<a id="the-rdna2_extras-fork-fork-1"></a>

`rdna_extras` is the default branch. It exists because gfx1030 has no WMMA. Quantized GEMM uses vector packed-dot instructions. Decode W4A16 in `csrc/rocm/q_gemm_rdna2.cu` calls `v_dot2_f32_f16` (`__builtin_amdgcn_fdot2`). Prefill is `gptq_gemm_rdna2_prefill` in `q_gemm_rdna2_prefill.cu`.

## Branches

| Branch | Purpose |
|---|---|
| `rdna_extras` | Default. PRs land here. |
| `main` | Upstream-tracking baseline. |

Historical personal-fork names (`rdna2_extras`, `feat/enable-gfx1030`) are not this repo.

## What's in it

Paths below were checked at `32d4cd85`, except the FA files, which `#257` replaced. Those are at [`315fcb70`](https://github.com/opengfx1030/vllm-rdna/commit/315fcb7045283f8be0ee1697e64d4ca18f971042). `csrc/rocm/fa_rdna2.cu` is gone at that commit.

### Attention {#attention}

- FA-RDNA2 is five translation units plus three headers. Units: `fa_rdna2_cache.cu` (KV-cache writer), `fa_rdna2_decode.cu` (paged split-K decode), `fa_rdna2_int4.cu` (INT4 KV decode and prefill), `fa_rdna2_legacy.cu` (non-default prefill fallbacks), `fa_rdna2_prefill.cu` (FP16/BF16 GQA prefill launches). Headers: `fa_rdna2_common.cuh` (`fa_dot2` is `__builtin_amdgcn_fdot2`), `fa_rdna2_kv_traits.cuh`, `fa_rdna2_prefill_gqa.cuh` (`fa_prefill_paged_varlen_gqa_kernel`). Python is still `vllm/v1/attention/ops/fa_rdna2_backend.py` and `vllm/v1/attention/backends/rdna_attn.py`. QK and PV in the GQA kernel use `fa_dot2`. The double-buffer and Wave32 ping-pong comment is the D=128 branch only.
- `csrc/rocm/qsa_rdna2.cu` plus `vllm/models/qwen4_exp/amd/ops/qsa_rdna2.py` — Flash-Next QSA. HIP decode when `VLLM_RDNA_QSA_HIP=1` (the default). The module doc says sparse split-K prefill stays on Triton.
- `csrc/rocm/rdna/dsv4/sparse_mla_decode.cu` plus `vllm/v1/attention/ops/rocm_rdna2_mla_sparse.py` — sparse MLA decode op `sparse_mla_decode_rdna2`, gated by `VLLM_USE_RDNA2_MLA=1`. There is no `csrc/rocm/sparse_mla_rdna2.cu` in this tree.
- `csrc/rocm/rdna/hy4/sparse_mla_fp16_rdna2.cu` — Hy4 sparse MLA.
- `csrc/rocm/rdna/dsv4/indexer_mqa_logits.cu` — DeepSeek-V4 indexer. The old name `indexer_paged_mqa_rdna2.cu` is not in the tree.

### Quantized GEMM

- `csrc/rocm/q_gemm_rdna2.cu`, `q_gemm_rdna2_prefill.cu`, `q_gemm_rdna2_common.cuh` — W4A16 decode and prefill.
- `csrc/rocm/w4a8_sdot4_rdna2.cu` — opt-in W4A8 prefill (`VLLM_RDNA2_W4A8_SDOT4`). Decode below 33 rows stays W4A16 (`vllm/model_executor/kernels/linear/mixed_precision/rdna2_w4a16.py`).
- `csrc/rocm/q_gemm_w8a16_fp8_rdna2.cu`, `gemm_w8a8_i8_rdna2.cu` — FP8 / INT8 paths.
- `csrc/rocm/qdq_4_rdna2.cuh`, `qdq_8_rdna2.cuh`, `qdq_fp8_rdna2.cuh`.
- `csrc/rocm/fitq_rdna2.cu` — FITQ (`#261`).
- EXL3: in-tree quantization (`vllm/model_executor/layers/quantization/exl3.py`). Codebooks include `mul1`. The 27B recipe is mul1-only. 3inst is a different codebook, not the recipe.

### MoE (mixture of experts) {#moe-mixture-of-experts}

- `csrc/rocm/moe_q_gemm_rdna2.cu`, `moe_w8a16_rdna2.cu`, `moe_w4a8_rdna2.cu`, `moe_w8a16_fp8_rdna2.cu`.
- Python experts under `vllm/model_executor/layers/fused_moe/experts/` (`rdna2_mxfp4_moe.py` and neighbors).

An older note said the fused HIP MoE atomic path is not bit-identical across runs. That was a September chat report with no kernel receipt in this pass. Do not switch kernels from that note. The decode kernel comment still says partial sums use a packed CAS on f16 because gfx1030 has no native packed f16 global atomic.

### Qwen3.8-27B shape

From [`Qwen/Qwen3.8-27B` config.json](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json). Stored dtype is bfloat16.

```mermaid
flowchart TB
  e["embed, hidden 5120"] --> g
  subgraph g["16 groups, 64 layers"]
    a["3 times: GDN then dense FFN 17408. 16 QK heads, 48 V heads"]
    b["1 time: full attention, 24 Q heads, 4 KV heads, head_dim 256, then dense FFN"]
    a --> b
  end
  g --> h["lm_head"]
  g -.-> m["MTP times 1"]
```

### GDN (gated delta-net)

Files present: `gdn_decode_rdna2.cu`, `gdn_prefill_prep_rdna2.cu`, `gdn_prefill_kkt_rdna2.cu`, `gdn_prefill_solve_wy_rdna2.cu`, `gdn_prefill_delta_h_rdna2.cu`, `gdn_prefill_o_rdna2.cu`. `VLLM_GDN_HIP_PREFILL` defaults to on in `vllm/model_executor/layers/mamba/gdn/qwen_gdn_linear_attn.py` (anything other than `1` disables it). Microbench multiples from chat are not repeated here.

## Using it

Hub October bake:

```bash
docker run -it --rm \
  --device /dev/kfd --device /dev/dri --group-add video --group-add render \
  --security-opt seccomp=unconfined --ipc host -p 8000:8000 \
  docker.io/blivioniag/vllm-rdna:v0.31.0-extras \
  vllm serve <model> --dtype float16
```

This tip: [Host venv](host-venv.md) and `bash tools/rdna/serve_rdna.sh RECIPE=flashnext-mtp2`. The launcher always appends `--dtype float16`.

## Kernel dispatch on gfx1030 {#kernel-dispatch-on-gfx1030}

`serve_rdna.sh` sources `tools/rdna/recipes/<name>.env`, then starts either `vllm.entrypoints.openai.api_server` (`SERVE_ENTRY=api`) or `vllm.entrypoints.cli.main serve` (`cli`). `RUST_FRONTEND=1` is allowed only with `cli`.

```mermaid
flowchart TD
  recipe["recipes/NAME.env"] --> sh["serve_rdna.sh"]
  sh --> entry{"SERVE_ENTRY"}
  entry -->|api| api["openai.api_server"]
  entry -->|cli| cli["cli.main serve"]
  cli --> rust{"RUST_FRONTEND=1"}
  api --> eng["Engine dtype float16, TP/PP, compilation config"]
  rust -->|yes| rs["VLLM_USE_RUST_FRONTEND"]
  rust -->|no| eng
  rs --> eng
  eng --> gemm{"W4A16 linear, rows M"}
  gemm -->|"M >= 33 and VLLM_RDNA2_W4A8_SDOT4=1"| w4a8["w4a8_sdot4 prefill"]
  gemm -->|"M <= 32 and K >= 4096"| dec["q_gemm_rdna2.cu fdot2 decode"]
  gemm -->|other prefill| pref["q_gemm_rdna2_prefill.cu"]
  eng --> attn{"Attention owner"}
  attn -->|"ATTN=fa dense / hybrid FA"| fa["RDNA_ATTN + fa_rdna2_prefill.cu / fa_rdna2_decode.cu"]
  attn -->|"Flash-Next QSA decode"| qsa["qsa_rdna2 HIP, default on"]
  attn -->|"QSA prefill split-K"| trit["Triton split-K"]
  attn -->|GDN| gdn["gdn_*_rdna2.cu"]
```

Selection inside `rdna2_w4a16.py` (`_rdna2_w4a16_select_kernel`): W4A8 only when the flag is set, `M` is at least 33, and the shape fits. AWQ with `M > 32` uses the prefill kernel. `M <= 32` and `K >= 4096` uses `rdna2_decode` (V_DOT2). Otherwise prefill.

`ATTN=fa` is the launcher default if a recipe omits it (`rdna_launcher_common.sh`). `ATTN=triton` sets `TRITON_ATTN` and `VLLM_USE_RDNA2_FA=0`. `ATTN=none` passes no `--attention-backend`.

GPTQ / AWQ dense linear class on gfx10x is `RDNA2W4A16LinearKernel` when the extras build is active. Startup should say so. `VLLM_DISABLED_KERNELS=ExllamaLinearKernel,TritonW4A16LinearKernel` forces that class when an older image still prefers Exllama or Triton.

### Attention backends {#attention-backends}

- `ATTN=fa` → `VLLM_USE_RDNA2_FA=1`, `--attention-backend RDNA_ATTN`, `VLLM_FA_RDNA2_GQA_DECODE` default `1`.
- Flash-Next full-attention layers are the QSA owner (`QWEN4_EXP_QSA_TRITON` is still the backend name). They do not use `fa_rdna2` for that owner. Decode goes to HIP (`qsa_use_rdna2`) when `VLLM_RDNA_QSA_HIP=1` and the dtype is fp16. Prefill split-K stays Triton (`qsa_rdna2.py` module comment). Seeing Triton on a long QSA prefill is expected. Seeing Triton on QSA decode means the HIP gate is off.
- `VLLM_ROCM_MONO_DECODE` defaults false. Pass `--monokernel` only on recipes that already do.
- Optional knobs `VLLM_FA_RDNA2_GQA_MODE` (default `subgroup`) and `VLLM_FA_RDNA2_SPLIT_DECODE` are A/B switches, not a second serve recipe.

Graphs: recipes that set `EAGER=0` and `CG_MODE=FULL_AND_PIECEWISE` pass a `--compilation-config`. `EAGER=1` passes `--enforce-eager`. `27b-exl3` is `EAGER=0`.

Library all-reduce: `VLLM_RDNA_AR` defaults to `0`. Failed custom all-reduce falls back to RCCL. Do not set `VLLM_FORCE_CUSTOM_ALL_REDUCE` to make AR the default. Individual recipe files may set `VLLM_RDNA_AR=1`; that is the file.

APC: a command you write stays off (`--no-enable-prefix-caching`). The launcher’s `prefix-caching` feature token follows `ENABLE_PREFIX_CACHING` (default `1` inside the script when the token is present). This audit does not flip those recipe tokens.

## Building from source

Match the README pin. Do not pass `--torch-backend` on the 7.14 wheel (the README says the rocm7.14 index has no matching torchaudio wheel for CPython 3.12).

```bash
uv venv --python 3.12 venv-7.14.0
source venv-7.14.0/bin/activate
uv pip install --pre --force-reinstall \
  --index-url https://repo.amd.com/rocm/whl-multi-arch/ \
  "torch==2.12.0+rocm7.14.0" \
  "torchvision==0.27.0+rocm7.14.0" \
  "torchaudio==2.11.0+rocm7.14.0" \
  "triton==3.7.1"
uv pip install \
  --index-url https://repo.amd.com/rocm/whl-multi-arch/ \
  "rocm-sdk-device-gfx1030==7.14.0" \
  "amd-torch-device-gfx1030==2.12.0+rocm7.14.0"
git clone -b rdna_extras https://github.com/opengfx1030/vllm-rdna.git
cd vllm-rdna
VLLM_USE_PRECOMPILED=0 ENABLE_CK=0 \
  ROCM_HOME="${ROCM_HOME:-/opt/rocm/core-7.14}" \
  PYTORCH_ROCM_ARCH=gfx1030 \
  uv pip install -e . --no-build-isolation
```

Kernel tests:

```bash
pytest tests/kernels/quantization/test_rdna2_w4a16.py
pytest tests/kernels/attention/test_fa_rdna2_shape_sweep.py
```

File issues on [`opengfx1030/vllm-rdna`](https://github.com/opengfx1030/vllm-rdna/issues).
