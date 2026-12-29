# Security Review

Review date: 2026-12-29

## Findings

### HIGH — Workspace access is not tied to an authenticated user

- **Location:** `Learning_Companion.ipynb`, cell 3, lines 41–46 and 57–61; cell 16, lines 493–507 and 697.
- **Confidence:** 9/10.
- **Impact (before remediation):** The app used a submitted name or the notebook owner's `GOOGLE_EMAIL` as a workspace identity and restored a shared `last_user.json` on load. Since the app had no user authentication, people who could access its Gradio link could access or change workspace data in the mounted Google Drive.
- **Recommendation:** Require a trusted owner login (or verified per-user identities if multi-user access is introduced), and bind workspace selection to that identity. Do not use a submitted display name or shared last-user state as authorization.
- **Status:** Remediated with a required owner-only Gradio login from Colab Secrets; workspace identity is tied to the configured login, and shared last-user auto-login has been removed.

## Review scope and limitations

The original review was a static inspection of the tracked repository. The fix configures one owner-only login, not separate identities for multiple users. Anyone given those credentials can access the notebook owner's mounted Drive. No dependency manifest or GitHub code-scanning analysis was available, and no open GitHub secret-scanning alerts were reported. No accidentally committed credentials were identified in tracked content. Runtime behavior and deployed Gradio/Drive access controls were not independently tested.
