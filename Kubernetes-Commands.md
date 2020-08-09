Kubernestes

Master Nodes:

Worker Nodes:

Deployment.yaml

Services

Replica Set

Labels

Kubectl

### Pods
    Pod can contain multiple Containers and it has Unique Ip address , 
    All the containers in the pods Share resources of the pods	
    All the Containers with in Pod can talk to each other.	


Selectors

Load Balancer


Commands:

kubectl get pods
kubectl get replicaset
kubectl get deployment
kubectl get service

### How to increase number of pods 	
    kubectl scale deployment hello-world-rest-api --replicas=3



