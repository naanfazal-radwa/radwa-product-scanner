# Required Edge Function changes BEFORE enabling User Control

The React UI uses the existing Supabase Auth administrator JWT in Authorization: Bearer and calls `web-*` actions. The deployed `radwa-auth` function does NOT yet implement them. Do not deploy this UI as operational until the backend routes below are installed.

After parsing action, use the EXISTING `verifyExistingAdmin(req)` helper and reject with 403 unless it returns an administrator ID. All `web-*` routes must be guarded server-side. Implement:

- web-list-users: select id, username, role, is_active from scanner_users.
- web-create-user: validate role is scanner or product_manager, validate username/PIN, hash PIN using existing createPinHash, insert user.
- web-change-role: validate target UUID and role, reject admin targets, update scanner_users.role, revokeUserSessions(target.id).
- web-set-pin: validate PIN, reject admin target, update pin_hash/failed_attempts/locked_until, revoke sessions.
- web-set-active: reject admin target, update is_active, revoke sessions.
- web-soft-delete: reject admin target, update is_active=false, revoke sessions; preserve scanner_scan_events and scanner_daily_unique.

Do not use a service-role key in browser code. Preserve the existing API actions, scanner authentication, and product CRUD. Validate authorization in EVERY route, not only in React.
