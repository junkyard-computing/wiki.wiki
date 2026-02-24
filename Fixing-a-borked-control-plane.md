1. Verify the problem exists

    curl the service from automaton and see if it errors/hangs

2. Find the new IP of the phone
    1. Get all the IPs of nodes in the cluster
    
    `nmap 10.42.0.0/24 | grep "Nmap scan report"`

    2. SSH each one until you find the right hostname

3. Update `~/.kube/config`
    1. Set `server:https://<NEW_IP>:6443`

4. Regenerate certificates for API server

    1. Remove the existing certs

        `sudo mv /etc/kubernetes/pki/apiserver.crt /etc/kubernetes/pki/apiserver.crt.old && 
    sudo mv /etc/kubernetes/pki/apiserver.key /etc/kubernetes/pki/apiserver.key.old`

    2.  Generate new certs with the new IP

		`kubeadm init phase certs apiserver --apiserver-advertise-address=<NEW_IP>`

    3. Restart the apiserver pod

		`sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml ~ && sleep 5 && sudo mv ~/kube-apiserver.yaml /etc/kubernetes/manifests/`

5. Update the Config Files

    1. Replace all the instances of the old IP
		
        `sed -i 's/10.42.0.26/10.42.0.194/g' /etc/kubernetes/manifests/etcd.yaml /etc/kubernetes/kube-apiserver.yaml /etc/kubernetes/admin.conf /etc/kubernetes/super-admin.conf /etc/kubernetes/controller-manager.conf`

    2. Wait a minute and verify

        `sudo crictl ps | grep -E "etcd|apiserver|scheduler|controller”`
6. Update the worker nodes

    1. Get the IPs of the worker nodes in the cluster
    
        `kubectl get nodes -o wide`

    2. SSH into each one and edit `/etc/kubernetes/kubelet.conf` so `server:<NEW_IP>:6443`

    3. Restart kubelet service

    `sudo systemctl restart kubelet`

7. Restart the Kube-scheduler and Controller Manager
    1. Restart kube-scheduler

        `sudo mv /etc/kubernetes/manifests/kube-scheduler.yaml ~ && sleep 5 && sudo mv ~/kube-scheduler.yaml /etc/kubernetes/manifests/`

    2. Restart kube-controller-manager
    
        ```sudo mv \ /etc/kubernetes/manifests/kube-controller-manager.yaml ~ && sleep 5 &&
           sudo mv ~/kube-controller-manager.yaml /etc/kubernetes/manifests/```

8. Fix Cluster Networking
    1. Edit the kube-proxy configmap to point to the new server IP
	    
        `kubectl edit configmap kube-proxy -n kube-system`
    2. Restart the kube-proxy pods
		
        `kubectl delete pods -n kube-system -l k8s-app=kube-proxy`
    3. Restart the flannel pods
		
        `kubectl delete pods -n kube-system -l k8s-app=flannel`
9. Pray 🙏🙏🙏🙏

    * Try restarting the deployment

    `kubectl rollout restart deployment`
    
    I. If a new pod is successfully spawned → Networking Issue

    II. Otherwise → Probably missed an update to a config file somewhere

