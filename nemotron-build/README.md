# Nemotron-3.5-Transcribe-30B-A4B serving stack (untested — see caveats)

Builds on the working qwen3-asr pattern, adding the NeMo Speech plugin layer.

## Design decision (verified from source, 2026-12-03)
The card's serve command needs `salm/ctc_serving.py` (CTC timestamp
middleware) and `salm/mtp.py` (MTP speculative decoding) — both are
**main-only** in NVIDIA-NeMo/Speech (v3.0.0 predates them; verified via
GitHub raw 404s). NeMo main's lockfile pins `vllm==0.33.0`, so the base
image must be vLLM 0.33.0 (`vllm/vllm-openai:v0.33.0`, official, on Docker
Hub) — NOT 0.32. vLLM 0.33.0 is also on PyPI with torch==2.14.0.

## Files
- `Dockerfile` — runtime: vllm-openai@sha256:91ee972a… (v0.33.0, amd64 digest)
  + NeMo Speech main @ commit
  `1c6881fb35a8ee773dc7864460873b3ae83aa5be` (2026-12-03) + FIPS fixes:
  `OPENSSL_FORCE_FIPS_MODE=0` (the critical one for on-cluster builds),
  `PIP_USE_DEPRECATED=legacy-certs`, `VLLM_MM_HASHER_ALGORITHM=sha256`,
  `opencv-python-headless>=5.1.0.95,<6` (see main README FIPS section —
  4.13.x–5.0.x wheels core-dump on FIPS hosts)
- `Dockerfile.modelcar` — ~68 GB BF16 weights (FP8 variant for L40S: swap the hf download)
- `servingruntime-nemotron-transcribe.yaml` — card-specified flags
  (ReplaySSM, MTP8, CTC middleware, hour-long audio env), image ref
  `vllm-033-nemotron:v0.33.0`

## Build & deploy
oc new-build --binary --strategy=docker --name=vllm-033-nemotron \
  --to=image-registry.openshift-image-registry.svc:5000/asr-build/vllm-033-nemotron:v0.33.0 \
  -n asr-build
# start-build: put Dockerfile in its own dir (or set dockerfilePath — see
# main README failure #1)
oc start-build vllm-033-nemotron -n asr-build --from-dir=. --follow
# (root Dockerfile is the runtime; the modelcar/ subdir is excluded from this
#  context only because --from-dir streams everything — if that bothers you,
#  move the runtime Dockerfile into a runtime/ subdir like the qwen layout)

# modelcar (own dir, own Dockerfile — same pattern as the working qwen build):
oc new-build --binary --strategy=docker --name=nemotron-modelcar \
  --to=image-registry.openshift-image-registry.svc:5000/asr-build/nemotron-transcribe:v1 \
  -n asr-build
oc start-build nemotron-modelcar -n asr-build --from-dir=modelcar --follow

oc apply -f servingruntime-nemotron-transcribe.yaml -n audio-models
# then an InferenceService per the qwen3-asr pattern, runtime:
#   vllm-033-nemotron-transcribe

## Untested caveats (source review only, NOT a build)
1. The `.["asr","vllm"]` extra install pulls NeMo's full ASR dep tree
   (lhotse, librosa, kaldialign, einops…) — pip resolver conflicts with
   vllm 0.33's pins are the likeliest BUILD-time failure. Mitigation: the
   model card's `uv sync --locked` inside a venv.
2. `--mamba-backend flashinfer` + Mamba ReplaySSM kernels — flashinfer is
   in the base (it imported during the qwen crashes), but Mamba-specific
   kernels are untested.
3. The Dockerfile smoke test asserts vllm==0.33.0 and the middleware import.
   If the NeMo install downgrades vllm (pip resolver), the assert catches it
   at build time — that's deliberate.
4. GPU: BF16 needs H100/H200/A100-80GB (~68 GB weights). The L4 in this
   cluster CANNOT run it. FP8 (~34 GB) runs on L40S — swap the hf download
   in Dockerfile.modelcar.
5. `pip install -e .` for the plugin: editable installs in images are
   acceptable but a normal install would be more robust; kept editable to
   mirror the card exactly.
6. FIPS: the Dockerfile carries the same FIPS fixes as the qwen runtime.
   `OPENSSL_FORCE_FIPS_MODE=0` is the one that actually unblocks on-cluster
   builds on FIPS nodes (Ubuntu 24.04 base OpenSSL auto-FIPS — main README
   FIPS section / LP #2141933); `legacy-certs` is belt-and-suspenders, the
   opencv `>=5.1.0.95,<6` pin + `VLLM_MM_HASHER_ALGORITHM=sha256` cover the
   serve-time selftest crash. NOT build-verified — the `[asr,vllm]` NeMo
   dep tree may resolve different transitive versions than the qwen stack
   did; the smoke test's `import cv2` + opencv assert is the tripwire.
   The modelcar's downloader stage runs Debian `python:3.12-slim`, whose
   OpenSSL has no host-FIPS auto-detection — no override needed there.
