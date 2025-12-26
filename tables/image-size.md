## Image Size Comparison

| Image | Type | Size |
|------|------|------|
| node:20 | Standard | 414 MB |
| node:hardened | Hardened | 30.5 MB |
| nginx:latest | Standard | 62.6 MB |
| nginx:hardened | Hardened | 4.3 MB |

### Observation
Docker Hardened Images were consistently smaller than their standard counterparts, indicating a reduced package footprint and fewer layers.

Smaller image size correlates with reduced attack surface and faster deployment times.
