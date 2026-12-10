FROM vllm/vllm-openai@sha256:6ee133356d49ed24cee03dd0cda3d3980279a11c107ce3e752c89e76540f41c9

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

# vllm[audio] = av, scipy, soundfile, soxr. soundfile ships its own libsndfile
# in the wheel; av ships its own ffmpeg — no apt packages needed.
#
# opencv-python-headless: vllm 0.32 requires >=4.13.0, but 4.13.x-5.0.x wheels
# bundle OpenSSL 1.1.1k-FIPS whose self-test core-dumps the engine on
# FIPS-enabled hosts (opencv/opencv-python#1191). 5.1.0.95 carries the fix
# (opencv/opencv-python#1288: non-FIPS OpenSSL 1.1.1w); <6 guards against
# an untested future major.
RUN pip install --no-cache-dir \
        "av" "scipy" "soundfile" "soxr" \
        "vllm[audio]" \
        "opencv-python-headless>=5.1.0.95,<6" && \
    pip cache purge

# Smoke test: fails the build (not the serving pod) if the pin or deps regress.
RUN python3 -c "import vllm, cv2, av, scipy, soundfile, soxr, importlib.metadata as im; assert vllm.__version__ == '0.32.0', vllm.__version__; ocv = im.version('opencv-python-headless'); assert '5.1.0.95' <= ocv < '6', ocv; print('vllm-032-audio image OK: vllm', vllm.__version__, '| opencv', ocv)"

