# Cleanup & Teardown Guide

## Purpose

This document outlines the steps required to safely clean up all local resources created during the **Secure Container Hardening & Vulnerability Analysis Lab**.

No cloud resources were provisioned for this project. All cleanup steps apply to **local Docker and WSL resources only**.

Following these steps ensures:
- No unnecessary system resource usage
- No lingering containers or images
- A clean and reproducible lab environment

---

## Scope of Cleanup

The following components were used during this lab:

- Docker containers (temporary, `--rm`)
- Docker images (standard and hardened)
- Local scan artifacts (optional)
- WSL-based Ubuntu environment

---

## Step 1: Stop and Remove Any Running Containers

List running containers:

```bash
docker ps
docker stop <container_id>
docker rm <container_id>
```
Note: Most containers in this lab were run with --rm and should already be removed automatically.

## Step 2: Remove Docker Images Used in the Lab

List local images:
```
docker images
docker rmi nginx:latest
docker rmi node:20
docker rmi dhi.io/nginx:latest
docker rmi dhi.io/node:20-alpine3.22
```
If an image is still referenced, force removal:
```
docker rmi -f <image_id>
```
## Step 3: Prune Unused Docker Resources (Optional)

To remove unused images, networks, and build cache:
```
docker system prune
```
To aggressively clean everything not actively in use:
```
docker system prune -a
```
⚠️ Only run -a if you are confident you no longer need any local images.

## Step 4: Remove Scanner Cache (Optional)

Some scanners cache vulnerability databases locally.

Trivy Cache
```
rm -rf ~/.cache/trivy
```
Syft / Grype Cache
```
rm -rf ~/.cache/syft
rm -rf ~/.cache/grype
```

### Step 5: Verify Cleanup

Confirm no relevant containers are running:
```
docker ps
```

Confrim images are removed:
```
docker images
```

## Optional: Reset WSL Environment

If you want a completely fresh environment:
```
wsl --shutdown
```
## Final Validation Checklist

- No running containers
- Lab images removed
- Scanner caches cleared (optional)
- Screenshots and documentation preserved
- System resources reclaimed

## Notes

Cleanup is intentionally documented as part of this project to demonstarte:
- Resource hygine
- Repeateable lab practices
- Security-first disipline

This is a local-only lab and does not incur ongoing cloud costs.
