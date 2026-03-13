# K8S Homelab
This repo contains a tutorial on how-to setup k8s in HA mode for training purposes.

This repo and it's contents are not ment to be distributed for commercials purposes.

## 1 Setting up your shell and exam tips
This are some settings you can set.

### vim settings
Create/edit file ```~/.vimrc```, add the following:

```
autocmd FileType yaml setlocal ts=2 sw=2 et ai
```

### alias for kubectl
Set an alias for kubectl in ```~/.bashrc```

```
alias k='kubectl'
complete -F __start_kubectl k
alias kn="kubectl config set-context --current --namespace"
```

### kubectl explain is your friend
If the doccumentation is not clear, use:

```
$ kubectl explain <name of resource>
```

## 2 Dnsmasq with networkmanager
If you use the dnsmasq plugin with NetworkManager, see https://fedoramagazine.org/using-the-networkmanagers-dnsmasq-plugin/.
Adjust the settings for systemd-resolved.

Create file ```/etc/systemd/resolved.conf.d/disable-stub.conf``` with the following content:

```
[Resolve]
DNSStubListener=no
```

Create symlink
```
$ sudo ln -s /var/run/NetworkManager/resolv.conf /etc/resolv.conf
```

Restart the service
```
$ sudo systemctl restart systemd-resolved.service
```

Make sure dns entries are there, see the following example:

```/etc/hosts```:

```
10.0.0.10	lb.lab.local lb 
10.0.0.20	master1.lab.local master1
10.0.0.21	master2.lab.local master2
10.0.0.22	master3.lab.local master3
10.0.0.30	worker1.lab.local worker1
10.0.0.31	worker2.lab.local worker2
10.0.0.32	worker3.lab.local worker3
```

And the following for k8s api and wildcard ingress ```/etc/NetworkManager/dnsmasq.d/02-lab.conf```

```
# K8S api points to lb
address=/k8s.lab.local/10.0.0.10

# wildcard dns entry points to lb
address=/.apps.lab.local/10.0.0.10
```

Make sure ```/etc/nsswitch.conf``` has the following entry for the ```hosts:``` line:

```
hosts:      dns files
```

Reload networkmanager ```sudo systemctl reload NetworkManager```


## 3 Deploy haproxy node
See the folder [haproxy](haproxy) with the config for haproxy

## 4 Deploy nodes
See the following [repo](https://github.com/RobMokkink/opentofu-examples/tree/main/libvirt-k8s-ubuntu) on how-to deploy ubuntu nodes with opentofu

## 5 Prep the nodes Ansible
See the folder [ansible](ansible) contains a prep playbook to setup ubuntu nodes with containerd

## 6 Installation
There is an example configuration file in [install-k8s](install-k8s) directory which is needed for kubeadm
in combination with containerd

## 7 Overlay Network
See folder [overlay-network](overlay-network) for instructions

## 8 Check cluster and label nodes
See folder [check-cluster-label-nodes](check-cluster-label-nodes) for instructions

## 9 Ingress (Deprecated)
See folder [ingress](ingress) for instructions

## 10 Gateway API
See folder [gateway-api](gateway-api) for instructions

## 11 Create harbor instance
See folder [harbor](harbor) for instructions

## 12 Deploy Rook Ceph
See folder [rook-ceph](rook-ceph) for instructions

## 13 Deploy Tekton
See folder [tekton](tekton) for instructions
