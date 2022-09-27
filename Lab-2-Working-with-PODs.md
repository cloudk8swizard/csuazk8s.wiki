## Lab 1 - Working with PODs

* Manifests location:
```
https://github.com/cloudk8swizard/csuazk8s/tree/master/k8syaml
```
_The previous folder contains the files you will need to create objects declaratively_

### Imperative Interaction
* Interact with Kubernetes
```
kubectl --kubeconfig quickstart-azure-custom.yaml run nginx --image=nginx
kubectl --kubeconfig quickstart-azure-custom.yaml describe pods nginx
kubectl --kubeconfig quickstart-azure-custom.yaml get pods -o wide
kubectl --kubeconfig quickstart-azure-custom.yaml delete pod nginx
kubectl --kubeconfig quickstart-azure-custom.yaml run -i --tty busybox --image=busybox -- sh
kubectl --kubeconfig quickstart-azure-custom.yaml exec -i --tty busybox -- sh
```

### Declarative Interaction
* Deploy manifest:
```
kubectl --kubeconfig quickstart-azure-custom.yaml create -f pod-definition.yml
```
_Make sure you add the folder where the kubeconfig file **(quickstart-azure-custom.yaml)** and where the manifests files **(/csuazk8s/k8syaml/)** are located_
> Example: 
> kubectl --kubeconfig /folder-where-kubeconfig-is-located/quickstart-azure-custom.yaml create -f /folder-where-kubeconfig-is-located/csuazk8s/k8syaml/manifest-filename.yml


* Review:
```
kubectl --kubeconfig quickstart-azure-custom.yaml get pods
kubectl --kubeconfig quickstart-azure-custom.yaml get pod myapp-pod -o yaml
```

### Delete created components
* Delete objects:
```
 kubectl --kubeconfig quickstart-azure-custom.yaml delete pod myapp-pod
```