## Lab Optional Deploy BusyBox POD 

This is an optional Laboratory that deploys the POD BusyBox. Busybox is a container image that contains several useful linux utilities
```
https://hub.docker.com/_/busybox
```

* Manifests location:
```
https://github.com/cloudk8swizard/csuazk8s/tree/master/k8syaml
```
_The previous folder contains the files you will need to create objects declaratively_

### Imperative Interaction
* Deploy the Busybox POD and log into the POD shell
```
kubectl --kubeconfig quickstart-azure-custom.yaml run -i --tty --rm debug --image=busybox --restart=Never -- sh
```

* Once inside the POD, review the network and DNS configuration. 
```
ifconfig
nslookup www.microsoft.com
ls -la /etc/
cat /etc/resolv.conf
```

* Log out from the POD
```
exit
```

* After logging out, the POD will be deleted

### Work with a Multicontainer POD with Busybox and Debian images
* Deploy the multicontainer POD
```
kubectl --kubeconfig quickstart-azure-custom.yaml create -f pod-definition-multibusybox.yml
```
_Make sure you add the folder where the kubeconfig file **(quickstart-azure-custom.yaml)** and where the manifests files **(/csuazk8s/k8syaml/)** are located_
> Example: 
> kubectl --kubeconfig /folder-where-kubeconfig-is-located/quickstart-azure-custom.yaml create -f /folder-where-manifest-is-located/csuazk8s/k8syaml/manifest-filename.yml

* Review POD configuration
```
kubectl --kubeconfig quickstart-azure-custom.yaml get pod multi-busybox -o wide
kubectl --kubeconfig quickstart-azure-custom.yaml describe pod multi-busybox
```

* Log into the POD multi-busybox and container busybox shell
```
kubectl --kubeconfig quickstart-azure-custom.yaml exec -i --tty multi-busybox -c busybox -- sh
```

* Validate network configuration and http NGINX internal container 
```
ifconfig
wget localhost:80
ls -la
cat index.html
```
_Note that localhost:80 is pointing to the internal NGINX container inside the POD_

* Log out from the POD
```
exit
```

* Once outside the POD, delete it
```
kubectl --kubeconfig quickstart-azure-custom.yaml delete pod multi-busybox
```