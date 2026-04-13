# Setting Up OpenCL

Running OpenCL workloads on the cluster via a Kubernetes pod.

## Create the Pod

**`opencl-cpu.yaml`**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: opencl-cpu
spec:
  containers:
    - name: opencl-container
      image: ghcr.io/kastnerrg/cse160-opencl@sha256:dcf540d6bb6d522238338fae1059ae910ab3177b441b7ff143ea11b7a5a7a540
      command: ["sleep", "infinity"]
```

```bash
kubectl apply -f opencl-cpu.yaml
```

If the pod is scheduled on the control-plane node and won't start, remove the taint:

```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

Enter the pod:

```bash
kubectl exec -it opencl-cpu -- /bin/bash
```

## Copying Work into the Pod

From your local machine, copy files to automaton then to the pod:

```bash
scp -P 44422 -r /path/to/assignment user@smartcycling.sysnet.ucsd.edu:~
ssh -p44422 user@smartcycling.sysnet.ucsd.edu
scp -r assignment user@10.42.0.<phone>:~
ssh user@10.42.0.<phone>
kubectl cp ~/assignment opencl-cpu:/tmp/
```

Inside the pod:

```bash
mv /tmp/assignment ~/
make run
```
