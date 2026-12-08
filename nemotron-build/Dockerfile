# Nemotron-3.5-Transcribe-30B-A4B serving image
# vLLM 0.33.0 + NeMo Speech main @ pinned commit (VLLM_PLUGINS=nemo_speechlm)
#
# Why NOT vLLM 0.32 + NeMo v3.0.0: the model card's serve command requires
# nemo.collections.speechlm2.vllm.salm.ctc_serving (the CTC timestamp
# middleware) and mtp.py (MTP speculative decoding) — both exist only on
# NeMo Speech main; v3.0.0 predates them. NeMo main's lockfile pins
# vllm==0.33.0, so the base must be 0.33 to match (0.33.0 IS on PyPI).
#
# Pin: NeMo Speech main @ 1c6881fb35a8ee773dc7864460873b3ae83aa5be (2026-12-03)
# Re-pin when re-building: https://api.github.com/repos/NVIDIA-NeMo/Speech/commits/main
FROM vllm/vllm-openai:v0.33.0

# git for the NeMo clone; libsndfile1 for soundfile's C backend
RUN apt-get update && \
    apt-get install -y --no-install-recommends git libsndfile1 && \
    rm -rf /var/lib/apt/lists/*

# NeMo Speech (main @ pinned commit) — provides the nemo_speechlm vLLM plugin,
# the CTC timestamp middleware, and MTP speculative decoding support.
# Install order per the model card's environment setup, minus uv:
RUN git clone https://github.com/NVIDIA-NeMo/Speech.git /opt/nemo-speech && \
    cd /opt/nemo-speech && \
    git checkout 1c6881fb35a8ee773dc7864460873b3ae83aa5be && \
    pip install --no-cache-dir ".[asr,vllm]" && \
    pip install --no-cache-dir --no-deps -e . && \
    pip install --no-cache-dir av==19.0.2 opencv-python-headless==5.0.0.93 && \
    pip cache purge

# Cache/workspace redirects — REQUIRED on OpenShift (random non-root UID:
# '~' resolves to '/', so any ~/.cache write crashes the engine core)
ENV HOME=/tmp \
    HF_HOME=/tmp/hf_home \
    TORCHINDUCTOR_CACHE_DIR=/tmp/inductor \
    XDG_CACHE_HOME=/tmp/xdg-cache \
    FLASHINFER_WORKSPACE_DIR=/tmp/flashinfer \
    FLASHINFER_WORKSPACE_BASE=/tmp/flashinfer \
    VLLM_PLUGINS=nemo_speechlm

# Smoke test: plugin importable, middleware module present, vllm version 0.33
RUN /usr/bin/python3 -c "
import vllm
assert vllm.__version__=='0.33.0', vllm.__version__
import nemo.collections.speechlm2.vllm.salm
from nemo.collections.speechlm2.vllm.salm.ctc_serving import ctc_timestamp_middleware
print('nemotron runtime image OK: vllm', vllm.__version__)"
