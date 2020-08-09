Kubernestes

### Nodes	
    VM in Kubernetes are called as Nodes

### Cluster	
    A Combination of Nodes and Master nodes

### Mater Nodes	
    The Nodes That’s manages the cluster are called Master Nodes

### Worker Nodes	
    The nodes that does the work are called Worker Nodes

### Pods
    Pod can contain multiple Containers and it has Unique Ip address , 
    All the containers in the pods Share resources of the pods	
    All the Containers with in Pod can talk to each other.	


### Replica Set
    it Make Sure a specific number of pods are running at a given Time

	
Deployment.yaml
Services
Labels
Kubectl
Selectors
Load Balancer


### Commands:

    kubectl get pods
    kubectl get replicaset
    kubectl get deployment
    kubectl get service

### How to increase number of pods 	
    kubectl scale deployment hello-world-rest-api --replicas=3





