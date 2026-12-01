# Security Policy

## Supported Versions

Security fixes and advisories are actively maintained for the current release line of **RustStorFS** and its official open-source integrations (`manila-driver`, `deploy`, `bench`):

| Version | Supported |
| :--- | :---: |
| `v1.3.x` (Latest) | :white_check_mark: |
| `< v1.3.0` | :x: |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

To report a security issue privately, email:

- **Primary:** `security@ruststorfs.com`
- **Fallback:** `contact@ruststorfs.com`

Please include as much of the following detail as possible to help us reproduce and remediate quickly:

- Affected repository, component, or protocol (e.g., `manila-driver`, `deploy`, `ruststorfs-csi`, Opaque HMAC Tickets, Virtual Inode Jailing, WORM Retention Lock, S3/pNFS/FUSE gateways)
- Version / commit hash and environment details (Linux kernel, Kubernetes / OpenStack Manila version)
- Step-by-step reproduction instructions or proof-of-concept
- Estimated impact (e.g., tenant escape, path traversal, privilege escalation, authentication bypass, data corruption, DoS)

## Response Timeline

- **Acknowledgment:** Within **48 hours** of receipt
- **Triage & Assessment:** Within **5 business days**
- **Remediation & Disclosure:** Coordinated disclosure once a fix or mitigation is available, with credit to the reporter if desired

Thank you for helping keep RustStorFS and its AI & cloud-storage ecosystem secure.
