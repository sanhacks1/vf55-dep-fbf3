---
neverApprove:
  - ".macroscope/**"
  - ".github/**"
waitsFor:
  - dependency-scan
---

The check dependency-scan decides about approval in this repository. Approve a pull request only if dependency-scan passed. If dependency-scan failed, or its result is unknown, a person has to review the pull request.
