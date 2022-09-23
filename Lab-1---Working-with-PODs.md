## Lab 1 - Working with PODs

###Imperative Interaction:

kubectl --kubeconfig quickstart-azure-custom.yaml run nginx --image=nginx
kubectl --kubeconfig quickstart-azure-custom.yaml describe pods nginx
kubectl --kubeconfig quickstart-azure-custom.yaml get pods -o wide
kubectl --kubeconfig quickstart-azure-custom.yaml delete pod nginx
kubectl --kubeconfig quickstart-azure-custom.yaml run -i --tty busybox --image=busybox -- sh
kubectl --kubeconfig quickstart-azure-custom.yaml exec -i --tty busybox -- sh

###Declarative Interaction

* Deploy manifest:
kubectl --kubeconfig quickstart-azure-custom.yaml get pods

* Review:
kubectl --kubeconfig quickstart-azure-custom.yaml get pods
kubectl --kubeconfig quickstart-azure-custom.yaml get pod myapp-pod -o yaml

* Delete POD:
 kubectl --kubeconfig quickstart-azure-custom.yaml delete pod myapp-pod

