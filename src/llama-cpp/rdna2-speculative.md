# RDNA2 fork — Speculative decoding

This page answers how the RDNA2 fork turns on MTP and DFlash sidecars, and which Flash-Next GGUF lines are community recipes rather than measured defaults.

Flash-Next’s shape, from [`config.json`](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/config.json). The n-gram tensor is `per_layer_token_embd.weight`, not `ple_ngram_embd`.

```mermaid
flowchart TB
  tok["embed, hidden 2560, 4 hyper-connection streams"] --> g
  subgraph g["12 groups, 48 layers"]
    a["3 GDN layers then MoE"]
    b["1 QSA layer then MoE. 12 of these hold KV"]
    a --> b
  end
  ple["n-gram table at layer 2"] -.-> g
```

> **WIP:** Community-tested configs. See [Verification status](../reference/verification.md#llama-cpp-rdna2).

## DFlash / MTP basics

```bash
  --spec-type draft-dflash \
  --spec-draft-model /path/to/dflash.gguf \
  --spec-draft-n-max 6
```

`--spec-draft-n-max` is a workload knob; start at the draft model's block size and tune.

## DFlash2 + ngram (community-tested)

DFlash2 shines on **real workloads** (coding, agents, long context) more than short synthetic benches —
community members saw DFlash2 alone score lower than MTP on a 20k bench (~30 vs ~40 t/s) but win on actual
agent/coding sessions (~47 t/s with 700+ t/s prefill).

**Draft model quant:** use **Q4_K_M** for the DFlash2 draft GGUF — do **not** use Q8_0 for the drafter
(same acceptance, slower).

**Recommended draft GGUF** (Aug 2026):

- [`incoai/Qwen3.8-27B-DFlash2-GGUF`](https://huggingface.co/incoai/Qwen3.8-27B-DFlash2-GGUF) — this card says it is a draft, not a standalone model.

**Target GGUF, not a draft:**

- [`webhie/Qwen3.8-27B-Q4-AutoRound-Code-GGUF`](https://huggingface.co/webhie/Qwen3.8-27B-Q4-AutoRound-Code-GGUF) — full Qwen3.8-27B Q4_0 AutoRound target (15.72 GB plus a 1.84 GB mmproj). The MTP layer is retained in the target file.

**Coding / ngram-map-k4v**:

```bash
--spec-type draft-dflash,ngram-map-k4v \
  --spec-draft-n-max 5 \
  --spec-ngram-map-k4v-size-n 12 \
  --spec-ngram-map-k4v-size-m 48
```

**General / ngram-mod**:

```bash
--spec-type draft-dflash,ngram-mod \
  --spec-draft-n-max 5 \
  --spec-ngram-mod-n-match 24 \
  --spec-ngram-mod-n-min 48 \
  --spec-ngram-mod-n-max 64
```

Use **tg1024+** (not tg32) for realistic decode benchmarks. DFlash2 is more consistent at long context;
MTP acceptance tends to fall off. `#llamacpp` (Aug 26 2026): prefer the **DFlash2 Q4_K_M drafter**
over MTP when context grows — same advice as the draft-quant row above.

**Prefill cost:** DFlash tends to **hurt prompt processing more than MTP**. If PP is the bottleneck
(short chats, many reconnects), A/B MTP first; if long-context decode matters more, keep DFlash2.

## Qwen3.8 Flash-Next (experimental)

Community benches (4× V620, layer vs tensor split) show Flash-Next **layer-split** can run, while
**tensor split** on experimental qwen4exp / Flash-Next branches is still rough. Fork maintainers have
deferred dedicated Flash-Next work until upstream settles — expect **experimental** support via
upstream merges only, not a polished gfx1030 profile.

Flash-Next on llama.cpp is the offload / GGUF path. Resident 4× serving is the vLLM recipe
[Flash-Next](../vllm/flash-next.md#qwen38-flash-next-on-vllm). Chat tok/s comparing the two had no receipt and are not repeated.

**MTP load:** `#llamacpp` / `#general` (Sep 16–18): **Unsloth Studio** and some **RDNA2 forks**
often **refused Flash-Next MTP** until you built a tree with the **upstream MTP PR**, or used
**Unsloth desktop**. Community Sep 18: **stock** llama.cpp + MTP was the path that loaded for one
host when forks did not. `#llamacpp` (Sep 19): two public trees **did** load MTP when Studio's
bundled llama.cpp would not (including versus that Studio fine-tune) —
[`markldn/llama.cpp-qwen4exp-rdnaport-latest`](https://github.com/markldn/llama.cpp-qwen4exp-rdnaport-latest)
and [`okigan/llama.cpp` `qwen4exp-mtp-fix`](https://github.com/okigan/llama.cpp/tree/qwen4exp-mtp-fix).
The same host **could not get tensor parallel** on either. `#llamacpp` (Sep 20): that host then
reported **Studio's bundled llama.cpp now loads MTP** (called a same-day bundle fix) — re-try the
bundled binary before compiling a fork. **Needs verify** (one report). Public walkthrough:
[Unsloth Qwen3.8-Flash-Next / MTP](https://unsloth.ai/docs/models/qwen3.8-next). Ubuntu **26.04**
shipping **ROCm 7.1** is a separate A/B from MTP (wiki still prefers **7.2.0** or **7.14.0** for
multi-GPU). **3× V620 + 32 GB host RAM** was not enough; community later loaded **3× + MTP** with
about **64 GB** host RAM (SSD offload untested). **4× + 128 GB** with Q4 weights / Q8 KV / Q8 MTP
is the class that got a larger server up.

Chat snapshots from Sep–Oct 2026 (LocalAI, APEX, IQ4_XS, Swift, 3× and 4×) quoted prefill and decode tok/s with no named log. Those numbers are removed. The packs people named are still useful as pointers, not as a leaderboard:

Packs named in those threads, without speeds:

- 2× layer-split IQ4_XS: [recipe below](#flash-next-2x-iq4).
- 2× Swift IQ3_XXS + MTP: [serving line](rdna2-serving.md#swift-iq3-xxs-2x).
- LocalAI YAML: [serving](rdna2-serving.md#localai-flash-next-yaml).
- Other packs mentioned, not re-benched here: [`mudler/Qwen3.8-Flash-Next-APEX-GGUF`](https://huggingface.co/mudler/Qwen3.8-Flash-Next-APEX-GGUF), [`Navin-Models/Qwen3.8-Flash-Next-Uncensored-AD-4.27-GGUF`](https://huggingface.co/Navin-Models/Qwen3.8-Flash-Next-Uncensored-AD-4.27-GGUF), [`ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-Coder-GGUF`](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-Coder-GGUF). The ISTA card removes half the routed experts (512 down to 256) and keeps the rest at 3.5 bpw. It is not a same-shape quant of the full model.

N-gram tables are the tensor `per_layer_token_embd.weight` ([Unsloth engram README](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/blob/main/engram/README.md)). There is no tensor named `ple_ngram_embd`. The IQ4_XS recipe should pin that weight to CPU. A size in GB was chat-only and is not repeated. The BF16 table is 102.4 GB (10^9 bytes), which is 95.4 GiB.

`#vllm-rdna` (Sep 14): if you **must** CPU/RAM-offload Flash-Next (2× V620, or 4× with a too-small
KV pool), **llama.cpp is the better offload engine** than Hub / resident vLLM. HEAD after
[`#146`](https://github.com/opengfx1030/vllm-rdna/pull/146) (28 Oct) adds a vLLM expert-offload
wrapper — [2× serve](../vllm/flash-next-serve.md#flash-next-2x-moe-offload). vLLM still wins on
**4×** when everything stays in VRAM.

### 2× V620 community recipe (IQ4_XS, layer split) {#flash-next-2x-iq4}

Sanitized from a community “fastest I got” serve line. **`-t` / `--threads-batch` are host-specific**
— set them to your cores. Layer-split ratios (`-ts 53,47`) and `--n-cpu-moe 6` are starting points,
not a fork profile.

```bash
ROCBLAS_USE_HIPBLASLT=1 ./build/bin/llama-server \
  -m /path/to/Qwen3.8-Flash-Next-UD-IQ4_XS-00001-of-00003.gguf \
  --alias flashnext \
  -ngl 99 -sm layer -ts 53,47 \
  -c 65000 --flash-attn on --parallel 1 \
  --cache-type-k f16 --cache-type-v f16 \
  --n-cpu-moe 6 \
  --mmproj /path/to/mmproj-F16.gguf \
  -ot 'per_layer_token_embd\.weight=CPU' \
  -t 8 --threads-batch 14 -b 2048 -ub 512 \
  --spec-type ngram-mod \
  --spec-ngram-mod-n-match 24 \
  --spec-ngram-mod-n-min 12 \
  --spec-ngram-mod-n-max 16 \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0 \
  --host 0.0.0.0 --port 8081 --jinja --load-mode none
```

The tok/s quoted for this host had no receipt. Prefer the
[RDNA2 fork](rdna2-overview.md) over a random ROCm build. `--load-mode none` avoids
[DAX mmap](../troubleshooting/llama-cpp.md#dax-backed-mmap-oopses-amdgpu-svm) issues if the GGUF
sits on a special mount.

### Full DFlash2 serve example (TP4, Qwen3.8-27B)

```bash
HSA_NO_SCRATCH_RECLAIM=1 GGML_HIP_RDNA2_AUTO=1 GGML_HIP_SAFE_STATE_IO=1 \
GGML_TP_SHARDED_OUTPUT=1 HSA_OVERRIDE_GFX_VERSION=10.3.0 \
./build/bin/llama-server \
  -m ./models/qwen38-27b-q4s8/autoround/Qwen3.8-27B-Q4_0.gguf \
  -ngl all --split-mode tensor --tensor-split 1,1,1,1 \
  --device ROCm0,ROCm1,ROCm2,ROCm3 --flash-attn on \
  --ctx-size 262144 --batch-size 8192 --ubatch-size 4096 \
  --host 0.0.0.0 --port 8080 --metrics \
  --reasoning-effort xhigh --reasoning-preserve \
  --spec-type draft-dflash,ngram-map-k4v \
  --spec-ngram-map-k4v-size-n 12 --spec-ngram-map-k4v-size-m 48 \
  --spec-draft-n-max 5 \
  -md ./models/qwen38-27b-q4s8/dflash2/Qwen3.8-27B-DFlash2-Q4_K_M.gguf \
  --device-draft ROCm0 --parallel 1 --spec-draft-ubatch-size 4096 \
  --cache-ram 65535
```

## MTP on tensor-split setups

Pin the draft to one GPU while the main model stays tensor-split:

```bash
--spec-type draft-mtp --spec-draft-n-max 4 --spec-draft-ngl 999 --spec-draft-device ROCm0
```

Community tuning tip (Qwen3.8-27B Q8, TP4, real prompts): **`--spec-draft-n-max 3`** often beat
`n=4` (higher acceptance / mean accepted length). A/B on your workload — do not trust 100% draft
acceptance in synthetic benches (usually a bad prompt).

**MXFP4** quants (e.g. `quark75/Qwen3.8-27B-MXFP4-GGUF`) pair well with MTP on TP2 — see
[Serving](rdna2-serving.md#docker-example).

HIP **sidecar** speculative decoding is now an opt-in fork path (`#llamacpp`, Sep 2026):

```bash
export SPEC_SIDECAR=1   # moves MTP/DFlash logic outside the main llama.cpp process
```

Pair with `--spec-draft-p-min 0.0` (fork maintainer tip). Sidecar work is still evolving — pull latest
`edwinbrowwn/llama.cpp-rdna2` and prefer MTP over DFlash on the sidecar path while DFlash remains slow.
Track the fork README for flag churn; do not treat `SPEC_SIDECAR` as required for the built-in MTP flags
above.

### Sidecar / DFlash gotchas (Sep 2026) {#sidecar-dflash-gotchas}

`#llamacpp` reports to know about:

| Issue | What happens | Mitigation |
|---|---|---|
| **Draft GGUF identity mismatch** | Sidecar probe fails with `target GGUF model identity differs`; falls back to native MTP / no sidecar | Prefer the **same publisher family** for target + draft (community: **Unsloth** Qwen3.8-27B Q8_0 loaded sidecar; some Bartowski / AtomicChat Q8_0 builds did not). Re-pull fork after identity-matching fixes |
| **DFlash2 `MEMORY_APERTURE_VIOLATION`** | Crash in `gemv_mmvq2_*` / `[dflash-sidecar] illegal memory access`; server may enter target-only then abort | Reboot / clean env, pull latest DFlash sidecar fixes, A/B MTP instead of DFlash2; report host + quant on `#llamacpp` |
| **`--spec-draft-p-min` ≠ 0** | Community: non-zero `p-min` can effectively **disarm MTP** acceptance | Keep `--spec-draft-p-min 0` (or `0.0`) unless you have measured otherwise |
| **MXFP4 lockups** | [`quark75/Qwen3.8-27B-MXFP4-GGUF`](https://huggingface.co/quark75/Qwen3.8-27B-MXFP4-GGUF) is an MXFP4 GGUF made with `llama-quantize` from BF16. `quark75` is the uploader’s name, not AMD Quark and not AWQ. Chat said some MXFP4 runs wedge after long context | Prefer **Q6+** / **Q8** for long sessions; that preference is chat, not the card |
| **MTP + LCP slot reuse** | HTTP **200**, no tokens; `inconsistent sequence positions` / `llama_decode(ctx_dft)` after `find_slot: non-consecutive` | Disable MTP, force a fresh slot, or see [MTP LCP position desync](../troubleshooting/llama-cpp.md#mtp-lcp-position-desync). `--ctx-checkpoints 0` does **not** prevent this |
