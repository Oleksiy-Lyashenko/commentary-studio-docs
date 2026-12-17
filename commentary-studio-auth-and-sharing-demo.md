# Commentary Studio — Authentication & Sharing

**Tickets:** GAMGENAI-2405 — JWT authentication and Draft authorization  
GAMGENAI-2406 — Admin shares a commentary

**Purpose:** Individual user accounts, isolated commentaries, and controlled collaboration without duplicating documents.

> This overview describes the combined implementation. Where the original 2405 behavior differs from 2406, the latest 2406 behavior is shown.

## 1. Authentication & Session Management (2405)

- Each user signs in with an individual email and password.
- User accounts and bcrypt password hashes are stored in PostgreSQL (`users`).
- The backend issues a signed JWT. The frontend stores it in `localStorage` and attaches it as a Bearer token to protected API requests.
- Protected API routes require a valid token. Invalid, expired or revoked tokens return `401 Unauthorized`.
- The user's name is displayed in the application. Users can sign out at any time.

### JWT configuration

| Setting | Implementation |
| --- | --- |
| Signing | PyJWT, HS256, configured signing secret |
| Required claims | `sub`, `exp`, `iat`, `jti`, `iss`, `aud`, `auth_time`, `tv` |
| Idle timeout | 30 minutes (`ACCESS_TOKEN_IDLE_TTL_SECONDS`) |
| Absolute session limit | 8 hours (`SESSION_ABSOLUTE_TTL_SECONDS`) |
| Token renewal | Sliding expiration via `X-Refreshed-Token` |
| Background requests | Requests marked `X-Background-Request: 1` do not extend the idle window |
| Logout / revocation | `users.token_version` |

The backend refreshes the JWT on eligible successful authenticated responses. The frontend replaces its current token with the refreshed one. The original `auth_time` is preserved, so an active session cannot extend beyond eight hours.

On logout, the backend increments the user's `token_version`. Previously issued tokens no longer match the stored version and are rejected on subsequent authentication checks, across backend replicas. Logout therefore invalidates all sessions for that user.

```mermaid
flowchart LR
    A["Login"] --> B["Validate credentials"]
    B --> C["Issue JWT"]
    C --> D["Browser localStorage"]
    D --> E["Protected API request"]
    E --> F["Validate JWT + token version"]
    F --> G["Check resource permissions"]
    G --> H["Response"]
```

## 2. Authorization & Commentary Sharing (2406)

Authorization is enforced by the backend using resource ownership, sharing records and user roles. The UI reflects the permissions returned by the API.

### Access model

| Action | Owner | Admin* | Shared user** | Other user |
| --- | :---: | :---: | :---: | :---: |
| View an owned Draft | Yes | Yes | Yes | No |
| Edit an owned Draft | Yes | No | Yes | No |
| Publish an owned Draft | Yes | No | Yes | No |
| Share a Draft | Yes | Yes | No | No |
| Revoke sharing | Yes | Yes | No | No |

\* Admin who does not own the Draft and has no separate edit grant.  
\** Recipient of a new share with edit access.

- Admins can view other users' Drafts and manage sharing. Their role alone does not grant edit access to Drafts with an owner.
- Owners can share their own Drafts. Recipients cannot reshare unless they independently qualify as an owner or admin.
- New shares always grant `edit` access. There is no permission selector in the share dialog.
- Self-sharing and sharing with the existing owner are rejected.
- Existing read-only shares remain read-only; permissions are not automatically elevated.
- Legacy Drafts without an owner are visible only to admins and recipients. Admins can edit and share these Drafts.

### Dashboard & Studio

- **My Commentaries:** one table with `All` (default), `Owned by me` and `Shared with me` filters.
- **Shared by [name]:** displayed below the template name.
- **Owner:** additional column for admins only.
- **View only:** read-only editor, decision controls hidden and chat disabled.
- **Share:** displayed when the backend returns `can_share = true`.

Sharing grants access to the existing Commentary rather than creating a copy.

## 3. Database & API

### Database model

| Table | Responsibility |
| --- | --- |
| `users` | User identity, credentials and `token_version` |
| `memberships` | User roles, including admin |
| `runs` | Generation run and its `owner_id` |
| `run_funds` | Individual fund Draft and current `working_text` |
| `commentary_versions` | Full snapshots of saved Commentary versions |
| `commentary_shares` | Access grants for a specific Draft and recipient |

