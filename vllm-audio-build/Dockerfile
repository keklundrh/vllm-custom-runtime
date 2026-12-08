FROM vllm/vllm-openai:v0.32.0   

# pin to a specific version for production ie. FROM vllm/vllm-openai@sha256:6ee133356d49ed24cee03dd0cda3d3980279a11c107ce3e752c89e76540f41c9  
RUN pip install --no-cache-dir av scipy soundfile soxr "vllm[audio]" && pip cache purge 


