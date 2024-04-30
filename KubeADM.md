```markdown
## 3 VM Kubernetes

### 1. VM Control-Plane
- OS: Ubuntu 20.04.6 LTS (Codename: focal)
- Specs:
  - 8 CPUs
  - 16 GB RAM
  - Min Disk: 100 GB | Recommended: 200 GB

### 2. VM Worker
- OS: Ubuntu 20.04.6 LTS (Codename: focal)
- Specs:
  - 4 CPUs
  - 4 GB RAM
  - Min Disk: 50 GB | Recommended: 100 GB

### 1 VM Gitlab
- OS: Ubuntu 20.04.6 LTS (Codename: focal)
- Specs:
  - 4 CPUs (Minimum 8 GB of RAM)
  - Min Disk: 50 GB | Recommended: 100 GB

---

Step 1: Building a Node Kubernetes Cluster Using kubeadm

**Minimum Requirements:** Deploying Kubernetes cluster requires at least 2 CPUs and 2 GB of RAM on each VM.

1. If you encounter "connection refused" errors, disable swap:
   ```bash
   $ sudo swap off -a
   $ sudo sed -i '/ swap/d' /etc/fstab
   ```

![Kubernetes](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*omeAf-HrxGTQKtdsV2FB8Q.png)
2. Configure DNS by editing `/etc/hosts`:
   ```bash
   $ sudo vim /etc/hosts
   ```
   Add entries like:
   ```
   199.0.0.120 vm01
   199.0.0.120 vm02
   199.0.0.120 vm03
   + more, replace with your worker IPs

3. Install container runtime:
   - Enable IPv4 forwarding and allow iptables to see bridged traffic:
     ```bash
     cat <<EOF | tee /etc/sysctl.d/k8s.conf
     net.bridge.bridge-nf-call-iptables  = 1
     net.bridge.bridge-nf-call-ip6tables = 1
     net.ipv4.ip_forward                 = 1
     EOF

     sysctl --system
     ```
   - Install Docker Engine (refer to Docker's official installation guide).
   - Update containerd configuration:
     ```bash
     sed -i 's/disabled_plugins = \[\"cri\"\]/\#disabled_plugins \= \[\"cri\"\]/g'  /etc/containerd/config.toml
     systemctl restart containerd
     ```

4. Install kubeadm, kubelet, and kubectl (follow Kubernetes' installation guide).

5. Set up the Control Plane:
   ```bash
   kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=your_control_plane_ip
   ```
   Create a token and add new nodes:
   ```bash
   kubeadm token create --print-join-command
   ```

6. Set up Worker Nodes:
   ```bash
   sudo kubeadm join xxxxxxxx
   ```

7. Assign roles to your nodes:
   ```bash
   kubectl label node vm03 node-role.kubernetes.io/workerX=workerX
   ```
```