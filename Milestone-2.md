Steps to make kubernetes to work : 

- Master Instance : ubuntu@149.165.171.111
- Slave Instance (a) : ubuntu@149.165.171.130
               (b) : ubuntu@149.165.171.148

Website up and running on : http://149.165.171.111:30000/ 


```
#please clone https://github.com/airavata-courses/SquirtleSquad.git and git checkout Milestone-2 branch
cd SquirtleSquad/Kubes2/
#delete all containers
kubectl delete deployment,svc apigateway usermanagement sessionmanagement dataretrieval modelexecution inference
kubectl delete deployment zookeeper-dep kafka-dep
kubectl delete svc zookeeper kafka-service

#create containers
kubectl apply -f message.yml
kubectl apply -f apigateway.yml 
kubectl apply -f usermanagement.yml
kubectl apply -f sessionmanagement.yml
kubectl apply -f dataretrieval.yml 
kubectl apply -f modelexecution.yml 
kubectl apply -f inference.yml

#view pods
kubectl get pods

#view pod logs
kubectl logs <pod name>

#scaling deployments example
kubectl scale deployment/apigateway deployment/usermanagement deployment/sessionmanagement deployment/dataretrieval deployment/modelexecution deployment/inference --replicas=3
```


Testing:

CI/CD : Travis CI

The builds are generated as soon as the commit has been published . You can view the builds on this link --> https://travis-ci.org/github/airavata-courses/SquirtleSquad/builds 

JMeter Results : 

1 Replica : 

![jmeter 100 - 1 replica](https://github.com/airavata-courses/SquirtleSquad/blob/Milestone-2/jmeter/1%20replica/jmeter%20100.png?raw=true)

![jmeter 500 - 1 replica![jmeter 1000 - 1 replica](https://github.com/airavata-courses/SquirtleSquad/blob/Milestone-2/jmeter/1%20replica/jmeter%201000.png?raw=true)](https://github.com/airavata-courses/SquirtleSquad/blob/Milestone-2/jmeter/1%20replica/jmeter%20500.png?raw=true)

![](https://github.com/airavata-courses/SquirtleSquad/blob/Milestone-2/jmeter/1%20replica/jmeter%201000.png?raw=true)

graph aggregate : 

![](https://github.com/airavata-courses/SquirtleSquad/blob/Milestone-2/jmeter/1%20replica/graph%20result.png?raw=true)

3 Replicas : 

graph aggregate : ![](https://github.com/airavata-courses/SquirtleSquad/blob/Milestone-2/jmeter/3%20replicas/graph%20result.png?raw=true)

5 Replicas : 

graph aggregate : 
![](https://github.com/airavata-courses/SquirtleSquad/blob/Milestone-2/jmeter/5%20replicas/graph%20result.png?raw=true)

JMeter Summary Report : 
![](https://github.com/airavata-courses/SquirtleSquad/blob/Milestone-2/jmeter/5%20replicas/jmeter%201000.png?raw=true)



