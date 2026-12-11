# Docker Security

A working index for the `10-security` learning directory.

**Status:** Initial draft set. The 90 topic files are intentionally added first; review, deduplication, command validation, and expansion will happen iteratively.

## Learning sections

### 01–07 — Security Fundamentals
- [01-docker-security-overview.help](./01-docker-security-overview.help)
- [02-docker-attack-surface.help](./02-docker-attack-surface.help)
- [03-container-isolation.help](./03-container-isolation.help)
- [04-container-vs-vm-security.help](./04-container-vs-vm-security.help)
- [05-linux-security-primitives.help](./05-linux-security-primitives.help)
- [06-root-vs-non-root.help](./06-root-vs-non-root.help)
- [07-defense-in-depth.help](./07-defense-in-depth.help)

### 08–15 — User & Permission Security
- [08-user-namespace.help](./08-user-namespace.help)
- [09-userns-remap.help](./09-userns-remap.help)
- [10-rootless-docker.help](./10-rootless-docker.help)
- [11-docker-socket-security.help](./11-docker-socket-security.help)
- [12-group-docker-security.help](./12-group-docker-security.help)
- [13-container-user.help](./13-container-user.help)
- [14-read-only-rootfs.help](./14-read-only-rootfs.help)
- [15-file-permissions.help](./15-file-permissions.help)

### 16–24 — Linux Kernel Security
- [16-linux-capabilities.help](./16-linux-capabilities.help)
- [17-cap-add.help](./17-cap-add.help)
- [18-cap-drop.help](./18-cap-drop.help)
- [19-no-new-privileges.help](./19-no-new-privileges.help)
- [20-seccomp.help](./20-seccomp.help)
- [21-apparmor.help](./21-apparmor.help)
- [22-selinux.help](./22-selinux.help)
- [23-privileged-mode.help](./23-privileged-mode.help)
- [24-device-access-security.help](./24-device-access-security.help)

### 25–34 — Container Runtime Security
- [25-security-opt.help](./25-security-opt.help)
- [26-read-only-container.help](./26-read-only-container.help)
- [27-tmpfs-security.help](./27-tmpfs-security.help)
- [28-mount-security.help](./28-mount-security.help)
- [29-pid-namespace-security.help](./29-pid-namespace-security.help)
- [30-network-namespace-security.help](./30-network-namespace-security.help)
- [31-ipc-namespace-security.help](./31-ipc-namespace-security.help)
- [32-container-resource-limits.help](./32-container-resource-limits.help)
- [33-ulimit-security.help](./33-ulimit-security.help)
- [34-pids-limit.help](./34-pids-limit.help)

### 35–45 — Image Security
- [35-image-security-overview.help](./35-image-security-overview.help)
- [36-image-inspect-security.help](./36-image-inspect-security.help)
- [37-image-history-security.help](./37-image-history-security.help)
- [38-image-digest.help](./38-image-digest.help)
- [39-image-signing.help](./39-image-signing.help)
- [40-image-verification.help](./40-image-verification.help)
- [41-image-vulnerability-scanning.help](./41-image-vulnerability-scanning.help)
- [42-image-sbom.help](./42-image-sbom.help)
- [43-image-provenance.help](./43-image-provenance.help)
- [44-base-image-security.help](./44-base-image-security.help)
- [45-image-supply-chain.help](./45-image-supply-chain.help)

### 46–52 — Dockerfile Security
- [46-dockerfile-user-security.help](./46-dockerfile-user-security.help)
- [47-dockerfile-secrets.help](./47-dockerfile-secrets.help)
- [48-dockerfile-copy-security.help](./48-dockerfile-copy-security.help)
- [49-dockerfile-add-security.help](./49-dockerfile-add-security.help)
- [50-dockerfile-minimal-images.help](./50-dockerfile-minimal-images.help)
- [51-dockerfile-dependency-security.help](./51-dockerfile-dependency-security.help)
- [52-dockerfile-security-best-practices.help](./52-dockerfile-security-best-practices.help)

### 53–59 — Secrets & Credentials
- [53-secrets-management-overview.help](./53-secrets-management-overview.help)
- [54-environment-variable-risks.help](./54-environment-variable-risks.help)
- [55-docker-secrets.help](./55-docker-secrets.help)
- [56-buildkit-secret-mounts.help](./56-buildkit-secret-mounts.help)
- [57-credential-management.help](./57-credential-management.help)
- [58-secrets-rotation.help](./58-secrets-rotation.help)
- [59-secrets-leak-prevention.help](./59-secrets-leak-prevention.help)

### 60–67 — Network Security
- [60-network-isolation.help](./60-network-isolation.help)
- [61-network-segmentation.help](./61-network-segmentation.help)
- [62-port-exposure-security.help](./62-port-exposure-security.help)
- [63-bind-address-security.help](./63-bind-address-security.help)
- [64-host-network-security.help](./64-host-network-security.help)
- [65-container-communication-security.help](./65-container-communication-security.help)
- [66-docker-network-access-control.help](./66-docker-network-access-control.help)
- [67-dns-security.help](./67-dns-security.help)

### 68–75 — Docker Compose Security
- [68-compose-user-security.help](./68-compose-user-security.help)
- [69-compose-capabilities.help](./69-compose-capabilities.help)
- [70-compose-security-opt.help](./70-compose-security-opt.help)
- [71-compose-read-only.help](./71-compose-read-only.help)
- [72-compose-secrets.help](./72-compose-secrets.help)
- [73-compose-network-isolation.help](./73-compose-network-isolation.help)
- [74-compose-resource-limits.help](./74-compose-resource-limits.help)
- [75-compose-security-hardening.help](./75-compose-security-hardening.help)

### 76–83 — Auditing & Hardening
- [76-docker-security-audit.help](./76-docker-security-audit.help)
- [77-docker-bench-security.help](./77-docker-bench-security.help)
- [78-docker-daemon-security.help](./78-docker-daemon-security.help)
- [79-daemon-json-security.help](./79-daemon-json-security.help)
- [80-docker-api-security.help](./80-docker-api-security.help)
- [81-tls-docker-daemon.help](./81-tls-docker-daemon.help)
- [82-docker-hardening-checklist.help](./82-docker-hardening-checklist.help)
- [83-cis-docker-benchmark.help](./83-cis-docker-benchmark.help)

### 84–90 — Testing & Incident Response
- [84-security-inspect.help](./84-security-inspect.help)
- [85-security-events.help](./85-security-events.help)
- [86-container-escape-concepts.help](./86-container-escape-concepts.help)
- [87-container-security-misconfiguration.help](./87-container-security-misconfiguration.help)
- [88-security-scanning-workflow.help](./88-security-scanning-workflow.help)
- [89-security-lab.help](./89-security-lab.help)
- [90-security-incident-response.help](./90-security-incident-response.help)

## Review policy
- Verify commands against the target Docker Engine, Compose, Linux distribution, and kernel version.
- Separate Linux-only, Swarm-only, BuildKit-only, and third-party-tool examples.
- Replace placeholders before execution; use a disposable lab for experiments.
- Remove duplicate coverage only after comparing the actual content and intended learning outcome.
- Add official references, expected output, troubleshooting, and hands-on exercises during review.
