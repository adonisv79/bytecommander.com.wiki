# Installation (minikube)
* Download kubectl.exe from https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl-on-windows and put it in any directory you want. then add it to the environment path so you can run kubectl commands in the command prompt.
* Make sure to have hyper-v enabled
* Download and execute minikube from https://github.com/kubernetes/minikube/releases/latest/download/minikube-installer.exe

Go to the installation folder and start minikube using the following command in the command prompt (as administrator)
```
// "minikube start --driver=<driver_name>" for valid driver name, see [drivers](https://kubernetes.io/docs/setup/learning-environment/minikube/#specifying-the-vm-driver)
minikube start --driver=hyperv
```

check if it is running
```
minikube status
```

Stop minikube
```
minikube stop
```

launch the Kubernetes dashboard
```
minikube dashboard
```

_REF: [Official Installation guide](https://kubernetes.io/docs/setup/learning-environment/minikube/)_

# Commands
Get version (will show the client version and server "or host" version)
```
kubectl version
```

Get cluster information
```
kubectl cluster-info
```

Get all the nodes in the cluster
```
kubectl get nodes
```

Make deployment
```
kubectl create deployment {deployment-name} --image={image-url}:{image-tag}
```

Get deployments
```
kubectl get deployments
```

Get all the pods (add "-o wide" to also show IP, Node used, etc)
```
kubectl get pods --all-namespaces
```

Get events (kubernetes logs)
```
kubectl get events
```

Expose a deployment's port
```
kubectl expose deployment {deployment-name} --type=LoadBalancer --port={port-number}
```

Drain a node
```
kubectl drain {node-name}
```

Delete the node from the cluster
```
kubectl delete nodes {node-name}
```

# Persistent Volume and Claims
Get persistent volumes
```
kubectl get pv
```

Get persistent volume claims
```
kubectl get pvc
```

# Templates (YAML files)
you can save these to a local yaml file and run with
```
kubectl apply -f {filename}.yaml
```
## Storage Class
```
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: free-tier-storage
  labels:
    app: 3e-auth
provisioner: kubernetes.io/gce-pd
parameters:
  type: pd-standard
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: Immediate
```

## Persistent volume
```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: 3e-auth-volume
  labels:
    app: 3e-auth
spec:
  storageClassName: manual
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data"
```

## Persistent Volume Claims
```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: 3eauth-pvol-claim
  labels:
    app: 3e-auth
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

## Deployment
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: 3e-auth-deployment
  labels:
    app: 3e-auth
spec:
  replicas: 2
  selector:
    matchLabels:
      app: 3e-auth
  template:
    metadata:
      name: redis-sess-pod
      labels:
        app: 3e-auth
        component: redis
    spec:
      containers:
        - name: redis-sess-container
          image: redis:5.0.8
          ports:
            - containerPort: 6379
          volumeMounts:
            - name: 3e-auth-volume
              mountPath: /data/redis
        - name: mongo-users-container
          image: mongo:4.2.5
          ports:
            - containerPort: 27017
      volumes:
        - name: 3e-auth-volume
          persistentVolumeClaim:
            claimName: free-tier-storage
```