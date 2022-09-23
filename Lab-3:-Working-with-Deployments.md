### Create a Deployment:
```
kubectl --kubeconfig quickstart-azure-custom.yaml create -f deployment-definition.yml 
kubectl --kubeconfig quickstart-azure-custom.yaml get all
kubectl --kubeconfig quickstart-azure-custom.yaml describe deployment myapp-deployment
kubectl --kubeconfig quickstart-azure-custom.yaml describe replicaset myapp-deployment-<copy-replicaset-number>
```