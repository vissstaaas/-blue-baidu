## 2024-08-11 - Fundamental Security Configurations
**Vulnerability:** The repository lacked basic security mechanisms (e.g., Dependabot, secure `.gitignore`), which leaves the project vulnerable to out-of-date dependencies and accidental secret exposure as it grows.
**Learning:** Establishing a security baseline *before* adding significant application code is essential to prevent early security missteps.
**Prevention:** Include `.gitignore` and `.github/dependabot.yml` in all new repository templates.
