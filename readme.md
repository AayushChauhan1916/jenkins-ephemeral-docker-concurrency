# Jenkins Ephemeral Docker GitOps Concurrency Control

This repository demonstrates a CI/CD pattern that combines:

- Ephemeral Docker-based Jenkins agents
- GitOps deployment using Helm + ArgoCD
- Concurrency control using Jenkins Lockable Resources Plugin

It addresses a common race condition issue that occurs when multiple pipelines update a shared Git repository simultaneously.

---

## 🚀 Architecture Overview

- Jenkins runs on EC2
- Builds execute inside ephemeral Docker containers
- Docker images are built per branch (`main`, `dev`)
- Image tags are updated in a separate Helm charts repository
- ArgoCD monitors the charts repository and deploys changes (GitOps model)

Each build runs in an isolated Docker agent, ensuring:
- Clean environment per build
- No dependency conflicts
- Reproducible execution

---

## ⚠️ The Problem

When multiple branches triggered pipelines at the same time:

1. Both pipelines pulled the Helm charts repository
2. Both updated the image tag
3. One pushed successfully
4. The other failed due to new remote commits

This resulted in a Git push conflict caused by concurrent modifications.

A classic race condition in Git-driven CI/CD workflows.

---

## ❌ Why Throttling Was Not Ideal

Using Jenkins Throttle Concurrent Builds Plugin would pause entire pipelines.

However, only a small critical section required synchronization:
- Pull repository
- Update image tag
- Commit and push

Pausing the full pipeline reduces throughput unnecessarily.

---

## ✅ The Solution: Resource-Level Locking

Using Jenkins Lockable Resources Plugin, only the critical section is locked.

This ensures:

- Pipelines build in parallel
- Only Helm chart update step is serialized
- No Git conflicts
- Efficient resource utilization

---