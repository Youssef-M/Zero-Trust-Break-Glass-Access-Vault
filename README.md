# Zero-Trust Break-Glass Access Vault (`x_1904325_zero_t_0`)

An enterprise ServiceNow Scoped Application designed to govern temporary, emergency ("break-glass") privileged access using Zero-Trust security, automated approval workflows, and event-driven auditing.

## Architecture Highlights
- **Data Model & Role Hierarchy:** Custom `break_glass_request` table (`BGV0001000+`) with 5 lifecycle states (`Draft`, `Pending Approval`, `Active`, `Expired`, `Revoked`) and 3-tier role inheritance (`.admin` > `.approver` > `.user`).
- **Zero-Trust Security (ACLs):** Scripted row/field ACLs restricting record reads to the requester or approvers (`gs.getUserID()`), locking status updates to `.approver`, and limiting deletes to `.admin`.
- **Performance-Optimized Client Guardrails:** Display Business Rule (`GlideAggregate` + `g_scratchpad`) paired with `onLoad`/`onSubmit` Client Scripts to prevent duplicate active sessions and block past expiration dates without synchronous server round-trips.
- **Automated Approval Engine:** Flow Designer main flow running as System User with reusable Subflow activation and automatic revocation on rejection.
- **Event-Driven Operations & Compliance:** Custom registered event (`session.activated`) queued post-commit via After Business Rule, triggering an asynchronous Script Action audit log (`syslog_app_scope`), HTML email alerts (`${URI_REF}`), a UTC `GlideDateTime()` scheduled auto-expiration job, and a role-secured System Properties UI module.

## How to Install in a ServiceNow PDI
1. Open **System Applications > Studio** in your ServiceNow instance.
2. Select **Import From Source Control**.
3. Enter this repository URL and import scope `x_1904325_zero_t_0`.
