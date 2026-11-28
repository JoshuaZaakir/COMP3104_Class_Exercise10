# Class Exercise 10 Services with Docker and Kubernetes Deployment

Author: Joshua Zaakir  
Student ID: 101578900  
Course: COMP3104  
Date: November 28, 2026

Docker Hub: https://hub.docker.com/r/joshuazaakir/hellodocker  
GitHub: https://github.com/JoshuaZaakir/COMP3104_Class_Exercise10

This exercise publishes my existing Lab 9 Flask image to Docker Hub, deploys three application replicas with a NodePort service in Minikube, and connects them to Redis through a ClusterIP service. The application displays my name, the pod hostname, and a shared visit counter.

## Part I Publish the image

The image `hellodocker:latest` was built during Class Exercise 09. Its source is retained in `lab11-Docker`.

```powershell
docker login
docker image ls hellodocker
docker tag hellodocker:latest joshuazaakir/hellodocker:1.0
docker tag hellodocker:latest joshuazaakir/hellodocker:latest
docker image ls joshuazaakir/hellodocker
docker push joshuazaakir/hellodocker:1.0
docker push joshuazaakir/hellodocker:latest
```

Both tags refer to the same image. The `1.0` tag follows Part I of the handout, and the `latest` tag is used by the deployment in Part II.

## Part II Deploy the services

Start Docker Desktop and Minikube, then run from `k8s`:

```powershell
kubectl apply -f hellodocker-deploy.yaml
kubectl apply -f hellodocker-service.yaml
kubectl apply -f redis-deploy-service.yaml
kubectl rollout status deployment/redis --timeout=180s
kubectl rollout status deployment/hellodocker --timeout=240s
kubectl get pods -l app=hellodocker -o wide
kubectl get svc hellodocker-nodeport
minikube service hellodocker-nodeport --url
```

Keep the Minikube service command running. In another terminal, use `curl.exe -i` with the URL it prints. Request it twice to check the Redis visit counter. On Windows with the Docker driver, this tunnel provides access to NodePort 30080.

## Cleanup

Run from `k8s`:

```powershell
kubectl delete -f hellodocker-deploy.yaml
kubectl delete -f hellodocker-service.yaml
kubectl delete -f redis-deploy-service.yaml
```

## Submission

The single PDF in `output/pdf` contains the commands, descriptions, and named screenshots, including the Docker Hub repository. The original screenshots are retained in `screenshots`.

Source: supplied `lab-10-services-with-docker.docx`, my Class Exercise 09 application, and the required instructor reference https://github.com/pritamworld/DevOps_Kubernetes_exercise10 (redirects to `DevOps_Kubernetes_argocd_helm_exercise10`). Only the Docker Hub and Kubernetes services work requested in the handout is included.
