# Gateway API

## NGINX Gateway API Doc
See https://www.haproxy.com/documentation/kubernetes-ingress/gateway-api/enable-gateway-api/

See folder  [nginx-gateway-fabric](nginx-gateway-fabric) to setup the nginx gateway fabric using nodePorts.
The attached values.yaml for the diff with the upstream helm charts. Make sure to follow the prerequisites, see https://docs.nginx.com/nginx-gateway-fabric/install/secure-certificates/

Helm command to use:
```
helm install ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric --create-namespace -n nginx-gateway -f values.yaml
```

After the helm command, create the gateway file
```
kubectl apply -f gateway.yaml
```
The gateway is configured for http and https access

## Testing
See folder [test-app](test-app) and apply the files there to test the httproute. It
