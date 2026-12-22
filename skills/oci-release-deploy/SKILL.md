---
name: oci-release-deploy
description: Build and verify Linux amd64 container release bundles with an installer and Ansible deployment.
---

# oci-release-deploy

1. Read the project release contract and inventory required services, image tags, platform and target host prerequisites.
2. Build for linux/amd64. Export images with the compose manifest, versioned installer, Ansible assets and checksums. Exclude credentials and local runtime data.
3. Verify checksums and image architecture. Exercise installation on a clean test target and check service health. Deploy only to the explicitly selected environment and report rollback steps.
