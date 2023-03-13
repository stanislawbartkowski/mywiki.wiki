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

### Dashboard

> minikube dashboard --port=39807 --url<br>

### For remote access 

> kubectl proxy --address='0.0.0.0' --disable-filter=true

URL for remote access to Minikube dashboard

* http://{host name} :8001/api/v1/namespaces/kubernetes-dashboard/services/http:kubernetes-dashboard:/proxy/

