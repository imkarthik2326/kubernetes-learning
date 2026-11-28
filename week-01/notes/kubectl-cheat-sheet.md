Kubernetes kubectl commands
1. Pod commands
kubectl get pods
kubectl get pod
kubectl get pods -A
kubectl get pods -n default
kubectl get pods -o wide
kubectl get pods -w
kubectl describe pod POD_NAME
kubectl logs POD_NAME
kubectl logs -f POD_NAME
kubectl exec -it POD_NAME -- /bin/sh
kubectl delete pod POD_NAME


2. Deployment commands
kubectl get deployments
kubectl describe deployment DEPLOYMENT_NAME
kubectl create deployment nginx --image=nginx
kubectl scale deployment nginx --replicas=3
kubectl rollout status deployment/nginx
kubectl rollout history deployment/nginx
kubectl rollout undo deployment/nginx
kubectl delete deployment nginx


3. Service commands
kubectl get services
kubectl get svc
kubectl describe svc SERVICE_NAME
kubectl expose deployment nginx --port=80 --type=NodePort
kubectl delete service SERVICE_NAME


4. Node commands
kubectl get nodes
kubectl describe node NODE_NAME
kubectl get nodes -o wide
kubectl top nodes


5. Namespace commands
kubectl get namespaces
kubectl get ns
kubectl create namespace dev
kubectl get pods -n dev
kubectl delete namespace dev


6. ConfigMap and Secret commands
kubectl get configmaps
kubectl describe configmap CONFIGMAP_NAME
kubectl get secrets
kubectl describe secret SECRET_NAME


7. Troubleshooting commands
kubectl get events
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl describe pod POD_NAME
kubectl logs POD_NAME --previous
kubectl get pods -A
kubectl get pods -o wide


8. YAML commands
kubectl apply -f pod.yaml
kubectl get -f pod.yaml
kubectl describe -f pod.yaml
kubectl delete -f pod.yaml
kubectl diff -f pod.yaml


9. Useful shortcuts
Short command	Full command
po	pods
deploy	deployments
svc	services
ns	namespaces
no	nodes
cm	configmaps
rs	replicasets
ds	daemonsets
sts	statefulsets

For examples:
kubectl get po
kubectl get deploy
kubectl get svc
kubectl get ns


10. Important commands to memorize
Top 10 for DevOps troubleshooting
kubectl get pods -A
kubectl get nodes
kubectl describe pod POD_NAME
kubectl logs POD_NAME
kubectl logs POD_NAME --previous
kubectl get events
kubectl get deployments
kubectl get services
kubectl top pods
kubectl exec -it POD_NAME -- /bin/sh