# Collections

Install the following collections:
    - community.general

# Variables
Adjust the variables inside the inventory or specify them on the commandline

To get the correct version of k8s, do the following:

```
# the specific package for ubuntu/debian for variable k8s_version
curl -sL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Packages | grep -A1 '^Package: kubeadm' | grep Version | sort -V | tail -1


# the version we are going to install for variable k8s_version_install
curl -L https://dl.k8s.io/release/stable.txt
```

```
k8s_version_package: "1.37.4-1.1"
k8s_version_install: "v1.37.4
k8s_network: "cilium"
```

# Run the ansible playbooks

## prep the nodes
Run the preparion ansible playbook to prepare the nodes.
It will install the required packages, opens up the required networkports for k8s and the overlay network.

```
ansible-playbook prep-nodes.yml
```

## Install k8s
Run the ansible playbook to install and configure k8s

```
ansible-playbook install-k8s.yml
```