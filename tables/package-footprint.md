## Package Footprint Comparison

### Node.js Images
- The standard Node.js image includes a broader OS userland and development utilities.
- The hardened Node.js image significantly reduces installed packages to runtime essentials only.

### NGINX Images
- The standard NGINX image includes additional utilities not strictly required for serving traffic.
- The hardened NGINX image limits packages to those required for operation.

### Observation
Reducing installed packages decreases potential vulnerability exposure and limits what an attacker could leverage if a container is compromised.
