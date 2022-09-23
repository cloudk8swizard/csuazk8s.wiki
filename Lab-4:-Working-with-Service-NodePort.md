## Lab 4: Working with Service NodePort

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
