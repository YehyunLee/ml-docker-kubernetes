# CS490 Docker and Kubernetes Local Tutorial 
*Author: Angela Sha*

Tutorial to work through containerizing and deploying a simple machine learning API with Docker and Kubernetes.

## Files
```
├── app.py                  # flask sentiment analysis API (via Claude)
├── requirements.txt        # python dependencies
├── Dockerfile             
├── k8s-deployment.yaml     # kube deployment config
├── k8s-service.yaml        # kube service config
└── README.md               
```

## Setup
- [Install Docker](https://www.docker.com/get-started/)
- [Install minikube](https://minikube.sigs.k8s.io/docs/start/?arch=%2Fmacos%2Fx86-64%2Fstable%2Fbinary+download)

---

## Dockerizing Your ML API

### Step 1: Build Docker Image
```bash
docker build -t sentiment-api:latest .              # build image with tag
docker images | grep sentiment-api                  # list images
```

### Step 2: Run the Container & Test API
```bash
docker run -d -p 5555:5555 --name sentiment-api sentiment-api:latest
docker ps                                           # list running containers

curl http://localhost:5555/health                   # test endpoint
curl -X POST http://localhost:5555/predict \
  -H "Content-Type: application/json" \
  -d '{"text": "I love machine learning!"}'         # test sentiment prediction
```

### Step 3: Logs, Debug
```bash
docker logs sentiment-api                           # container logs
docker logs -f sentiment-api                        # container logs (follow)
docker exec -it sentiment-api /bin/bash             # run interactive commands in container!
# exit
```

### Step 4: Cleanup
```bash
docker stop sentiment-api                           # stop container
docker rm sentiment-api                             # remove container
docker rmi sentiment-api:latest                     # remove image (opt; versioning)
```

### Docker Tips
- **Layer caching**: Copy `requirements.txt` before code for faster rebuilds
- **Volume mounting**: Use `-v $(pwd):/app` for development (live code changes)
- **Environment variables**: Pass with `-e VARIABLE=value`
- **Resource limits**: Use `--memory="512m" --cpus="0.5"` to limit resources

---

## Kubernetes Local Setup

### minikube
```bash
minikube start
minikube image load sentiment-api:latest        # load docker image -> minikube
minikube image ls | grep sentiment-api          # verify image loaded
```

### Docker Desktop
- Alternatively, enable Kubernetes in Docker Desktop settings
- Docker image should be already accessible through Docker Desktop

---

### Step 1: Deploy to Kubernetes
```bash
kubectl apply -f k8s-deployment.yaml        # apply deployment
kubectl get deployments                     # get deployments
kubectl get pods                            # get pods
kubectl get pods -w                         # watch
```

### Step 2: Expose the Service
```bash
kubectl apply -f k8s-service.yaml                   # apply the service
kubectl get services                                # get services
kubectl describe service sentiment-api-service      # describe service
```

### Step 3: Access Service
```bash
minikube service sentiment-api-service --url        # get url
minikube service sentiment-api-service              # open in browser
```

**Alternative: port forwarding:**
```bash
# Forward local port 8080 to service port 5555
kubectl port-forward service/sentiment-api-service 8080:5555
curl http://localhost:8080/health
```

### Step 4: Helpful Debugging Commands
```bash
kubectl describe pod <pod-name>                 
kubectl logs <pod-name>                             # get pod logs
kubectl logs -f <pod-name>                          # get pod logs (real-time)
kubectl logs -l app=sentiment-api                   # get pod logs (by label)
kubectl exec -it <pod-name> -- /bin/bash            # run interactive commands in pod!
kubectl top pods                                    # pod resources
```

### Step 5: Scaling
```bash
kubectl scale deployment sentiment-api --replicas=4     # scale to 4 replicas
kubectl get pods -w
kubectl scale deployment sentiment-api --replicas=1     # scale to 1 replica
```

### Step 6: Kubernetes Self-Healing
```bash
kubectl delete pod <pod-name>                           # delete pod (restarted)
kubectl get pods -w                                     
```

### Step 7: Update Deployment
```bash
kubectl edit deployment sentiment-api                   # edit deployment
kubectl apply -f k8s-deployment.yaml                    # apply updated yaml file changes
kubectl rollout status deployment sentiment-api         # check rollout
kubectl rollout history deployment sentiment-api        # view rollout history
```

### Step 8: Cleanup
```bash
kubectl delete -f k8s-service.yaml                      # del service
kubectl delete -f k8s-deployment.yaml                   # del deployment
kubectl delete -f k8s-deployment.yaml -f k8s-service.yaml

kubectl get all

# minikube
minikube stop
minikube delete
```

---

## Docker Resources
- [Docker Documentation](https://docs.docker.com/)
- [Docker Desktop installation docs](https://docs.docker.com/desktop/)
- [Docker commands cheatsheet](https://docs.docker.com/get-started/docker_cheatsheet.pdf)


## Kubernetes Resources
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [minikube Tutorial](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
