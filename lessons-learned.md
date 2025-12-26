## Vulnerability Scanning Is Context, Not Truth

Running multiple scanners (Trivy and Grype) against the same images produced different vulnerability counts and severity distributions.

This reinforced that vulnerability scanners are not authoritative sources of truth, but lenses through which risk is viewed. Differences stem from distinct vulnerability databases, dependency resolution methods, and severity classifications.

Security decisions should be based on trends, relative risk reduction, and corroboration across tools—not raw CVE counts alone.

## Hardened Images Reduce Attack Surface, Not Responsibility

Docker Hardened Images significantly reduced vulnerability exposure and removed non-essential packages, shells, and utilities.

However, hardened images do not eliminate risk entirely. Vulnerabilities can still exist due to upstream dependencies, and insecure runtime configurations can reintroduce risk.

Hardening improves default posture but does not replace patching, monitoring, or operational security controls.

## Removing Utilities Is a Security Control

Hardened images intentionally excluded common binaries such as `whoami`, `id`, and shell interpreters.

While this limits interactive inspection and debugging, it meaningfully reduces post-exploitation capability by removing tools an attacker could otherwise leverage.

This tradeoff highlights that reduced usability is often an intentional and effective security decision.

## Secure Defaults Matter More Than Perfect Enforcement

Hardened images enforced safer defaults, such as non-root execution and minimal filesystem access.

However, explicit operator actions (e.g., forcing root execution or adding capabilities) can still override these defaults.

This demonstrated that container security relies on layered controls and operator discipline, not absolute prevention mechanisms.

## Runtime Behavior Is as Important as Static Analysis

Static vulnerability scanning provided insight into potential exposure, but runtime testing revealed how containers behave when executed and misused.

Differences in identity, filesystem access, and available binaries had a direct impact on real-world exploitability.

Evaluating both static and runtime behavior provided a more complete understanding of container risk.

## Tooling Output Must Be Interpreted, Not Copied

Scanner output can be verbose and overwhelming, and not all findings carry equal risk.

Interpreting results—rather than blindly reporting them—was essential to identifying meaningful security improvements and avoiding misleading conclusions.

This project reinforced that security tooling supports analysis but does not replace engineering judgment.

## Sanitization Is Part of Security Work

All screenshots and outputs were sanitized to remove usernames, hostnames, local paths, and environment-specific identifiers.

Practicing proper sanitization ensured that evidence could be shared publicly without leaking sensitive or personal information.

Responsible disclosure and documentation hygiene are critical components of professional security work.

## Security Tradeoffs Must Be Documented

Hardened images improved security posture at the cost of operational visibility and ease of debugging.

Documenting these tradeoffs was essential to understanding when hardened images are appropriate and what additional processes may be required in production environments.

Security decisions are rarely free—they must be justified, communicated, and revisited over time.

## Final Reflection

This lab demonstrated that effective container security is not achieved through a single tool or control.

Meaningful risk reduction comes from combining hardened defaults, vulnerability analysis, runtime evaluation, and clear documentation of limitations and tradeoffs.

The most valuable outcome of this project was not the tooling output, but the security reasoning developed through deliberate analysis and comparison.

