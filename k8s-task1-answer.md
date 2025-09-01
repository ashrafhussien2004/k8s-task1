Part1:

1- create pod nginx with name my nginx direct from command don't use yaml file 

* Answer:
>>> Command: kubectl run mynginx --image=nginx 
>>> Output: pod/mynginx created

2- create pod nginx with name my nginx command and use Image nginx123  direct from command don't use yaml file

* Answer:
>>> Command: kubectl run mynginx --image=nginx123 
>>> Output: pod/mynginx2 created (ImagePullBackOff)

3- check the status and why it doesn't work 

* Answer:
>>> Command1: kubectl get pod 
>>> Output: NAME       READY   STATUS             RESTARTS   AGE
            mynginx    1/1     Running            0          69s
            mynginx2   0/1     ImagePullBackOff   0          52s

>>> Command2: kubectl describe pod mynginx2
>>> Failed to pull image "nginx123": Error response from daemon: pull access denied for nginx123, repository does not exist or may require 'docker login': denied: requested access to the resource is denied

4- I need to know node name - IP - Image Of the POD

* Answer:
>>> Command: kubectl describe pod mynginx2 
>>> Output: Name:             mynginx2
            IP:               10.244.0.88
            Image:          nginx123

5- delete the pod 

* Answer:
>>> Command: kubectl delete pod mynginx2
>>> Output: pod "mynginx2" deleted from default namespace

6- create another one with yaml file and use label 

* Answer:
>>> Command: kubectl apply -f pod.yaml
>>> Output: pod/mynginx created

7-create Riplicaset with 3 replicas using nginx Image

* Answer:
>>> Command: kubectl apply -f rs.yaml 
>>> Output: replicaset.apps/nginx-rs created

8-scale the replicas to 5 without edit in the Yaml file

* Answer:
>>> Command: kubectl scale rs nginx-rs --replicas=5 
>>> Output: replicaset.apps/nginx-rs scaled

9-Delete any one of the 5 pods and check what happen and explain 

* Answer:
>>> Command: kubectl delete pod nginx-rs-65qdm 
>>> Output: pod "nginx-rs-65qdm" deleted from default namespace
>>> explanation: ReplicaSet always ensures the desired number of Pods is running If one Pod is deleted or fails a new one is created automatically

10-Scale down the pods aging to 2 without scale command use terminal

* Answer:
>>> Command: kubectl apply -f rs.yaml  
>>> Output: replicaset.apps/nginx-rs configured

11- find out the issue 1 in the below Yaml (don't use AI)

* Answer:
>>> Command: kubectl apply -f rs-issue1.yaml  
>>> Output: The ReplicaSet "replicaset-2" is invalid: spec.template.metadata.labels: Invalid value: map[string]string{"tier":"nginx"}: `selector` does not match template `labels`

>>> Explanation: The label in container and replicaset does not match

12- find out the issue 2 in the below Yaml (don't use AI)

* Answer:
>>> Command: kubectl apply -f deploy-issue2.yaml 

>>> Output: Error from server (BadRequest): error when creating "deploy-issue2.yaml": deployment in version "v1" cannot be handled as a Deployment: no kind "deployment" is registered for version "apps/v1" in scheme "pkg/api/legacyscheme/scheme.go:30"

>>> Explanation: in kind : must start with D not d such `Deployment` not `deployment`

13- find out the issue 3 in the below Yaml (don't use AI)

* Answer:
>>> Command: kubectl delete -f deploy-issue3.yaml 

>>> Output: error: resource mapping not found for name: "deployment-1" namespace: "" from "deploy-issue3.yaml": no matches for kind "Deployment" in version "v1"
ensure CRDs are installed first

>>> Explanation: in apiVersion: not only `v1` but you must change the version to `apps/v1` 

14- what's command you use to know what Image name that running the deployment 

* Answer:
>>> Command: kubectl describe deploy nginx-deployment 
>>> Output: Containers:
                nginx:
                Image:         nginx
                Port:          80/TCP

15- create deployment using following data :
Name: httpd-frontend;
Replicas: 3;
Image: httpd:2.4-alpine

* Answer:
>>> Command: kubectl apply -f deployment.yaml  
>>> Output: deployment.apps/httpd-frontend created

16- replace the image to nginx777 with command directly 

* Answer:
>>> Command: kubectl set image deployment/httpd-frontend httpd-container=nginx777
  
>>> Output: deployment.apps/httpd-frontend image updated

17- rollback to pervious version

* Answer:
>>> Command: kubectl rollout undo deployment httpd-frontend  
>>> Output: deployment.apps/httpd-frontend rolled back

18- Create a Simple Web Application:
* Use a Dockerfile to create a simple web application (e.g., an Nginx server serving an HTML page).
* Build the Docker image and push it to DockerHub your private Account.

* Answer:
>>> Command 1: docker build -t ashraf071/webapp .  
>>> Command 1: docker login
>>> Command 2: docker push ashraf071/webapp


19- Create a Deployment Using This Image:
* Deploy the Docker image from DockerHub to Kubernetes with a Deployment that has 3 replicas.

* Answer:
>>> Command: kubectl apply -f deployment_custom_image.yaml 

>>> Output: deployment.apps/webapp-deployment created