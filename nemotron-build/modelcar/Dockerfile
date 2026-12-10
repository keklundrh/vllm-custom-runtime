# Modelcar: Nemotron-3.5-Transcribe-30B-A4B (BF16, ~68 GB weights)
# NOTE: serves ONLY on H100/H200/A100-80GB-class GPUs. FP8 checkpoint
# (NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8, ~34 GB) for L40S — swap the
# hf download below if targeting L40S.
# Downloader stage runs Debian python:3.12-slim — its OpenSSL has no
# host-FIPS auto-detection, so no override is needed here. The ENV below is
# belt-and-suspenders in case the base ever moves to an Ubuntu image.
FROM python:3.12-slim AS downloader
ENV PIP_USE_DEPRECATED=legacy-certs
RUN pip install --no-cache-dir "huggingface_hub[cli]"
RUN hf download nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B --local-dir /models

FROM registry.access.redhat.com/ubi9/ubi-micro:latest
COPY --from=downloader --chown=0:0 /models /models
RUN chmod -R a=rX /models
# NOTE: no USER 65534 line — a numeric USER without a passwd entry fails
# CRI-O container init ("no matching entries in passwd file"), observed live.
