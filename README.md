# vLLM "swap" - running a custom vllm alongside supported vllm versions

This is not how to canary deploy vLLM alongside supported vLLM. This is simply a custom runtime of newer vLLM versions alongside Red Hat supported vLLM shipped with the product. 


## Context 

There are 3 ways to get a new version of vLLM on an RHAI cluster: 
- Upgrade OpenShift AI or Red Hat AI Enterprise to a newer version 
- Red Hat AI Inference Server *fast builds*
- Custom Serving Runtime 

> We will look at Red Hat AI Inference Server fast builds and Custom Serving Runtimes 


## Potential options 

### RHAII fast builds 

These are Red Hat built versions of vLLM found in the [registry.redhat.io/rhaii-early-access](https://registry.redhat.io/rhaii-early-access) container registry. 

> **tl;dr** - keep RHAI 3.5 but update vLLM components to supported versions in 3.6

Summary: 
- [3.6 early access notes](https://docs.redhat.com/en/documentation/red_hat_ai_inference/3.5/html/3.6_early_access_release_notes/index)
- uses vLLM version 0.28.0 which is insufficient for the current ask 
- No current RHAII build supports vLLM v0.32+

How this *might* work for you in the future: 
- Assuming models continue to *only* require v0.32, Red Hat fast build releases will catch up
- So, at that time, move from custom runtime, to a fast build of 0.32 (no guarantee, might be 3.7)
- Watch the release documentation for the version you need
  - Personally, I'd set up an agent to regularly check on what's supported 
  - [Red Hat Documentation MCP Server](https://docs.redhat.com/en/documentation/mcp_server_for_red_hat_documentation/current)


### Custom Serving Runtime 

This option uses upstream vLLM, since Red Hat only supports up to v0.28 at this time (December 2026), to create a custom serving runtime. 

The following steps worked as of December 2026: 

1. confirm the following are in a `managed` state using the following command:

```bash 
oc edit datasciencecluster default-dsc
```

It should return (only relevant content included): 

```yaml
spec:
  components:
    dashboard:
      managementState: Managed
    workbenches:
      managementState: Managed
    kserve:
      managementState: Managed              
```

2. Enable GPU support, if not already using Node Feature Discovery and NVIDIA GPU operators 

 Verify before proceeding: 

```bash 
oc get nodes -o json | jq '.items[].status.allocatable | select(."nvidia.com/gpu")'
# each GPU worker must show "nvidia.com/gpu": "1"                                
```     

3. Make sure “Enable model serving” is on in Dashboard > Settings > Cluster settings > General settings

> **NOTE:**  This cluster is limited on GPU capacity. Demo below uses a small model on small GPU. 

Next we will build 2 container images, one for the Serving Runtime and another for the modelcar holding the model weights. 

**The Custom Serving Runtime** 

Let's build the custom runtime using vllm 0.32. The folder [./vllm-audio-build](./vllm-audio-build) has:
- [./vllm-audio-build/Dockerfile](./vllm-audio-build/Dockerfile) - the Custom Serving Runtime 
- [./vllm-audio-build/modelcar/Dockerfile](./vllm-audio-build/modelcar/Dockerfile) - a separate folder for the model and the Dockerfile to set it up 

You will see we are going to use a Qwen model since it's smaller and I only have a L4 available today. Nemotron models will follow the same process but must include the dependencies listed in the hugging face model catalog page. From there, you will need to add runtime dependencies to the Custom Serving Runtime container file. I will find and populate this with a good example. 

The [./vllm-audio-build/Dockerfile](./vllm-audio-build/Dockerfile) is minimal: 

```docker
FROM vllm/vllm-openai@sha256:6ee133356d49ed24cee03dd0cda3d3980279a11c107ce3e752c89e76540f41c9

# pin to a specific version for production ie. FROM vllm/vllm-openai@sha256:6ee133356d49ed24cee03dd0cda3d3980279a11c107ce3e752c89e76540f41c9

# FIPS build nodes: REQUIRED — see "FIPS-enabled clusters" below. Ubuntu
# 24.04's OpenSSL auto-activates FIPS mode on FIPS hosts and every SSL
# context creation then fails with SSLError(524325, '[CRYPTO] unknown error').
ENV OPENSSL_FORCE_FIPS_MODE=0
# pip: use its bundled certifi store instead of truststore (harmless elsewhere)
ENV PIP_USE_DEPRECATED=legacy-certs
# FIPS runtime knob: blake3 (vLLM's default multimodal hasher) is not FIPS-approved
ENV VLLM_MM_HASHER_ALGORITHM=sha256

RUN pip install --no-cache-dir \
        av scipy soundfile soxr "vllm[audio]" \
        "opencv-python-headless>=5.1.0.95,<6" && \
    pip cache purge

```

> NOTE: the pinned `vllm/vllm-openai` 0.32.0 image contains all the GPU support we need. 


**Next, build the Custom Serving Runtime Container** 

You have options here: 
- build locally, push to cluster 
- build on cluster, use OpenShift registry


We're going to build on OpenShift. Log into your cluster using `oc`, then create the two namespaces this walkthrough uses (skip any that already exist): 

```bash 
oc new-project asr-build     # BuildConfigs and transient build pods 
oc new-project audio-models  # ServingRuntime and InferenceService from the steps below 
```

The models deploy into `audio-models`, but the images live in the `asr-build` registry — grant the deploying namespace's service account pull access now, before the first deploy:

```bash 
oc policy add-role-to-user system:image-puller system:serviceaccount:audio-models:default -n asr-build
```

> Without this grant, the model's init container fails with `Init:ErrImagePull "authentication required"` (see failure #2 in the runbook below). If you deploy from a different namespace, substitute it in both places. 

```bash
oc new-build --binary --strategy=docker --name=vllm-032-audio --to=image-registry.openshift-image-registry.svc:5000/asr-build/vllm-032-audio:v0.32.0 -n asr-build
```

> NOTE: I am calling this runtime "vllm-032-audio" and pushing it to the local registry in my asr-build namespace. I like to keep my builds in a separate namespace since I generate transient pods. You could call this `model-builds` to be more generic. 

Now, start the build: 

```bash 
oc start-build vllm-032-audio -n asr-build --from-dir=./vllm-audio-build --follow   
```

You can follow here, or in the build pod that spun up in your asr-build namespace. 


**Follow the same process for the modelcar image** 

```bash 
oc new-build --binary --strategy=docker --name=qwen3-asr-modelcar --to=image-registry.openshift-image-registry.svc:5000/asr-build/qwen3-asr-1-7b:v1 -n asr-build

oc start-build qwen3-asr-modelcar -n asr-build --from-dir=./vllm-audio-build/modelcar --follow

```

This will download the model weights straight to your cluster and containerize them for use in the next step. 

## FIPS-enabled clusters

Two separate FIPS problems hit builds and serving on FIPS-enabled nodes. Both
Dockerfiles in this repo carry the fixes; build and serve work on FIPS hosts
and locally.

**1. On-cluster builds fail at `pip install` with
`SSLError(524325, '[CRYPTO] unknown error (_ssl.c:3026)')`** — the whole
build dies with `error: build error: ... while running runtime`.

Root cause: the vllm-openai images are Ubuntu 24.04-based, and Ubuntu's
OpenSSL 3.0.13-0ubuntu2+ auto-detects the host kernel's FIPS mode
(`/proc/sys/crypto/fips_enabled`, which is visible inside every container) and
tries to activate the FIPS provider (LP #2056593). Container images don't ship
the `fips.so` module, so *every* SSL context creation fails before any network
I/O — pip, git, curl, anything TLS (LP #2141933). The error decodes as
`common libcrypto routines:provider_init:reason(524325)`, reason 524325 in the
CRYPTO lib; Python's ssl module prints it as `[CRYPTO] unknown error` because
that reason code is not in its error-name tables.

Why `PIP_USE_DEPRECATED=legacy-certs` alone does NOT fix it: that knob changes
which CA store pip uses (certifi bundle vs system truststore). The failure is
one layer below, in OpenSSL provider init at `SSLContext` construction —
before pip ever picks a CA source. Both Dockerfiles therefore set

```docker
ENV OPENSSL_FORCE_FIPS_MODE=0
```

Ubuntu's patched OpenSSL honors this env var (via `secure_getenv`) and skips
the kernel-FIPS auto-activation; `legacy-certs` is kept as a harmless
extra. The runtime images also pin the FIPS-safe
`opencv-python-headless>=5.1.0.95`: the 4.13.x–5.0.x wheels bundle an OpenSSL
1.1.1k-FIPS build whose self-test core-dumps the engine on FIPS nodes at
startup (opencv/opencv-python#1191, fixed upstream in #1288 / 5.1.0.95), and
set `VLLM_MM_HASHER_ALGORITHM=sha256` (the default blake3 is not
FIPS-approved).

One residual risk for on-cluster modelcar builds: the downloader stage's
`hf download` fetches over TLS with the system OpenSSL. That stage uses
Debian `python:3.12-slim`, whose OpenSSL has no host-FIPS auto-detection, so
it is unaffected; if the base ever moves to Ubuntu, add the same
`OPENSSL_FORCE_FIPS_MODE=0` there.


### Build locally, push to the cluster registry

The internal registry address (`image-registry.openshift-image-registry.svc:5000`)
is cluster-internal DNS — a local `docker login` against it fails. Get the
external route and log in there instead:

```bash
oc get route -n openshift-image-registry   # note the default-route HOST/PORT
REG=<that-host:port>

# get a token valid for the registry
oc whoami -t
docker login $REG -u $(oc whoami) -p $(oc whoami -t)
```

Build for the cluster's architecture (this repo's images target amd64 GPUs;
on an Apple-Silicon Mac the platform flag is mandatory, otherwise Docker
builds an arm64 image the cluster cannot run):

```bash
docker build --platform linux/amd64 -t $REG/asr-build/vllm-032-audio:v0.32.0-fips ./vllm-audio-build
docker push $REG/asr-build/vllm-032-audio:v0.32.0-fips

docker build --platform linux/amd64 -t $REG/asr-build/qwen3-asr-1-7b:v1 ./vllm-audio-build/modelcar
docker push $REG/asr-build/qwen3-asr-1-7b:v1
```

If the registry route is TLS-terminating with a self-signed cert, add the
cluster CA to the local trust store or use `--tls-verify=false` for the push
(trial clusters only). Point the ServingRuntime's `spec.containers[].image`
at the same `$REG/asr-build/...` reference.


## Add Custom Serving Runtime to OpenShift AI 

In the OpenShift AI dashboard UI (there's a programmatic way to do this too), go to: `Settings` > `Model resources and operations` > `Serving runtimes` > Click the `Add serving runtimes` button


In the form, you'll select `REST` from the "Select the API protocol this runtime supports" and `Generative AI model` from the "Select the model types this runtime supports" dropdown. 

Next, copy the contents of [./servingruntime-vllm-032-audio.yaml](./servingruntime-vllm-032-audio.yaml) or simply upload the file. This file points OpenShift AI to the Custom Serving Runtime you built in the last step. 

> NOTE: this yaml file includes specific references to `/tmp`, this could be another folder with write permissions. By default, the model tries to write to a hidden folder in a home directory. This will vary by intended model and can be updated. Specifically, I am referring to: `spec.containers.env` values.  

## Deploy the model 

Next, deploy the model. Go to the project namespace where you want to deploy models. Typically, I serve my own custom models that **will only be used for a specific project** in that project's namespace. For broader consumption, I keep a models-as-a-service namespace and host models from there. 

Go to `Projects` > select your project > `Deployments` > `Deploy model` > follow instructions, make appropriate selections. In this case: 
- Click OCI since we built the model in cluster (oci://image-registry.openshift-image-registry.svc:5000/asr-build/qwen3-asr-1-7b:v1)
- Give it a name / display name 
- Model type: Generative AI 
- Deployment method - inference 
- GPU-profile (or appropriate hardware profile set up by an admin)
- Serving runtime template, select the custom build you just created 


Can also apply `oc apply -f` the `servingruntime-vllm-032-audio.yaml` and `inferenceservice-qwen3-asr-1-7b.yaml` (or applicable file) to do this programmatically. 


## Building your own in the future

Copy and modify the previous steps to add new custom runtimes and models in the future. I keep a repo and think you should too. You can automate, use webhooks and make changes from the command line easily. 


## Additional AI notes: 

### Files
- `vllm-audio-build/Dockerfile` — vLLM 0.32 + audio libs (av/scipy/soundfile/soxr)
- `vllm-audio-build/modelcar/Dockerfile` — multi-stage: downloads Qwen3-ASR-1.7B from HF, ships weights only
- `servingruntime-vllm-032-audio.yaml` — ServingRuntime (in `audio-models` ns)
- `inferenceservice-qwen3-asr-1-7b.yaml` — the deployment (in `audio-models` ns)
- `nemotron-build/` — untested Nemotron-3.5-Transcribe stack (vLLM 0.33.0 + NeMo Speech main); see its README for caveats

### Endpoint
HTTP (no TLS, trial only): http://qwen3-asr-audio-models.apps.ocp.t8mcj.sandbox3194.opentlc.com
Model name: "qwen3-asr-1-7b" (from --served-model-name={{.Name}} → deployment name)

curl -s http://qwen3-asr-audio-models.apps.ocp.t8mcj.sandbox3194.opentlc.com/v1/chat/completions \
  -H "Content-Type: application/json" -d '{
  "model": "qwen3-asr-1-7b",
  "messages": [{"role":"user","content":[
    {"type":"audio_url","audio_url":{"url":"https://example.com/audio.wav"}}]}]}'

### File portability note
The two YAML files are stripped of all cluster metadata (resourceVersion, uid,
creationTimestamp, managedFields, last-applied) — they apply as CREATE on a
fresh cluster and as UPDATE on this one (verified both ways via server dry-run).
If `oc apply` ever hits "the object has been modified", that's a concurrent
controller write — just re-run the apply; it's not a missing-field error.

### Rebuild / redeploy
oc start-build vllm-032-audio -n asr-build --from-dir=vllm-audio-build --follow
oc start-build qwen3-asr-modelcar -n asr-build --from-dir=vllm-audio-build/modelcar --follow
oc apply -f servingruntime-vllm-032-audio.yaml -n audio-models
oc apply -f inferenceservice-qwen3-asr-1-7b.yaml -n audio-models

### What the model card documents vs. what OpenShift requires

The Hugging Face model card (https://huggingface.co/Qwen/Qwen3-ASR-1.7B) documents a minimal serving setup: install vLLM with its audio extras (`pip install "vllm[audio]"`), then `vllm serve Qwen/Qwen3-ASR-1.7B` — optionally via the `qwen-asr-serve` wrapper with tuning like `--gpu-memory-utilization 0.8`. That is the card's entire serving recipe: no plugin stack, no model-specific env vars, no GPU-class requirement. It assumes a developer workstation where the invoking user's home directory is writable, so every cache path (`~/.cache/huggingface`, flashinfer's `~/.cache/flashinfer`, torch compile caches) is implicit and never mentioned. Our runtime preserves the recipe's one real dependency — the vLLM audio extras, installed as the four packages `av scipy soundfile soxr` — and adds the first genuine environment difference: OpenShift.

OpenShift executes every pod under a random non-root UID with no `/etc/passwd` entry (restricted-v2 SCC), so Python's `~` resolves to `/` and any library writing `~/.cache/...` crashes with `PermissionError: /.cache` — the crash-loop in failure #4 below. The ServingRuntime's `env` block redirects every such path to `/tmp` (writable emptyDir): `HF_HOME`, `TORCHINDUCTOR_CACHE_DIR`, `XDG_CACHE_HOME`, `FLASHINFER_WORKSPACE_DIR`/`_BASE`, and `HOME=/tmp` as the catch-all. Nothing in the model card, vLLM docs, or flashinfer docs mentions this: the flashinfer variable name is only discoverable in its source (`flashinfer/jit/env.py`), and the OpenShift random-UID behavior is documented in OpenShift's container-security docs without connecting it to ML framework cache paths. These three ecosystems (HF/model cards, ML framework conventions, OpenShift SCCs) intersect only in practice — which is why this file documents the intersection rather than linking to it.

Practical rule for any future model on this runtime: the model card almost never carries OpenShift-relevant content — take the `vllm serve` invocation and any model-specific env vars it *does* list, keep the four audio packages and the six cache-path env vars from the ServingRuntime YAML unchanged, and if a new pod crash shows a `PermissionError` on any other path, add one more env override pointing it at `/tmp` — the pattern generalizes.

### Failure → fix runbook (Troubleshooting OpenShift errors & messages)
1. Build fails "open /tmp/build/inputs/Dockerfile: no such file"
   → file must be named `Dockerfile` (not `Containerfile.runtime`), or set
     `spec.strategy.dockerStrategy.dockerfilePath` on the BuildConfig.
2. Pod Init:ErrImagePull "authentication required" (internal registry)
   → cross-ns grant: `oc policy add-role-to-user system:image-puller
     system:serviceaccount:<deploy-ns>:default -n asr-build`
   → also: wizard-created data-connection secret attached as imagePullSecrets
     breaks auth — remove `spec.predictor.imagePullSecrets` from the isvc.
     (The checked-in `inferenceservice-qwen3-asr-1-7b.yaml` still carries the
     `qwen3-asr-1-7b` imagePullSecrets entry; that one works because the
     secret exists in `audio-models` — only strip it if pulling fails.)
3. Pod Pending "Insufficient nvidia.com/gpu"
   → single L4; scale the other model to 0 (oc scale deploy <other>-predictor
     --replicas=0). Note: `oc scale isvc` 404s on this KServe build (no /scale
     subresource) — scale the Deployment, not the isvc.
4. Crash-loop exit 1 "PermissionError: /.cache" (random non-root UID)
   → env on the ServingRuntime:
     HF_HOME=/tmp/hf_home
     TORCHINDUCTOR_CACHE_DIR=/tmp/inductor
     XDG_CACHE_HOME=/tmp/xdg-cache
     FLASHINFER_WORKSPACE_DIR=/tmp/flashinfer   ← flashinfer's own var; neither _DIR nor _BASE alone is enough — set both
     FLASHINFER_WORKSPACE_BASE=/tmp/flashinfer
     HOME=/tmp                                  ← catches every other ~/ path
   → Apply via full-file `oc apply` — NEVER `oc patch` on spec.containers
     (ServingRuntime CRD has no merge key; a patch replaces the whole array,
     dropping image/command/resources).
5. External URL returns OpenShift "not accessible" HTML
   → no Route exists (RawDeployment doesn't auto-create one):
     `oc expose svc/<isvc>-predictor -n <ns> --name=<name> --port=8080`
6. On-cluster build dies at pip install:
   "Could not fetch URL https://pypi.org/simple/...:
    SSLError(524325, '[CRYPTO] unknown error (_ssl.c:3026)')"
   → FIPS-enabled build node + Ubuntu 24.04 base image: Ubuntu OpenSSL
     auto-activates its FIPS provider on kernel fips_enabled=1 but the image
     ships no fips.so — every SSL context creation fails pre-network
     (LP #2141933; details in the FIPS section above).
   → fix: `ENV OPENSSL_FORCE_FIPS_MODE=0` in the Dockerfile (already set
     here). `PIP_USE_DEPRECATED=legacy-certs` does NOT fix it — the failure
     is in OpenSSL provider init, not pip's CA path.
   → affects ANY TLS tool in the build (pip, git, curl), and the same env
     var applies at serve time.

### Known quirks
- The deploy wizard creates: (a) an empty Opaque secret named after the
  deployment (harmless but collides on retry — delete between attempts),
  (b) a per-deployment ServingRuntime copy that does NOT track edits to your
  source runtime. CLI-apply of these YAMLs sidesteps both.
- vLLM 0.32 registers /v1/audio/transcriptions for this model — both the
  chat-completions (audio_url) and transcription APIs work.
