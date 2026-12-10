# Downloader stage runs Debian python:3.12-slim — its OpenSSL has no
# host-FIPS auto-detection, so no override is needed here. The ENV below is
# belt-and-suspenders in case the base ever moves to an Ubuntu image.
FROM python:3.12-slim AS downloader
ENV PIP_USE_DEPRECATED=legacy-certs

# FIPS build nodes: skip pip truststore SSLContext
RUN pip install --no-cache-dir "huggingface_hub[cli]"
RUN hf download Qwen/Qwen3-ASR-1.7B --local-dir /models 

# Expose only what's necessary 
FROM registry.access.redhat.com/ubi8/ubi-micro:latest 
COPY --from=downloader --chown=0:0 /models /models 
RUN chmod -R a=rX /models

# folder must be readable by any randomly assigned user level id
USER 65534

# user id of nobody, this is unprivileged user
