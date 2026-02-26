# Setup Kubernetes

## Install Kubernetes

1. Refer to the install_kube.sh script in the [junkyard-autograder](https://github.com/junkyard-computing/junkyard-autograder/blob/main/src/setup/install_kube.sh) repo.
2. Refer to [kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/) for more detail.

## Additional setup

### Containerd Config

Replace /etc/containerd/config.toml with the given file. This file handles the following requirements:

1. Containerd SystemdCgroup must be enabled (SystemdCgroup = true).
2. The rootfs might not have enough space to save containerd images so modify the root folder, e.g., root = "/userdata/var/lib/containerd"
3. Refer to the containerd config file config.toml.

### nerdctl

Install nerdctl

```bash
# Download the binary
wget https://github.com/containerd/nerdctl/releases/download/v2.0.0/nerdctl-2.0.0-linux-arm64.tar.gz

# Extract it to your path
sudo tar Cxzf /usr/local/bin nerdctl-2.0.0-linux-arm64.tar.gz nerdctl

```

### CNI (flannel) Config

The net-conf Type must be set to host-gw ("Type": "host-gw"). This is required if the kernel does not contain br_netfilter and vxlan configs. The downside of this workaround is that it will work only when the phones are in the same internal network.

### Create a Control Plane

```bash
sudo kubeadm init --pod-network-cidr=10.245.0.0/16
```

After successfuly creation, run

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
### Setting GHCR Secrets
Create a Github Personal Access Token and ensure a minimum scope of read:packages. Then, run the following command on the cluster:
```kubectl create secret docker-registry github-jobserver-cred \
    --docker-server=ghcr.io \
    --docker-username=<your-username> \
    --docker-password=<your-PAT> \
    --docker-email=<your-email>
```

# Troubleshoot

## Reboot ends up in fastboot screen

Use the pixel-devinfo application

```bash
sudo ./pixel-devinfo --successful true --unbootable false --fastboot-ok true --retries 7 /dev/sdd1 output.bin
sudo dd if=output.bin of=/dev/sdd1
```

## Pod runs successfully but can't deploy from control plane

If pod runs successfully but cant deploy from control plane, the control plane can’t talk to the worker. Possible fix -- 

In sudo nano /etc/default/kubelet of worker node

KUBELET_EXTRA_ARGS="--node-ip=<REAL_LAN_IP>"

Where REAL_LAN_IP is the IP used to ssh into the worker.

##  failed to find plugin "flannel" in path [/usr/lib/cni]

The cni files exist in the wrong folder so create the required folder and add links

```bash
sudo mkdir -p /usr/lib/cni
sudo ln -s /opt/cni/bin/* /usr/lib/cni/
```

## If iptables doesn't exist or if iptables-legacy is required

```bash
sudo update-alternatives --config iptables
```

Then

```bash
sudo systemctl restart kubelet
```

Choose iptables-legacy. Then

```bash
echo 'export PATH="$PATH:/usr/sbin"' >> ~/.bashrc
source ~/.bashrc
```

To test - 
```bash
~$ iptables
iptables v1.8.11 (legacy): no command specified
Try `iptables -h' or 'iptables --help' for more information.
```

## If you get the error: container runtime network not ready... cni plugin not initialized

Reapply the kube-flannel manifest:
```bash
kubectl delete -f kube-flannel.yml
```







