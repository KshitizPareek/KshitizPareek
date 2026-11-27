# RKE2 Multi-Master on AWS EC2: Manual Steps (3 Hours)

**Topology:** 1 LB (haproxy) + 3 masters + 2 workers. Ubuntu 22.04. All in one VPC and subnet.
Names used: `rke2-lb`, `rke2-master1-3`, `rke2-worker1-2`. Replace the example IPs with your **private IPs**.

| Node | Example private IP |
|------|-------------------|
| rke2-lb | 10.0.1.10 |
| rke2-master1 | 10.0.1.11 |
| rke2-master2 | 10.0.1.12 |
| rke2-master3 | 10.0.1.13 |
| rke2-worker1 | 10.0.1.21 |
| rke2-worker2 | 10.0.1.22 |

## Agenda

| Time | Step |
|------|------|
| 0:00-0:15 | Theory: quorum, 9345 vs 6443, LB, tls-san |
| 0:15-0:45 | Part 1-2: Security group + launch EC2 |
| 0:45-1:05 | Part 3: Prep all nodes |
| 1:05-1:15 | Part 4: Load balancer |
| 1:15-1:45 | Part 5-6: Master1, then masters 2 and 3 |
| 1:45-1:55 | Break |
| 1:55-2:10 | Part 7: Workers + verify |
| 2:10-2:30 | Part 8: Deploy app + ingress |
| 2:30-2:45 | Part 9: Failover |
| 2:45-3:00 | Part 10: etcd backup and restore |

---

## Part 1: Security Group (AWS Console)

EC2 > Security Groups > Create. Name `rke2-lab`, pick your VPC.

**Inbound rules**

| Type | Port | Source |
|------|------|--------|
| SSH | 22 | My IP |
| Custom TCP | 6443 | My IP |
| Custom TCP | 9345 | rke2-lab (this SG) |
| Custom TCP | 6443 | rke2-lab (this SG) |
| Custom TCP | 10250 | rke2-lab (this SG) |
| Custom TCP | 2379-2380 | rke2-lab (this SG) |
| Custom TCP | 9099 | rke2-lab (this SG) |
| Custom UDP | 8472 | rke2-lab (this SG) |
| Custom TCP | 30000-32767 | rke2-lab (this SG) and My IP |
| All ICMP-IPv4 | all | rke2-lab (this SG) |
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS | 443 | 0.0.0.0/0 |

Create the group first, then edit inbound rules to add the rules whose source is the SG itself.

## Part 2: Launch EC2 instances

EC2 > Launch instance, once per node (or launch 6 and rename).

- AMI: Ubuntu Server 22.04 LTS
- Type: `t3.medium` (masters, workers), `t3.small` (LB)
- Key pair: your existing key
- Network: same VPC and subnet for all, auto-assign public IP = enable
- Security group: `rke2-lab`
- Storage: 30 GiB gp3
- Name tag: as in the table above

Note each **private IP**. SSH in:
```bash
ssh -i key.pem ubuntu@<public-ip>
```

## Part 3: Prepare ALL 6 nodes

Set a unique hostname (change per node):
```bash
sudo hostnamectl set-hostname rke2-master1
```
Swap off and firewall off:
```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
sudo systemctl disable --now ufw
```
Kernel modules and sysctl:
```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables=1
net.bridge.bridge-nf-call-ip6tables=1
net.ipv4.ip_forward=1
EOF
sudo sysctl --system
```
LB name in hosts file:
```bash
echo "10.0.1.10 rke2-api.lab.local" | sudo tee -a /etc/hosts
```
Check:
```bash
hostname; free -h; swapon --show; getent hosts rke2-api.lab.local
```
> On RHEL/Rocky: `sudo systemctl disable --now firewalld` and tell NetworkManager to ignore CNI interfaces (`/etc/NetworkManager/conf.d/rke2-canal.conf` with `unmanaged-devices=interface-name:flannel*;interface-name:cali*;interface-name:tunl*;interface-name:vxlan.calico`, then `sudo systemctl reload NetworkManager`).

## Part 4: Load balancer (on rke2-lb)

```bash
sudo apt update && sudo apt install -y haproxy
sudo vi /etc/haproxy/haproxy.cfg
```
Append at the end of the file:
```
frontend rke2_supervisor
    bind *:9345
    mode tcp
    default_backend rke2_supervisor_be
backend rke2_supervisor_be
    mode tcp
    balance roundrobin
    server m1 10.0.1.11:9345 check
    server m2 10.0.1.12:9345 check
    server m3 10.0.1.13:9345 check

frontend rke2_api
    bind *:6443
    mode tcp
    default_backend rke2_api_be
backend rke2_api_be
    mode tcp
    balance roundrobin
    option tcp-check
    server m1 10.0.1.11:6443 check
    server m2 10.0.1.12:6443 check
    server m3 10.0.1.13:6443 check
```
Apply:
```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
sudo systemctl enable --now haproxy
sudo systemctl restart haproxy
sudo ss -tlnp | grep -E '9345|6443'
```
Backends show DOWN until the masters are up. That is expected.

## Part 5: Master 1 (first server)

```bash
curl -sfL https://get.rke2.io | sudo INSTALL_RKE2_TYPE=server sh -
sudo mkdir -p /etc/rancher/rke2
sudo vi /etc/rancher/rke2/config.yaml
```
```yaml
token: CareerCometRKE2Token
tls-san:
  - rke2-api.lab.local
  - 10.0.1.10
```
Add the public IP or Elastic IP of the LB here too if you will run kubectl from your laptop.
```bash
sudo systemctl enable --now rke2-server
sudo journalctl -u rke2-server -f        # Ctrl+C when it settles (about 3-5 min)
```
kubectl setup:
```bash
sudo ln -s /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
mkdir -p ~/.kube
sudo cp /etc/rancher/rke2/rke2.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
kubectl get nodes
kubectl get pods -A
```
Wait until the node is `Ready` and the kube-system pods are Running.

