# vboard Changelog

A detailed record of the last 10 commits in `vboard`, summarizing what is working, what changed, and why—styled after the [Neon changelog](https://neon.com/docs/changelog).

---

### Nov 13, 2026 – Database connection recovery

**Resilience against failed and dead database connections**

Merged PR #28 (`e71000a`), containing `a30ef9c`, to ensure `vboard` recovers cleanly from failed or dead database connections rather than leaving requests stuck or failing until a restart.

#### Fixes & improvements
- **Database (`a30ef9c`, `e71000a`):** Added recovery logic for failed and dropped database connections.

---

### Nov 12, 2026 – Question builder editing fix, flexible roll-number validation, and core feature merges

**Roll numbers now accept any division letter across every department**

Merged PR #27 (`b2be4a3`) to fix roll-number validation. Initially updated to accept division `C` for every department (`e28e77b`), and then broadened so any division letter is accepted (`4c1f5d3`), eliminating false rejections during registration.

**Core feature PRs landed on `main`**

Three major feature pull requests were merged on the same day, bringing the end-to-end registration flow, media storage support, and update email delivery into `main`, alongside fixes to the question builder editor.

#### Fixes & improvements
- **Editor (`c523c73`, `4727fbd`):** Merged PR #20 (`fix/question-builder-editing`) into `main` to resolve question builder editing issues.
- **Validation (`b2be4a3`, `4c1f5d3`, `e28e77b`):** Relaxed roll-number division validation from fixed letters to accept any division letter across all departments.
- **Email (`8fcdc04`):** Merged PR #26 (`feat/updates-email`) for sending update emails.
- **Storage (`4560287`):** Merged PR #25 (`feat/media-storage`) for media storage support.
- **Registration (`80057ea`):** Merged PR #24 (`feat/registration-flow`) for the registration workflow.
