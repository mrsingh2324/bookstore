# MERN Microservices (Production Starter)

## 1. Prerequisites

- gcloud CLI
- kubectl
- terraform
- docker

## 2. Setup GCP

gcloud auth login
gcloud config set project hici-493107

## 3. Terraform (GKE)

cd terraform
terraform init
terraform apply -var="hici-493107=hici-493107"

## 4. Get credentials

gcloud container clusters get-credentials mern-cluster --region us-central1

## 5. Build & push images

gcloud auth configure-docker
docker build -t gcr.io/hici-493107/auth ./services/auth
docker push gcr.io/hici-493107/auth

(repeat for all services)

## 6. Update hici-493107 in k8s yaml

## 7. Deploy

kubectl apply -f k8s/all.yaml

## 8. Mongo Atlas

- Create cluster
- Put connection string in k8s secret:
  kubectl create secret generic mongo-secret --from-literal=uri="YOUR_URI" -n mern

## Done 🎉
