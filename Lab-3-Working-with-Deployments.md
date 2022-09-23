### Create a Deployment:

* Manifests location:
```
https://github.com/cloudk8swizard/csuazk8s/tree/master/k8syaml
```

```
kubectl --kubeconfig quickstart-azure-custom.yaml create -f deployment-definition.yml 
kubectl --kubeconfig quickstart-azure-custom.yaml get all
kubectl --kubeconfig quickstart-azure-custom.yaml describe deployment myapp-deployment
kubectl --kubeconfig quickstart-azure-custom.yaml describe replicaset myapp-deployment-<copy-replicaset-number>
```