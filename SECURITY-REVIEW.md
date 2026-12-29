# Security Review

Review date: 2026-12-29

## Findings

### HIGH — Workspace access is not tied to an authenticated user

- **Location:** `Learning_Companion.ipynb`, cell 3, lines 41–46 and 57–61; cell 16, lines 493–507 and 697.
- **Confidence:** 9/10.
- **Impact:** The app uses a submitted name or the notebook owner's `GOOGLE_EMAIL` as a workspace identity and restores a shared `last_user.json` on load. Since the app has no user authentication, people who can access its Gradio link may be able to access or change workspace data in the mounted Google Drive.
- **Recommendation:** Require a verified per-user identity before granting workspace access, and scope workspace selection to that identity. Do not use a submitted display name or shared last-user state as authorization.

## Review scope and limitations

The review was a static inspection of the tracked repository. No dependency manifest or GitHub code-scanning analysis was available, and no open GitHub secret-scanning alerts were reported. No accidentally committed credentials were identified in tracked content. Runtime behavior and deployed Gradio/Drive access controls were not independently tested.
