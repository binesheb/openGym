# openGym — Security Remediation Register

**Review date:** 2026-12-14  
**Scope:** Default-branch repository content and selected server/deployment files. No runtime assessment or host inspection. This is not a certification or penetration-test report.

## OG-SEC-001 — High — runtime session and Web Push signing material committed to Git
- **Status:** OPEN — exposed credentials require owner-led incident response.
- **Confidence:** High.
- **Evidence:** `data/secret` is a tracked 64-character file. `data/vapid.json` is a tracked JSON file containing a VAPID private-key field. `api/server.js` loads `DATA_DIR/secret` as the HMAC session-signing key (around line 34) and loads `DATA_DIR/vapid.json` as the Web Push VAPID key pair (around line 56). The same server code generates these files locally with restrictive file modes only when absent; those modes do not protect credentials already published in Git history.
- **Impact / affected assets:** The session-signing key can enable forged session cookies for affected deployments that use this value. The VAPID private key can permit unauthorized push signing/impersonation. Any self-hosted instance copied from this repository may have reused the committed material.
- **Mapping:** CWE-798, CWE-321; NIST SSDF PW.4; OWASP Secrets Management guidance.
- **Required remediation (do not perform silently):**
  1. Treat both values as compromised. The repository owner must assess whether either value has been deployed or reused.
  2. Generate and deploy a new session secret and new VAPID key pair through the supported provisioning process; plan for session invalidation and push-subscription re-registration as applicable.
  3. Remove the files from the current tracked tree and add explicit ignore rules for `/data/secret` and `/data/vapid.json`.
  4. Coordinate Git-history rewriting if appropriate, recognizing that clones, forks, caches and existing refs may retain old values. History rewriting does not replace rotation.
  5. Review repository access, deployment logs and any use of the exposed values; document incident disposition.
- **Verification criteria:** current tree contains no live secret/key material; repository secret scanning passes; fresh install generates local-only files with restrictive permissions; old session signatures fail after rotation; new VAPID notifications work with regenerated subscriptions; deployment/restore runbooks describe safe key recovery.
- **Residual risk:** Existing clones/forks/caches may retain the old values; deployed instances may continue using them until owner-led rotation is completed.

## Review limitations
No secret value is reproduced here. This review did not inspect external deployments, GitHub forks/caches, production logs, or execute key rotation. No credentials were rotated and no data was deleted.