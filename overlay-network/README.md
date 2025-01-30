# install the required overlay network
In this lab it can be:
- cilium, see https://docs.cilium.io/en/stable/gettingstarted/k8s-install-default/
- weave, see installation guide https://www.weave.works/docs/net/latest/kubernetes/kube-addon/
- calico, see installation guide https://projectcalico.docs.tigera.io/getting-started/kubernetes/self-managed-onprem/onpremises

## Cilium

```
cilium install --version 1.16.6 --set ipam.operator.clusterPoolIPv4PodCIDRList="192.168.0.0/16"
```
