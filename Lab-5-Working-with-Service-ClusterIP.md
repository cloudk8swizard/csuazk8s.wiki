## Lab 5: Working with Service ClusterIP

* Manifests location:
```
https://github.com/cloudk8swizard/csuazk8s/tree/master/k8syaml
```

### Create Service
```
kubectl --kubeconfig quickstart-azure-custom.yaml create -f service-definition-cip.yml 
kubectl --kubeconfig quickstart-azure-custom.yaml get svc
kubectl --kubeconfig quickstart-azure-custom.yaml describe svc myapp-service-ci
```