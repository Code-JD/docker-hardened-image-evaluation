# Phase 2 – Container Security Findings

## Tools Used
- Trivy (vulnerability scanning)
- Syft (SBOM generation)
- Grype (SBOM-based CVE detection)

## Images Tested
- nginx:latest
- nginx hardened
- node:20
- node hardened

## Summary of Findings
Hardened images consistently showed a significant reduction in total vulnerabilities and removed interactive binaries, limiting runtime inspection and potential post-exploitation activity.

## Key Observations
- Hardened images removed shells and common utilities
- CVE count reduction across all severity levels
- Runtime execution limited to application processes only

## Risk Tradeoffs
While hardened images reduce attack surface, they increase operational complexity during debugging and incident response.

## Conclusion
Docker Hardened Images demonstrate measurable security improvements suitable for production environments where immutability and least functionality are prioritized.