A share is identified by the combination of `run_id`, `fund_slug` and `user_id`. The record also stores the permission and `shared_by` (who granted access).

```mermaid
flowchart TD
    U["users"] -->|membership| M["memberships: role"]
    U -->|owner_id| R["runs"]
    R -->|run_id| F["run_funds: working_text"]
    F --> V["commentary_versions: content"]
    F --> S["commentary_shares"]
    U -->|recipient / sharer| S
```

The diagram represents logical relationships, not the complete physical database schema.

### Main API operations

| Method & endpoint | Responsibility |
| --- | --- |
| `POST /api/auth/login` | Validate credentials and issue JWT |
| `POST /api/auth/logout` | Increment `token_version` and revoke previous tokens |
| `GET /api/runs` | Return accessible rows with `relation`, `shared_by` and admin-only `owner` |
| `PUT /api/runs/{run_id}/funds/{fund_slug}/shares` | Share a Draft with a recipient using `{email}` |
| `GET /api/runs/{run_id}/funds/{fund_slug}/shares` | List sharing records |
| `DELETE /api/runs/{run_id}/funds/{fund_slug}/shares/{user_id}` | Revoke a recipient's access |

Draft responses also include `access` and `can_share`. Roles and ownership are resolved on the backend, not trusted from the frontend.

**HTTP errors:** `400` invalid sharing operation; `401` missing, invalid or revoked token; `403` insufficient access; `404` resource or recipient not found.

## 4. Live demo

Use three separate browser profiles: an owner, a regular recipient and an admin. Use test accounts and a non-sensitive test Draft.

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Open the dashboard without signing in | Redirected to login |
| 2 | Sign in as the owner | User name and accessible Commentaries are displayed |
| 3 | Open the same private Draft as the recipient before sharing | Draft is absent from the recipient's list; direct access is forbidden |
| 4 | As the owner, share the Draft using the recipient's email | Edit access is granted; no permission selector |
| 5 | Refresh the recipient's dashboard | Draft appears under **Shared with me**, with **Shared by [name]** |
| 6 | Open and edit the shared Draft | Editing is allowed; Share button is absent |
| 7 | Sign in as admin and open another user's owned Draft | Owner column is visible; Draft is **View only**, with Share available |
| 8 | Open a legacy Draft without an owner as admin | Editing and sharing are available |
| 9 | Revoke the recipient's share and refresh | The Draft is no longer accessible to that recipient |
| 10 | Sign out in one tab and refresh another authenticated tab of that user | Redirected to login; previous token is rejected |

## 5. Verification & deployment notes

The PR descriptions report the following test results:

| Test suite | 2405 | 2406 |
| --- | ---: | ---: |
| Backend | 474 passed | 504 passed |
| Frontend | 424 passed | 462 passed |
| DB migrator | 73 passed | 35 passed |
| Core / core store | 397 passed | 181 passed |
| Worker | 101 passed | Not reported |

The two reports cover different revisions and may cover different test scopes. They also report manual verification against DEV PostgreSQL and in the browser. The 2406 report notes pre-existing backend coverage and lint findings on `develop`; frontend lint and production build are reported as clean. These are reported results, not an independent rerun or confirmation of deployment.

**Migrations:** V013 adds `users.token_version` and the sharing table; V014 adds `commentary_shares.shared_by`. The table was originally named `draft_shares`. V013/V014 were edited in place, so environments that already applied the earlier versions require an approved schema and migration-history reconciliation before deploying code that reads `commentary_shares`. The PR reports this was done on DEV/develop; verify separately for other environments.

### Known limitations / follow-up

- JWT storage in `localStorage` is a known XSS-related risk. Review secure token storage and corporate SSO before productionization.
- The 2405 PR documents the exclusion of marked background requests from token renewal. Verify that every polling/SSE reconnect path is correctly marked and that already-open SSE streams stop sending protected data after session expiration or access revocation.
- Full tenant isolation, login rate limiting and access to shared configuration resources require separate security review, as identified in the earlier implementation notes.
- Legacy Commentary Types and Drafts follow different access rules. The 2406 change restricts ownerless Drafts; it does not establish a corresponding change to legacy Type visibility.

**References within the repository:** ADR 040, ADR 041 (`docs/adr/041-admin-draft-sharing.md`), `GLOSSARY.md`, `docs/service-architecture.md`, `openapi.json`, `api-types.ts`.
