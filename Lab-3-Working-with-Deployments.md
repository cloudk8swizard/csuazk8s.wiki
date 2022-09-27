### Create a Deployment:

* Manifests location:
```
https://github.com/cloudk8swizard/csuazk8s/tree/master/k8syaml
```
_The previous folder contains the files you will need to create objects declaratively_

### Create a deployment
```
kubectl --kubeconfig quickstart-azure-custom.yaml create -f deployment-definition.yml 
```
_Make sure you add the folder where the kubeconfig file **(quickstart-azure-custom.yaml)** and where the manifests files **(/csuazk8s/k8syaml/)** are located_
> Example: 
> kubectl --kubeconfig /folder-where-kubeconfig-is-located/quickstart-azure-custom.yaml create -f /folder-where-manifest-is-located/csuazk8s/k8syaml/manifest-filename.yml

### Review the created objects
```
kubectl --kubeconfig quickstart-azure-custom.yaml get all
kubectl --kubeconfig quickstart-azure-custom.yaml describe deployment myapp-deployment
kubectl --kubeconfig quickstart-azure-custom.yaml describe replicaset myapp-deployment-<copy-replicaset-number>
```

### Scale the PODs
* Scale the PODs to 5
```
kubectl --kubeconfig quickstart-azure-custom.yaml scale --replicas=5 deployment myapp-deployment
```

* Check you have 5 PODs in your environment
```
kubectl --kubeconfig quickstart-azure-custom.yaml get pods
```