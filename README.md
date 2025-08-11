# Kubernetes Minikube Simple App Deployment
This repository contains YAML manifests to deploy a simple app on a local Kubernetes cluster using Minikube. The project covers namespace creation, deployments, services, configmaps, persistent volumes for MongoDB, and scaling.

## Project Overview
- Create Kubernetes resources: Namespace, Deployments, Services, ConfigMaps  
- Deploy backend and frontend simple app  
- Use Minikube as local cluster  
- Scale replicas for load balancing  
- Expose app via NodePort  
- Persistent storage for MongoDB  

## Files Included
- `namespace.yaml`: Namespace definition  
- `deployment.yaml`: App deployment manifest  
- `service.yaml`: Service to expose app  
- `configmap.yaml`: ConfigMap for environment variables  
- `app-advanced.yaml`: Advanced app configuration  
- `mongo-deployment.yaml`: MongoDB deployment  
- `mongo-pv.yaml`: Persistent volume for MongoDB  

## Prerequisites
- Minikube installed and running  
- kubectl configured for Minikube  
- Docker (optional for building images)  

## Deployment Steps
1. Start Minikube: `minikube start`  
2. Apply namespace: `kubectl apply -f namespace.yaml`  
3. Apply ConfigMap: `kubectl apply -f configmap.yaml -n simple-app`  
4. Deploy app and MongoDB: `kubectl apply -f deployment.yaml -n simple-app` and `kubectl apply -f mongo-deployment.yaml -n simple-app`  
5. Deploy services: `kubectl apply -f service.yaml -n simple-app`  
6. Verify pods and services: `kubectl get pods -n simple-app` and `kubectl get svc -n simple-app`  
7. Access the app via Minikube IP and NodePort  

## Notes
- Deployments include readiness and liveness probes  
- Persistent Volumes used to retain database data  
- ConfigMap externalizes configuration for flexibility  
- Scaled replicas for better availability  

## Author
Abhilash Shivarchaka

## License
MIT License
