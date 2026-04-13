# GreenGrader Autograder

The GreenGrader autograder runs student assignment submissions as Kubernetes Jobs on the junkyard cluster and returns results to Gradescope.

**Pipeline:** Gradescope → automaton (reverse proxy) → job-server pod → Kubernetes Job → results JSON

---

## Building and Pushing Docker Images

Since the phones are ARM64 and automaton is AMD64, images must be cross-built.

```bash
docker login -u <username>

# Create a cross-build builder
docker buildx create --name myBuilder --driver docker-container --platform linux/arm64
docker buildx use myBuilder

# Optional: confirm builder config
docker buildx inspect --builder myBuilder

# Build and push from the directory containing your Dockerfile
docker buildx build --platform linux/arm64 -t <your-dockerhub-repo>:arm64 --push .
```

---

## Job Server

The job server is a Go HTTP service that accepts assignment submissions and creates Kubernetes Jobs to grade them.

Source code is in the project repo (`server.go`). To adapt it for a new assignment, change two lines (~line 135):

```go
Image: "<GRADING IMAGE>",
ImagePullPolicy: corev1.PullAlways,
Command: []string{"sh", "-c", "unzip /scripts/archive.zip -d $HOME >/dev/null 2>&1 && <TEST COMMAND>"},
```

The server pulls the grading image (which includes all dependencies), unzips the student submission into `$HOME`, and runs the test command. The test command **must only write** `results.json` to stdout — all other output must be suppressed.

> **Submission size limit:** The current implementation uses a ConfigMap to pass the submission, so zipped submissions must be **< 1 MiB**. Anything not unique to a student's submission should be baked into the grading image.

### Compiling the Server

Cross-compile for ARM64:

```bash
GOOS=linux GOARCH=arm GOARM=7 go build -o jobserver -ldflags="-s -w" server.go
```

### Building the Container

```dockerfile
FROM alpine:3.21

WORKDIR /app
COPY jobserver .
RUN chmod +x ./jobserver

EXPOSE 5000
ENTRYPOINT ["./jobserver"]
```

Build and push:

```bash
docker buildx build --platform linux/arm64 -t <your-dockerhub-repo>:latest . --push
```

### Deploying the Server

`jobserver.yaml`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: job-server-sa
  namespace: default
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: job-server-role
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["create"]
  - apiGroups: ["batch"]
    resources: ["jobs"]
    verbs: ["create", "get"]
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["list", "get"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: job-server-binding
  namespace: default
subjects:
  - kind: ServiceAccount
    name: job-server-sa
    namespace: default
roleRef:
  kind: Role
  name: job-server-role
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: job-server
spec:
  replicas: 1
  selector:
    matchLabels:
      app: job-server
  template:
    metadata:
      labels:
        app: job-server
    spec:
      serviceAccountName: job-server-sa
      containers:
        - name: job-server
          image: <your-dockerhub-repo>:latest
          ports:
            - containerPort: 5000
---
apiVersion: v1
kind: Service
metadata:
  name: job-server-service
spec:
  type: NodePort
  selector:
    app: job-server
  ports:
    - port: 5000
      targetPort: 5000
      protocol: TCP
      nodePort: 30080
```

```bash
kubectl apply -f jobserver.yaml
kubectl get pods    # look for job-server-xxxxx-xxxxx
kubectl get svc     # look for job-server-service
```

### Testing the Server

From automaton, confirm the server is reachable:

```bash
curl http://10.42.0.<node>:30080
# {"message":"Server is running"}
```

Submit a test job:

```bash
echo 'print("Hello from the kubernetes cluster!")' > script.py

curl -X POST http://10.42.0.<node>:30080/submit \
  -F "name=<studentname>" \
  -F "image=<assignmentname>" \
  -F "script=@script.py"
# {"status":"Job created"}
```

> Names must be all lowercase or the job creation will fail.

Check the job and view output:

```bash
kubectl get jobs
# NAME                      COMPLETIONS   DURATION   AGE
# testuser-testassignment   1/1           25s        36m

kubectl logs job/testuser-testassignment
# Hello from the kubernetes cluster!
```

---

## Exposing the Server to Gradescope

The server needs to be reachable from outside the lab network. Edit the Apache2 reverse proxy config on automaton (**requires sudo on automaton**):

```bash
sudo vim /etc/apache2/sites-available/smart-cycling.sysnet.ucsd.edu-le-ssl.conf
```

Inside the `<VirtualHost>` block:

```
ProxyPass /gradescope "http://[job-server-ip]:30080" nocanon
ProxyPassReverse /gradescope "http://[job-server-ip]:30080"
```

```bash
sudo systemctl restart apache2
```

The server is now accessible at `https://smartcycling.sysnet.ucsd.edu/gradescope`.

---

## Gradescope Autograder

Create a Gradescope autograder zip containing two scripts:

**`setup.sh`**
```bash
#!/bin/bash
apt-get update
apt-get install -y curl jq zip
```

**`run_autograder`**
```bash
#!/bin/bash
set -e

URL="https://smartcycling.sysnet.ucsd.edu/gradescope/submit"
SUBMISSION_DIR="/autograder/submission"
ZIP_FILE="/tmp/submission.zip"
RESULTS_JSON="/autograder/results/results.json"
METADATA_FILE="/autograder/submission_metadata.json"

STUDENT_NAME=$(jq -r '.users[0].name' "$METADATA_FILE" | tr ' ' '-')
ASSIGNMENT_TITLE=$(jq -r '.assignment.title' "$METADATA_FILE" | tr ' ' '-')

cd "$SUBMISSION_DIR"
zip -r "$ZIP_FILE" ./*
cd -

curl -X POST "$URL" \
  -F "name=$STUDENT_NAME" \
  -F "image=$ASSIGNMENT_TITLE" \
  -F "script=@$ZIP_FILE" \
  -H "Content-Type: multipart/form-data" \
  -o "$RESULTS_JSON"
```

`run_autograder` zips the student's files from `/autograder/submission` and POSTs them to the cluster. The response is written directly to `/autograder/results/results.json`, which Gradescope reads.

---

## GitHub Actions Runner (ARC)

To use the cluster as a self-hosted GitHub Actions runner via the Actions Runner Controller (ARC):

**Requirements:** Running Kubernetes cluster, Helm, GitHub account/org/repo

```bash
helm repo add actions-runner-controller https://actions-runner-controller.github.io/actions-runner-controller
helm repo update

helm install arc \
  --namespace arc-systems \
  --create-namespace \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller
```

See the [ARC documentation](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners-with-actions-runner-controller) for runner scale set configuration.

---

## Setting up a Web Server (NGINX)

From automaton, SSH to the control plane and create the deployment:

**`nginx-deployment.yaml`**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```

**`nginx-service.yaml`**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

```bash
kubectl create -f nginx-deployment.yaml
kubectl apply -f nginx-service.yaml
kubectl get deployments
kubectl get svc

curl http://[WORKER_IP]:[NODEPORT]
```

To access from your local machine via automaton:

```bash
ssh -p44422 -L 8080:[WORKER_IP]:[NODEPORT] <user>@smartcycling.sysnet.ucsd.edu
# Then open http://localhost:8080
```
