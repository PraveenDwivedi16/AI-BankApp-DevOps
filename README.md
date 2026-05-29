# AI-BankApp-DevOps

A complete Kubernetes deployment project for an AI-powered Banking Application using MySQL, Persistent Storage, ConfigMaps, Secrets, Deployments, and Services.

## Project Overview

This project demonstrates the deployment of a Spring Boot Banking Application on Kubernetes using a multi-tier architecture.

The application includes:

- User Registration & Authentication
- Account Management
- Deposit & Withdrawal Operations
- Money Transfer Functionality
- MySQL Database Integration
- Kubernetes Persistent Storage

## Architecture
User Browser
      |
      v
BankApp Service (NodePort)
      |
      v
BankApp Deployment (3 Replicas)
      |
      v
MySQL Service (ClusterIP)
      |
      v
MySQL Deployment
      |
      v
PV -> PVC -> HostPath Storage

## Kubernetes Components Used

### Namespace

- bankappns

### ConfigMap
Stores:
- MYSQL_HOST
- MYSQL_PORT
- MYSQL_DATABASE
- MYSQL_USER
- OLLAMA_URL

### Secret
Stores:
- MYSQL_ROOT_PASSWORD
- MYSQL_PASSWORD

### Persistent Volume (PV)

Provides persistent storage for MySQL.

### Persistent Volume Claim (PVC)

Requests storage from the Persistent Volume.

### MySQL Deployment

Responsible for:

- Database Initialization
- Data Persistence
- Backend Storage

### BankApp Deployment

Replicas: 3

Responsible for:

- User Authentication
- Account Operations
- Transaction Processing

### Services

#### MySQL Service

Type: ClusterIP

Used for internal communication.

#### BankApp Service

Type: NodePort

Port:

30080

Used for external access.

## Deployment Steps

### Create Namespace

kubectl apply -f namespace.yml

### Create ConfigMap

kubectl apply -f Config-map.yml

### Create Secret

kubectl apply -f secrets.yml

### Create Persistent Storage

kubectl apply -f persistent.yml
kubectl apply -f pvc.yml

### Deploy MySQL

kubectl apply -f mysql-deploy.yml

### Deploy MySQL Service

kubectl apply -f mysql-service.yml

### Deploy BankApp

kubectl apply -f bankapp-deply.yml

### Deploy BankApp Service

kubectl apply -f bankapp-service.yml

## Verification Commands
Check Pods

kubectl get pods -n bankappns

Check Deployments

kubectl get deployment -n bankappns

Check Services

kubectl get svc -n bankappns

Check PVC

kubectl get pvc -n bankappns

## Application Access
NodePort:
http://SERVER-IP:30080

Example:
http://192.168.0.167:30080
## Troubleshooting & Issues Resolved

During this project the following Kubernetes issues were identified and resolved:

- CreateContainerConfigError
- ConfigMap Not Found
- Secret Configuration Issues
- PVC Pending State
- Persistent Volume Binding Issues
- MySQL Authentication Errors
- CrashLoopBackOff
- NodePort Exposure in KIND Cluster
- Application Login Validation
## Skills Demonstrated
- Kubernetes
- Docker
- Spring Boot
- MySQL
- ConfigMaps
- Secrets
- Persistent Volumes
- Persistent Volume Claims
- Services
- Deployments
- Pod Troubleshooting
- Application Debugging
- DevOps Practices

## Author
Praveen Dwivedi
DevOps | Kubernetes | Linux | AWS | Cloud Computing
