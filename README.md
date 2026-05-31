# Kubernetes Task Tracker

Simple task tracking application built to practice Docker and Kubernetes.

The application consists of a Flask backend, PostgreSQL database and a small frontend running on a local Kubernetes cluster with Minikube.

## Features

* Create tasks
* View tasks
* Delete tasks
* Persistent storage with PostgreSQL

## Kubernetes Resources Used

* Deployments
* Services
* Ingress
* ConfigMaps
* Secrets
* PersistentVolumeClaims

## Architecture

```text
Browser
  ↓
Ingress
  ↓
Frontend
  ↓
Backend API
  ↓
PostgreSQL
```

## What I Practiced

* Building Docker images
* Deploying applications to Kubernetes
* Scaling Deployments
* Rolling updates
* Health checks
* Configuration management
* Troubleshooting Pods with kubectl

## Technologies

Docker, Kubernetes, Minikube, Flask, PostgreSQL, HTML, CSS, JavaScript
<img width="1116" height="652" alt="image" src="https://github.com/user-attachments/assets/81925324-6dbe-4182-9d4e-ec8c5fbb8a62" />
