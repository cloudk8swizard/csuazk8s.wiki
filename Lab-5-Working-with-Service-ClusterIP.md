## Lab 5: Working with Service ClusterIP

* Manifests location:
```
https://github.com/cloudk8swizard/csuazk8s/tree/master/k8syaml
```
_The previous folder contains the files you will need to create objects declaratively_

### Create a Service
```
kubectl --kubeconfig quickstart-azure-custom.yaml create -f service-definition-cip.yml 
```
_Make sure you add the folder where the kubeconfig file **(quickstart-azure-custom.yaml)** and where the manifests files **(/csuazk8s/k8syaml/)** are located_
> Example: 
> kubectl --kubeconfig /folder-where-kubeconfig-is-located/quickstart-azure-custom.yaml create -f /folder-where-kubeconfig-is-located/csuazk8s/k8syaml/manifest-filename.yml

### Review the created objects
```
kubectl --kubeconfig quickstart-azure-custom.yaml get svc
kubectl --kubeconfig quickstart-azure-custom.yaml describe svc myapp-service-ci
```

### Delete objects
```
kubectl --kubeconfig quickstart-azure-custom.yaml delete svc myapp-service-ci
kubectl --kubeconfig quickstart-azure-custom.yaml delete deployment myapp-deployment
```