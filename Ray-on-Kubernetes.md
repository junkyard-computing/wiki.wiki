# Ray on Kubernetes

Running distributed ML inference on the junkyard cluster using [KubeRay](https://docs.ray.io/en/latest/cluster/kubernetes/getting-started.html) and [Ray Serve](https://docs.ray.io/en/latest/serve/index.html).

**Prerequisite:** A running Kubernetes cluster with Helm installed. See [Setting up Kubernetes](Setting-up-Kubernetes).

---

## Install KubeRay Operator

```bash
helm repo add kuberay https://ray-project.github.io/kuberay-helm/
helm repo update

# Install CRDs and KubeRay operator
helm install kuberay-operator kuberay/kuberay-operator --version 1.3.0

# Confirm the operator is running
kubectl get pods
# NAME                                READY   STATUS    RESTARTS   AGE
# kuberay-operator-7fbdbf8c89-pt8bk   1/1     Running   0          27s
```

> If the liveness probe fails with `no route to host`, set the probe to localhost:
> ```bash
> helm upgrade --install kuberay-operator kuberay/kuberay-operator \
>   --version 1.3.0 \
>   --set livenessProbe.httpGet.host=localhost \
>   --set readinessProbe.httpGet.host=localhost
> ```

---

## Start a RayService

The phones are ARM64, so use the `aarch64` image variant:

```bash
wget https://raw.githubusercontent.com/ray-project/kuberay/v1.3.0/ray-operator/config/samples/ray-service.sample.yaml
vi ray-service.sample.yaml
# Replace both instances of:  rayproject/ray:2.41.0
# With:                        rayproject/ray:2.41.0-py39-aarch64
kubectl apply -f ray-service.sample.yaml
```

Verify the cluster is ready:

```bash
kubectl get rayclusters
# NAME                                 DESIRED WORKERS   AVAILABLE WORKERS   CPUS    MEMORY   GPUS   STATUS   AGE
# rayservice-sample-raycluster-hw7xw   1                 1                   2500m   4Gi      0      ready    7m13s
```

---

## Hello World Test

```bash
# Start a curl pod
kubectl run curl --image=curlimages/curl-base:latest --command -- tail -f /dev/null

# Test the calculator app
kubectl exec curl -- curl -sS -X POST -H 'Content-Type: application/json' \
  rayservice-sample-serve-svc:8000/calc/ -d '["MUL", 3]'
# Expected: 15 pizzas please!

# Test the fruit stand app
kubectl exec curl -- curl -sS -X POST -H 'Content-Type: application/json' \
  rayservice-sample-serve-svc:8000/fruit/ -d '["MANGO", 2]'
# Expected: 6
```

---

## Text ML Example

This uses a French translation model as a proof-of-concept for ML inference.

Clean up the previous RayService first:

```bash
kubectl delete rayservice rayservice-sample
```

Download the YAML and apply the ARM64 image fix and health probe workaround:

```bash
wget https://raw.githubusercontent.com/ray-project/kuberay/1283a62269c09aeff38b54db4400786512c46210/ray-operator/config/samples/ray-service.text-ml.yaml
```

Replace `image: rayproject/ray:2.41.0` with `image: rayproject/ray:2.41.0-py39-aarch64` in both places.

Add a `readinessProbe` under `workerGroupSpecs` → `template.spec.containers` to work around the default broken probe:

```yaml
readinessProbe:
  exec:
    command:
      - bash
      - -c
      - wget -T 2 -q -O- http://localhost:52365/api/local_raylet_healthz | grep success
```

Apply:

```bash
kubectl apply -f ray-service.text-ml.yaml
```

Test (French translation):

```bash
kubectl exec curl -- curl -sS -X POST -H 'Content-Type: application/json' \
  rayservice-sample-serve-svc:8000/summarize_translate/ \
  -d '["This is an example sentence in English"]'
# Il s'agit d'une phrase d'exemple en anglais.
```

---

## Image Captioning MVP

A working image captioning RayService using an out-of-the-box model. Source: [CatFish47/RayServiceImageCaption](https://github.com/CatFish47/RayServiceImageCaption).

```bash
kubectl apply -f https://raw.githubusercontent.com/CatFish47/RayServiceImageCaption/refs/heads/main/rayservice-caption.yaml

kubectl exec curl -- \
  curl -sS -X POST -H 'Content-Type: application/json' \
  image-classification-serve-svc:8000/image-classification/ \
  -d '{"url": "https://hips.hearstapps.com/hmg-prod/images/dog-puppy-on-garden-royalty-free-image-1586966191.jpg"}'
# {"prediction":["n02099601","golden_retriever",0.730442464351654]}
```

---

## FishSense Ray Cluster

```bash
helm install raycluster kuberay/ray-cluster \
  --version 1.1.0 \
  --set image.repository=ghcr.io/ucsd-e4e/fishsense \
  --set image.tag=ray-cpu \
  --set head.resources.limits.cpu=4 \
  --set head.resources.limits.memory=10G \
  --set head.resources.requests.cpu=1 \
  --set head.resources.requests.memory=10G \
  --set worker.resources.limits.cpu=4 \
  --set worker.resources.limits.memory=10G \
  --set worker.resources.requests.cpu=1 \
  --set worker.resources.requests.memory=10G \
  --set head.ray_start_params.num-cpus=0 \
  --set worker.minReplicas=2 \
  --set worker.replicas=2
```

---

## Troubleshooting

### ImagePullBackOff on worker nodes

The Ray images are ~2 GB. If the phones can't pull them directly, transfer manually:

```bash
# On a machine with Docker
docker pull rayproject/ray:2.41.0-py39-aarch64
docker save rayproject/ray:2.41.0-py39-aarch64 -o ray-2.41.0-aarch64.tar

# Copy to automaton then to the phone
scp ray-2.41.0-aarch64.tar automaton:/tmp/
# On automaton:
scp /tmp/ray-2.41.0-aarch64.tar <phone>:/tmp/

# On the phone:
sudo ctr image import /tmp/ray-2.41.0-aarch64.tar

# Re-install the cluster pointing at the local image
helm upgrade --install raycluster kuberay/ray-cluster \
  --version 1.3.0 \
  --set image.repository=rayproject/ray \
  --set image.tag=2.41.0-py39-aarch64 \
  --set head.rayStartParams.dashboard-host=0.0.0.0

# Restart old pods to pick up the new image
kubectl delete pod raycluster-kuberay-head-<ID> raycluster-kuberay-workergroup-worker-<ID>
```
