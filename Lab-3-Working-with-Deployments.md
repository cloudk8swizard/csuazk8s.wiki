### Create a Deployment:

* Manifests location:
```
https://github.com/cloudk8swizard/csuazk8s/tree/master/k8syaml
```
_The previous folder contains the files you will need to create objects declaratively. Make sure you add the folder location where the file is in your environment_

### Create a deployment
```
kubectl --kubeconfig quickstart-azure-custom.yaml create -f deployment-definition.yml 
```

### Review the created objects
```
kubectl --kubeconfig quickstart-azure-custom.yaml get all
kubectl --kubeconfig quickstart-azure-custom.yaml describe deployment myapp-deployment
kubectl --kubeconfig quickstart-azure-custom.yaml describe replicaset myapp-deployment-<copy-replicaset-number>
```

### Delete created components
```
kubectl --kubeconfig quickstart-azure-custom.yaml delete deployment myapp-deployment
```