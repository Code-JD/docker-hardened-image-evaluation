# Secure Container Hardening & Vulnerability Analysis Lab

## Overview

This project is a hands-on security lab focused on analyzing and comparing **standard Docker images** versus **Docker Hardened Images** to understand how container hardening impacts vulnerability exposure, runtime behavior, and operational tradeoffs.

Rather than treating container security as a theoretical exercise, this lab uses real-world tooling and evidence to demonstrate how hardened images reduce attack surface, how different scanners report vulnerabilities, and what changes when common utilities are intentionally removed.

The goal is to produce **portfolio-grade documentation** that reflects how security engineers evaluate risk, tooling discrepancies, and design tradeoffs in production environments.

---

## Objectives

- Compare standard and hardened container images for Node.js and NGINX
- Identify and document vulnerability differences using multiple scanners
- Analyze runtime behavior changes caused by hardening
- Demonstrate reduced attack surface through the removal of shells and utilities
- Practice secure documentation and evidence sanitization
- Produce clear, auditable findings suitable for public sharing

---

## High-Level Architecture

At a high level, the workflow for this project looks like:

Internet Client
|
v
Docker Image (Standard or Hardened)
|
v
Security Scanners (Trivy, Syft, Grype)
|
v
Vulnerability & Runtime Analysis
|
v
Documented Findings & Evidence

Hardened images intentionally restrict runtime interaction, which directly impacts both security posture and operational workflows.

---

## Tooling Used

- **Docker Desktop** (WSL2 backend)
- **Trivy** – vulnerability and secret scanning
- **Syft** – software bill of materials (SBOM) generation
- **Grype** – CVE analysis using SBOMs
- **Ubuntu (WSL2)** – local analysis environment

Each tool provides a different perspective on image security, and discrepancies between tools are documented rather than ignored.

---

## Methodology

1. Pulled standard and hardened images for:
   - NGINX
   - Node.js
2. Scanned each image with:
   - Trivy
   - Syft
   - Grype
3. Compared vulnerability counts and severity distributions
4. Attempted basic runtime commands (`whoami`, `id`, `sh`) to observe behavior differences
5. Captured and sanitized screenshots as evidence
6. Documented findings, discrepancies, and lessons learned

Vulnerability counts were **not aggregated** across tools. Instead, results were compared to highlight how different scanners surface different risks.

---

## Key Findings

- Hardened images consistently showed **significantly reduced vulnerability counts**
- Many hardened images **do not include shells or common utilities**, preventing interactive access
- Runtime hardening effectively limits post-exploitation options
- Different scanners reported different CVE totals for the same image, reinforcing the need for multi-tool analysis
- Security improvements often introduce operational tradeoffs that must be understood and documented

---

## Evidence & Screenshots

All screenshots included in this repository have been **sanitized** to remove:

- Hostnames
- Usernames
- Local paths
- System identifiers
- Any personally identifiable information

Screenshots are provided strictly to demonstrate tooling output and behavioral differences between images.

---

## Cleanup & Cost Management

All Docker images, containers, and local artifacts can be safely removed after review.
See **cleanup.md** for exact cleanup commands and validation steps.

---

## Lessons Learned

Key takeaways from this project are documented in **lessons-learned.md**, including:

- Scanner discrepancies and interpretation
- Security vs usability tradeoffs
- Why reduced functionality is often a deliberate security control
- How hardened images change incident response assumptions

---

## Final Notes

This project is intentionally scoped to demonstrate **security reasoning**, not just tool usage.
It reflects how container security is evaluated in real environments: with evidence, tradeoffs, and clear documentation.

