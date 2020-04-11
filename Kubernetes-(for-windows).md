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