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


### Deployment Example:

apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  labels:
    app: hello-world-rest-api
  name: hello-world-rest-api
  namespace: default
spec:
  replicas: 2
  selector:
    matchLabels:
      app: hello-world-rest-api
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      labels:
        app: hello-world-rest-api
    spec:
      containers:
      - image: in28min/hello-world-rest-api:0.0.2.RELEASE
        imagePullPolicy: IfNotPresent
        name: hello-world-rest-api
      restartPolicy: Always
      terminationGracePeriodSeconds: 30
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: hello-world-rest-api
  name: hello-world-rest-api
  namespace: default
spec:
  ports:
  - nodePort: 30702
    port: 8080
    protocol: TCP
    targetPort: 8080
  selector:
    app: hello-world-rest-api
  sessionAffinity: None
  type: LoadBalancer



