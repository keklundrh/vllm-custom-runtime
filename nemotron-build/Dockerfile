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
FROM vllm/vllm-openai@sha256:91ee972ab751fb7180bc71c175865e36b091686600dca783d52b2511399810b3

# FIPS-enabled build nodes: Ubuntu 24.04's OpenSSL auto-activates its FIPS
# provider whenever the host kernel has fips_enabled=1 (LP #2056593/#2141933).
# This image ships no fips.so, so every SSL context creation dies before any
# network I/O: SSLError(524325, '[CRYPTO] unknown error') — pip, git, curl,
# anything TLS. OPENSSL_FORCE_FIPS_MODE=0 forces the non-FIPS path back on.
ENV OPENSSL_FORCE_FIPS_MODE=0

# Belt-and-suspenders for pip TLS: skip truststore, verify against pip's
# bundled certifi bundle (harmless on non-FIPS nodes).
ENV PIP_USE_DEPRECATED=legacy-certs

# FIPS runtime knob: vLLM's default multimodal hasher (blake3) is not
# FIPS-approved; sha256 keeps that code path dormant.
ENV VLLM_MM_HASHER_ALGORITHM=sha256

# git for the NeMo clone. (soundfile bundles libsndfile in its wheel; the
# old libsndfile1 apt install is only needed for old opencv, not this stack.)
RUN apt-get update && \
    apt-get install -y --no-install-recommends git && \
    rm -rf /var/lib/apt/lists/*

# NeMo Speech (main @ pinned commit) — provides the nemo_speechlm vLLM plugin,
# the CTC timestamp middleware, and MTP speculative decoding support.
# Install order per the model card's environment setup, minus uv.
# opencv: NeMo marks its opencv dep `sys_platform == 'never'` (i.e. never
# installed), but vllm 0.33 requires >=4.13.0 — and 4.13.x-5.0.x wheels bundle
# OpenSSL 1.1.1k-FIPS whose self-test core-dumps the engine on FIPS-enabled
# hosts (opencv/opencv-python#1191). Pin the fixed wheel: 5.1.0.95 carries
# non-FIPS OpenSSL 1.1.1w (opencv/opencv-python#1288); <6 guards future majors.
RUN git clone https://github.com/NVIDIA-NeMo/Speech.git /opt/nemo-speech && \
    cd /opt/nemo-speech && \
    git checkout 1c6881fb35a8ee773dc7864460873b3ae83aa5be && \
    pip install --no-cache-dir ".[asr,vllm]" && \
    pip install --no-cache-dir --no-deps -e . && \
    pip install --no-cache-dir av==19.0.2 \
        "opencv-python-headless>=5.1.0.95,<6" && \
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


# Smoke test: plugin importable, middleware module present, vllm 0.33, opencv
# pin held (import cv2 = the FIPS selftest trigger — fails the build early if
# a bad wheel ever slips back in).
RUN /usr/bin/python3 -c "import cv2, importlib.metadata as im; ocv = im.version('opencv-python-headless'); assert '5.1.0.95' <= ocv < '6', ocv; import vllm; assert vllm.__version__=='0.33.0', vllm.__version__; import nemo.collections.speechlm2.vllm.salm; from nemo.collections.speechlm2.vllm.salm.ctc_serving import ctc_timestamp_middleware; print('nemotron runtime image OK: vllm', vllm.__version__, '| opencv', ocv)"
