# 1. Start from the official Red Hat Universal Base Image 9
FROM registry.access.redhat.com/ubi9/ubi:latest

# 2. Add the official NVIDIA CUDA RHEL 9 repository and install CUDA 13.0 libraries
RUN dnf config-manager --add-repo https://developer.download.nvidia.com/compute/cuda/repos/rhel9/x86_64/cuda-rhel9.repo && \
    dnf install -y \
        cuda-cudart-13-0 \
        cuda-nvcc-13-0 \
        cuda-nvrtc-13-0 \
        libcublas-13-0 \
        libcufft-13-0 \
        libcurand-13-0 \
        libcusolver-13-0 \
        libcusparse-13-0 \
        cuda-cupti-13-0 && \
    dnf clean all

# Configure CUDA 13 environment paths
ENV CUDA_HOME=/usr/local/cuda-13.0
ENV PATH="${CUDA_HOME}/bin:${PATH}"
ENV LD_LIBRARY_PATH="${CUDA_HOME}/lib64:${LD_LIBRARY_PATH}"

# 3. Install OS-packaged Python 3.12 and compilers (linked to Red Hat's FIPS OpenSSL)
RUN dnf install -y \
        python3.12 \
        python3.12-pip \
        python3.12-devel \
        gcc \
        gcc-c++ \
        git && \
    dnf clean all

# 4. Create and activate a clean virtual environment using system Python
ENV VIRTUAL_ENV=/opt/venv
RUN python3.12 -m venv $VIRTUAL_ENV
ENV PATH="$VIRTUAL_ENV/bin:$PATH"

# 5. Install vLLM 0.32.0 with CUDA 12.9 wheels (do NOT upgrade pip)
RUN pip install --no-cache-dir \
        -i https://pypi.org/simple \
        --extra-index-url https://download.pytorch.org/whl/cu130 \
        "nvidia-cusolver @ https://files.pythonhosted.org/packages/5f/67/cba3777620cdacb99102da4042883709c41c709f4b6323c10781a9c3aa34/nvidia_cusolver-12.0.4.66-py3-none-manylinux_2_27_x86_64.whl#sha256=0a759da5dea5c0ea10fd307de75cdeb59e7ea4fcb8add0924859b944babf1112" \
        "torch==2.13.0+cu130" \
        "torchvision==0.28.0+cu130" \
        "torchaudio==2.11.0+cu130" \
        "vllm[audio]==0.32.0" \
		av \ 
		scipy \ 
		soundfile \ 
		soxr

# 6. Pre-download FlashInfer kernels during build (avoids runtime network calls)
# Confirm this layer contains the intended vLLM and CUDA builds
RUN python -c "from importlib.metadata import version; import torch; print('vLLM:', version('vllm'), 'PyTorch:', torch.__version__, 'CUDA:', torch.version.cuda); assert version('vllm') == '0.32.0'; assert torch.version.cuda == '13.0'"

# Preinstall the FlashInfer kernels without starting vLLM's CLI
# RUN flashinfer download-kernels
# RUN vllm download-kernels
RUN set -eu; \
    wheel=flashinfer_cubin-0.7.0.post1-py3-none-any.whl; \
    mkdir -p /var/tmp/pip-build; \
    curl --fail --location --retry 3 \
        --output "/var/tmp/pip-build/$wheel" \
        "https://github.com/flashinfer-ai/flashinfer/releases/download/v0.7.0.post1/$wheel"; \
    TMPDIR=/var/tmp/pip-build python -m pip install \
        --no-cache-dir --no-deps "/var/tmp/pip-build/$wheel"; \
    rm "/var/tmp/pip-build/$wheel"

RUN TMPDIR=/var/tmp/pip-build python -m pip install --no-cache-dir \
    --index-url https://flashinfer.ai/whl/cu130 \
    'flashinfer-jit-cache==0.7.0.post1+cu130'

# 7. Verify vLLM 0.32.0 is installed and passes FIPS import checks
ENV VLLM_MM_HASHER_ALGORITHM=sha256
RUN which vllm && python3 -c "import vllm; assert vllm.__version__ == '0.32.0', vllm.__version__; print('Verified vLLM:', vllm.__version__)"

EXPOSE 8000
ENTRYPOINT ["vllm", "serve"]

