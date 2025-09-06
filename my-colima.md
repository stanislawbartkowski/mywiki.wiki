# Contains some useful information about kubectl and colima.

## Create, start and stop

https://github.com/abiosoft/colima
 
> colima start --network-address --kubernetes

Start creates automatically a config kubectl file in the .kube directory. However, it also analyses all files in the .kube directory in search of relevant configurations. It does not create a config if an existing definition is found.

## Kubectl context commands

| Kubectl command | Description | Sample
| ---- | ---- | ----- |
| kubectl config set-context | Configures the parameter of the context, for instance, a default namespace |  kubectl config set-context  --namespace perseusweb colima 
| kubectl config get-contexts | List all contexts
| kubectl config use-context /name/ | Set the current context if there is more than one.

## Create namespace

> kubectl create namespace perseusweb

> kubectl config set-context --namespace perseusweb colima

## Create Persistent Volume
pv.yaml

```YAML
apiVersion: v1
kind: PersistentVolume
metadata:
  name: perseus-dat
  namespace: perseusweb
spec:
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 15Gi
  storageClassName: local-path
  hostPath:
    path: /opt/perseus.dat/storage
```
> kubectl apply -f pv.yaml

> kubectl get pv
# Create Persistent Volume Claim
pvc.yaml
```YAML
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: perseus-dat
  namespace: perseusweb
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 15Gi
```
> kubectl apply -f pvc.yaml
# Download test data using an ad-hoc ubuntu box
### Ad-hoc ubunut
```bash
kubectl run ipod --rm -i --tty --image ubuntu \
--override-type=json \
--overrides=' 
[
{"op": "add", "path":"/spec/volumes", "value": [{"name": "perseus-dat", "persistentVolumeClaim": { "claimName": "perseus-dat"}}]},
{"op": "add", "path":"/spec/containers/0/volumeMounts", "value": [{"mountPath": "/opt/perseus.dat/fk", "name": "perseus-dat"}]}
]
' \
-- bash
```
## Command in the ubuntu box
```bash
apt-get update
apt-get install git


git clone https://github.com/perseus-com/PerseusWM.git /opt/perseus.dat/fk

cd /opt/perseus.dat/fk/startwm/
mkdir resources
cd resources
git clone https://github.com/perseus-com/PerseusRestService.git

find /opt/perseus.dat/ -type d -exec chmod 777 {} \;
find /opt/perseus.dat/ -type f -exec chmod 666 {} \;
```
# Prepare image repository (github) secret
Github credentials

> echo -n "/user/:/password/" | base64

auth.yaml
```YAML
{
    "auths":
    {
        "ghcr.io":
            {
                "auth":"/base64 github credentials"
            }
    }
}
```

> cat auth.yaml | base64

secret.yaml
```YAML
kind: Secret
type: kubernetes.io/dockerconfigjson
apiVersion: v1
metadata:
  name: perseus-access-token
  namespace: perseusweb
  labels:
    app: perseus-access-token
data:
  .dockerconfigjson: /base64 auth credentials/                            
```
> kubectl apply -f secret.yaml

Verify:
> kubectl get secret
# Deployment
de.yaml

```YAML
apiVersion: apps/v1
kind: Deployment
metadata:
  name: perseusweb
  namespace: perseusweb
  labels:
    app: perseusweb
spec:
  replicas: 1
  selector:
    matchLabels:
      app: perseusweb
  template:
    metadata:
      labels:
        app: perseusweb
    spec:
      containers:
      - name: perseusweb
        image: ghcr.io/perseus-com/perseusweb.aarch64
        ports:
        - containerPort: 80
        - containerPort: 443
        volumeMounts:
        - name: perseus-dat
          mountPath: /opt/perseus.dat/fk
          subPath: startwm
        env:
        - name: PROD
          value: "1"
      volumes:
        - name: perseus-dat
          persistentVolumeClaim:
            claimName: perseus-dat
        - name: perseus-dat
          mountPath: /opt/perseus/rest/conf
          subPath: startwm/resources/PerseusRestService/conf
      imagePullSecrets:
      - name: perseus-access-token
---
apiVersion: v1
kind: Service
metadata:
  name: perseusweb
spec:
  type: LoadBalancer
  selector:
    app: perseusweb
  ports:
  - port: 8080
    targetPort: 80
    protocol: TCP
```

PerseusRestService volume
```
        - name: perseus-dat
          mountPath: /opt/perseus/rest/conf
          subPath: startwm/resources/PerseusRestService/conf
```

> kubectl apply -f de.yaml

> kubectl get deployment

> kubectl get pods

> kubectl logs -f /perseus_container_id/ 

# Launch the application
Get  colima IP address

> colima status

Add to /etc/hosts

> sudo vi /etc/hosts

Launch

http://{hostname}:8080/