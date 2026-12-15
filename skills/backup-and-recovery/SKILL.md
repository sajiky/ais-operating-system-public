---
name: backup-and-recovery
description: "Use for authorized on-demand portable backup, release reconciliation or isolated recovery. Do not create a schedule or restore over production without authority."
---

# Backup and Recovery

**Skill revision v1.0.** Follow newer verified owner directions and all applicable tool and approval rules. This skill does not grant permissions.

For requested on-demand backup or recovery, check exact identity, scope, release and source inventory before exporting. Capture manifest, skills, references, templates, scripts, assets, non-secret configuration and known dependencies. Exclude secrets and unnecessary third-party data. Preserve historical releases and create versioned portable copies in approved destinations, preferably including a separate user-controlled copy. Record hash, recovery steps, reconnection requirements, source and verified path. A second copy under the same platform or account is not necessarily independent.

Read back, compare file inventory and content, and verify offline extraction or a reversible isolated restore. No duplicate production plugin, reinstall or overwrite unless authorized. Keep backup proof distinct from installation and runtime checks. If backup is incomplete, show the verified artifact and exact missing destination/file; do not substitute a summary. Do not create scheduled backups unless authorized separately.
