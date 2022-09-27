## Lab 4: Working with Service NodePort

* Manifests location:
```
https://github.com/cloudk8swizard/csuazk8s/tree/master/k8syaml
```
_The previous folder contains the files you will need to create objects declaratively. Make sure you add the folder location where the file is in your environment_

### Create a Service:
```
kubectl --kubeconfig quickstart-azure-custom.yaml create -f service-definition-np.yml 
```

### Review the created objects
```
kubectl --kubeconfig quickstart-azure-custom.yaml get svc
kubectl --kubeconfig quickstart-azure-custom.yaml describe svc myapp-service-np
```

### Delete objects
```
kubectl --kubeconfig quickstart-azure-custom.yaml delete svc myapp-service-np
```
