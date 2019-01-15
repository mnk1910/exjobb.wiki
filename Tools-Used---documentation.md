```console
monikai$ kubectl get secret --namespace default wp-k8s-wordpress -o jsonpath="{.data.wordpress-password}" | base64 --decode && echo
```

[The Helm package manager for Kubernetes](https://docs.helm.sh/helm/)

[Local Kubernetes setup on macOS with minikube on VirtualBox and local Docker registry](https://gist.github.com/kevin-smets/b91a34cea662d0c523968472a81788f7)