# Contains useful informations on kubectl and minikube

## Create minikube

### Dependencies

* docker
* kubectl
* minikube

### User to maintain minikube

> usermod -a -G docker /user/<br>
> usermod -a -G libvirt<br>

### Create and start

Secure registry
> minikube start

Insecure registry
> minikube start --insecure-registry   "10.0.0.0/24"

Configure insecure registry
> vi /etc/containers/registries.conf<br>
```
unqualified-search-registries = ["192.168.49.2:5000", "registry.access.redhat.com", "registry.redhat.io", "docker.io"]

[[registry]]
location = "192.168.49.2:5000"
insecure = true
```

Tag

> podman tag {url_image_name} $(minikube ip):5000/{image_name}<br>

Push 

> podman push $(minikube ip):5000/{name}<br>

Verify

> curl http://$(minikube ip):5000/v2/_catalog<br>

Create deployment 

> kubectl create deployment {name} --image=localhost:5000/{image name}

### Dashboard

> minikube dashboard --port=39807 --url<br>

### For remote access 

> kubectl proxy --address='0.0.0.0' --disable-filter=true

URL for remote access to Minikube dashboard

* http://{host name}:8001/api/v1/namespaces/kubernetes-dashboard/services/http:kubernetes-dashboard:/proxy/

### Registry

>  minikube addons enable registry<br>

Verify
>  nc -zv $(minikube ip) 5000<be>

## Persistent volume
```YAML
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv0001
spec:
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 5Gi
  hostPath:
    path: /data/pv0001/
```
> kubectl apply -f pv.yaml


# kubectl

## Configuration

| Command | Description
| ----- | ------ |
| kubectl config set-cluster {name} --server=http://{host name}:8001/ | Configure remote access to Minikube
| kubectl config set-context {name} --cluster={name} | Set default configuration
| kubectl config set-context --current --namespace=my-namespace | Change current namespace

## Namespace

| Command | Description
| ----- | ------ |
| kubectl get namespaces | List namespaces
| kubectl get namespaces {name} | Detailed information about namespace
| kubectl create namespace {name} | Create namespace

## Deplyment, pods
| Command | Description
| ----- | ------ |
| kubectl exec --stdin --tty {pod name}  -- bash | Enter a pod
| kubectl delete deployment/{deployment name} | Delete deployment

