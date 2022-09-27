## Lab 5: Working with Service ClusterIP

* Manifests location:
```
https://github.com/cloudk8swizard/csuazk8s/tree/master/k8syaml
```
_The previous folder contains the files you will need to create objects declaratively. Make sure you add the folder location where the file is in your environment_

### Create a Service
```
kubectl --kubeconfig quickstart-azure-custom.yaml create -f service-definition-cip.yml 
```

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