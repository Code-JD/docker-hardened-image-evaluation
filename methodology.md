## Phase 1 – Image Selection & Baseline

This phase establishes a baseline comparison between standard Docker images and Docker Hardened Images.

Images selected:
- Node.js (standard vs hardened)
- NGINX (standard vs hardened)

The goal is to compare:
- Image size
- Package footprint
- Default runtime behavior

All images were pulled directly from Docker-controlled registries.

## Phase 2 – Static Image Analysis

Phase 2 focused on evaluating the security posture of Docker images *before runtime* by analyzing image size, package footprint, and known vulnerabilities.

The goal was not to identify zero-day exploits, but to compare how Docker Hardened Images reduce attack surface relative to standard base images.

### Tools Used
- Trivy (vulnerability scanning)
- Syft (software bill of materials generation)
- Grype (secondary vulnerability validation)

All tools were installed using official vendor-maintained installation methods.

### Scope
- Images were pulled directly from Docker registries.
- Only images running locally were analyzed.
- No exploitation or modification of images was performed.

### Key Evaluation Areas
- Image size and surface area
- Installed package count
- Known CVE exposure and severity distribution

This phase establishes a baseline for understanding how hardening affects container risk before execution.

