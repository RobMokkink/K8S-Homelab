# install the required overlay network
In this lab it can be:
- cilium, see https://docs.cilium.io/en/stable/gettingstarted/k8s-install-default/
- weave, see installation guide https://www.weave.works/docs/net/latest/kubernetes/kube-addon/
- calico, see installation guide https://projectcalico.docs.tigera.io/getting-started/kubernetes/self-managed-onprem/onpremises

## Cilium
It uses IPAM ```10.0.0.8``` by default, so override it with another non-overlapping cidr, because our nodes are using that ip range

### Command line install
```
cilium install --version 1.16.6 --set ipam.operator.clusterPoolIPv4PodCIDRList="192.168.0.0/16"
```

### Helm Install
See [helm install documentation](https://docs.cilium.io/en/stable/installation/k8s-install-helm/)
Get the values, example

```
$ helm show values cilium/cilium --version 1.20.5 
```

Install the helm chart

```
helm install cilium cilium/cilium --version 1.20.5 --namespace kube-system --set ipam.operator.clusterPoolIPv4PodCIDRList="192.168.0.0/16"
```