## Part 6: Masters 2 and 3 (one at a time)

On master2:
```bash
curl -sfL https://get.rke2.io | sudo INSTALL_RKE2_TYPE=server sh -
sudo mkdir -p /etc/rancher/rke2
sudo vi /etc/rancher/rke2/config.yaml
```
```yaml
server: https://rke2-api.lab.local:9345
token: CareerCometRKE2Token
tls-san:
  - rke2-api.lab.local
  - 10.0.1.10
```
```bash
sudo systemctl enable --now rke2-server
```
On master1, wait for master2 to show `Ready`:
```bash
kubectl get nodes
```
Then repeat the same on master3. Check:
```bash
kubectl get nodes                                   # 3 control-plane,etcd,master Ready
kubectl -n kube-system get pods -l component=etcd   # 3 etcd pods
```

## Part 7: Workers + verify

On each worker:
```bash
curl -sfL https://get.rke2.io | sudo INSTALL_RKE2_TYPE=agent sh -
sudo mkdir -p /etc/rancher/rke2
sudo vi /etc/rancher/rke2/config.yaml
```
```yaml
server: https://rke2-api.lab.local:9345
token: CareerCometRKE2Token
```
```bash
sudo systemctl enable --now rke2-agent
```
On master1:
```bash
kubectl get nodes -o wide                  # 5 nodes Ready
kubectl label node rke2-worker1 node-role.kubernetes.io/worker=
kubectl label node rke2-worker2 node-role.kubernetes.io/worker=
```
etcd health:
```bash
T=/var/lib/rancher/rke2/server/tls/etcd
kubectl -n kube-system exec etcd-rke2-master1 -- etcdctl \
  --cacert=$T/server-ca.crt --cert=$T/server-client.crt --key=$T/server-client.key \
  --endpoints=https://127.0.0.1:2379 member list -w table
```
API through the LB:
```bash
kubectl --server https://rke2-api.lab.local:6443 get nodes
```
Show students: `/etc/rancher/rke2/config.yaml`, `/var/lib/rancher/rke2/server/node-token`, `/var/lib/rancher/rke2/agent/pod-manifests/`.

## Part 8: Deploy app + ingress

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-web
  template:
    metadata:
      labels:
        app: demo-web
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: demo-web
spec:
  selector:
    app: demo-web
  ports:
  - port: 80
    targetPort: 80
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-web
spec:
  ingressClassName: nginx
  rules:
  - host: demo.lab.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: demo-web
            port:
              number: 80
EOF
kubectl get pods -o wide
kubectl scale deploy demo-web --replicas=4
kubectl set image deploy/demo-web nginx=nginx:1.27
kubectl rollout status deploy/demo-web
kubectl rollout undo deploy/demo-web
```
Test from your laptop (port 80 is open in the SG):
```bash
curl -H 'Host: demo.lab.local' http://<worker-public-ip>/
```

## Part 9: Failover test

Terminal A (on master1 or any node with the LB name in `/etc/hosts`):
```bash
watch -n1 kubectl --server https://rke2-api.lab.local:6443 get nodes
```
Terminal B (master2):
```bash
sudo systemctl stop rke2-server
```
Observe: master2 goes NotReady, the API keeps answering, the app keeps serving. Bring it back:
```bash
sudo systemctl start rke2-server
```
Quorum-loss demo: stop `rke2-server` on masters 2 **and** 3. The API fails (1 of 3 is no quorum). Start them again.

## Part 10: etcd snapshot and restore

On master1:
```bash
sudo rke2 etcd-snapshot save --name before-delete
sudo rke2 etcd-snapshot ls
ls -lh /var/lib/rancher/rke2/server/db/snapshots/
kubectl delete deploy demo-web        # simulate disaster
```
Restore:

1. Stop RKE2 on **all three masters**:
   ```bash
   sudo systemctl stop rke2-server
   ```
2. On master1 only:
   ```bash
   sudo rke2 server --cluster-reset \
     --cluster-reset-restore-path=/var/lib/rancher/rke2/server/db/snapshots/<snapshot-file>
   ```
   Wait for the "restart without cluster-reset" message, then:
   ```bash
   sudo systemctl start rke2-server
   ```
3. On masters 2 and 3:
   ```bash
   sudo rm -rf /var/lib/rancher/rke2/server/db
   sudo systemctl start rke2-server
   ```
4. Verify:
   ```bash
   kubectl get nodes
   kubectl get deploy        # demo-web is back
   ```

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Join hangs | Token mismatch, or 9345 blocked: check the SG rule and `nc -vz rke2-api.lab.local 9345` |
| x509 error through LB | LB name/IP missing from `tls-san` |
| Node name `localhost` or duplicated | Set a unique hostname before install |
| Pods stuck on CNI | 8472/udp blocked in SG, or swap/modules not set |
| Master2 won't join | Master1 not fully Ready yet; check `journalctl -u rke2-server -f` |
| etcd crashloop after rejoin | `sudo rm -rf /var/lib/rancher/rke2/server/db`, restart |
| Logs | `journalctl -u rke2-server -f`, `/var/lib/rancher/rke2/agent/logs/kubelet.log` |

## After class

Stop the instances from the console (Instance state > Stop) to save cost. Private IPs stay the same; public IPs change on restart. Terminate and delete the SG when the course ends.
