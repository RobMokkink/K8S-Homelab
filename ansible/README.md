# Ansible prep playbook
The ansible playbook pre-install.yml is a quick and dirty playbook to prep the k8s nodes. It is for learning purposes only!
It will open the right ports for k8s for the overlay network and install the containerd runtime.

# # Collections

Install the following collections:
    - community.general

## Variables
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

## Containerd config file
The containerd config file, see [config.toml](files/config.toml), is generated using the following commando:

```
sudo containerd config dump | tee -a ~/config.toml
```

After that it is adjusted to use systemd cgroup driver by adjust line:

```
SystemdCgroup = false
```

To:

```
SystemdCgroup = true
```

For more information see the [k8s docs for the cgroup driver](systemd_cgroup = true)
