## Lab 4: Working with Service NodePort

* Manifests location:
```
https://github.com/cloudk8swizard/csuazk8s/tree/master/k8syaml
```

### Create Service:
```
kubectl --kubeconfig quickstart-azure-custom.yaml create -f service-definition-np.yml 
kubectl --kubeconfig quickstart-azure-custom.yaml get svc
kubectl --kubeconfig quickstart-azure-custom.yaml describe svc myapp-service-np
```

### Delete Service
```
kubectl --kubeconfig quickstart-azure-custom.yaml delete svc myapp-service-np
```
