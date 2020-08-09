Kubernestes

https://github.com/in28minutes/kubernetes-crash-course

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



### Kubernetes deployment Example:

    Kind are of Two Types: Deployment and Service
    Deployment has a Name , It tells how many Replicas,It Contains POD information like what is the Container , 
               it has a Strategy Deployment Strategy.
    Service is Basically has Load Balancer and Ports


### Replica Set
    it Make Sure a specific number of pods are running at a given Time

### Kubectl

	
### Deployment.yaml

### Config.yml   - learn 

### ingress.yml  - learn 


### Services

### Labels

### Selectors

### Load Balancer
    There are two type of Load Balancers Internal and external





### Commands:

    kubectl get pods
    kubectl get replicaset
    kubectl get deployment
    kubectl get service


### How to create deployment

    kubectl create deployment hello-world-rest-api --image=in28min/hello-world-rest-api:0.0.1.RELEASE
    kubectl expose deployment hello-world-rest-api --type=LoadBalancer --port=8080


### How to increase number of pods 	
    kubectl scale deployment hello-world-rest-api --replicas=3







