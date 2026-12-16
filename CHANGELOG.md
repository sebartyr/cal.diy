# Changelog

All notable changes to the `cal.diy` fork are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this fork
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Upstream (Cal.com) tracks
its own versioning under `v6.x`; the fork moves to `v7.x` to mark its independent line.

## [8.6.3] — 2026-12-16

Security release: patches published advisories in Next.js and in dependencies.
The web app is affected by the Next.js ones, so upgrading is recommended.

### Security

- **`next` 16.5.2** for the web app, 15.5.31 for `apps/docs` and
  `example-apps/credential-sync`: 5 high and 3 moderate advisories, including
  a cross-site scripting flaw through `<Link>` targets and denials of service
  on self-hosted servers. There is no 16.4.x backport (#186).
- **`dompurify` 3.5.1** (`SAFE_FOR_TEMPLATES` bypasses),
  **`http-proxy-middleware` 2.0.12** (`Upgrade` crash, request smuggling) and
  **`ws` 7.5.15 / 8.23.2** (memory exhaustion) (#186).
- **`tar` 8.1.8** (extraction escapes, denial of service), with `node-gyp`
  13.2.0, and **`cross-spawn` 6.0.10 / 7.1.2** (command injection on
  Windows) (#186).
- **`css-what` 8.1.0**, `semver`, `terser`, `glob` 14 and `minimatch` 11 on
  their patched versions (#186).

### Changed

- `sharp` 0.35.6, the version `next` 16.5.2 asks for, so that a single copy is
  installed (#186).

### Upgrade notes

- `node-gyp` 13 needs Node.js 22.22.2+, 24.15+ or 26+. It only runs when a
  native module has no prebuilt binary; Node.js 20 is not supported there.

### Known issues

- `trigger.dev` 4.7.4 still pulls `minimatch` 10.2.x; its upgrade (#181) waits
  for its staging check.
- `glob` 7.2.3, used by Jest 29, has a moderate advisory only fixed in glob 14.

## [8.6.2] — 2026-11-27

Silences a react-i18next warning logged on every App Router page.

### Fixed

- **"You will need to pass in an i18next instance by using initReactI18next"
  in the browser console.** `useLocale` called `useTranslation` without an
  instance on App Router pages; it now hands over the App Router's own
  instance and namespace, without suspending. Translations were never
  affected (#185).

## [8.6.1] — 2026-11-27

Fixes the v8.6.0 deploy on Clever Cloud, where every signed-in page failed.
The 8.6.0 GitHub release is withdrawn, tag included, and this one is the
reference for everything since 8.5.1.

### Fixed

- **Every tRPC call returned 500 after deploying v8.6.0** (`LRUCache is not a
  constructor`). With `PRUNE_DEV_DEPENDENCIES=true`, the post-build prune left
  out `@calcom/feature-auth`, so the root `lru-cache` dropped from 9.0.3 to 6.0.0
  and session lookups broke. The prune now keeps `packages/features/*` and
  `@calcom/emails` too (#184).

## [8.6.0] — 2026-11-27

Team event types now show each host's hours, and the last i18next advisory
is closed.

### Added

- **Preview each host's hours in team event types.** In the Availability tab
  of a team event type that uses host schedules, every host has a "Show hours"
  toggle with a read-only view of the selected schedule: hours per weekday and
  time zone. A failed lookup shows an error instead of an empty week, and the
  toggle announces the host and its state to screen readers (#182).

### Fixed

- **A teammate's schedule without its own time zone showed the viewer's.**
  It now follows its owner's time zone; in the preview, the event type's time
  zone comes first, as for bookings. Your own schedules are unchanged (#182).

### Security

- **`i18next` 26.7.2** (`deepExtend` denial of service), with
  `react-i18next` 15.1.4 and `next-i18next` 15.4.3 (#183).

### Upgrade notes

- `GET` of another member's schedule (tRPC `viewer.availability.schedule.get`,
  API v2 schedules) now returns the owner's time zone when the schedule has
  none, and a new `isTimeZoneSet` field.
- `react-i18next` stays on 15.1.4: later versions need `@types/react` ≥ 18.2.8.

### Known issues

- `trigger.dev` 4.7.4 still pulls `minimatch` 10.2.x; the 4.8.10 upgrade
  (#181) waits for its staging check.

## [8.5.1] — 2026-11-27

Dependency patches from a `yarn npm audit` pass. The web app itself was not
affected: it already runs `next` 16.4.6.

### Security

- **`next` 15.5.29** for `apps/docs` and `example-apps/credential-sync`
  (SVG image optimization bypass, Edge HttpOnly cookie exposure, cross-client
  response injection) (#180).
- **`glob` 14.0.6** for `@nestjs/cli`, `@sentry/bundler-plugins` and
  `lingo.dev` (AbortSignal cancellation bypass) (#180).
- **`minimatch` 11.0.9** for API Extractor, Vue language core, ts-morph and
  `lingo.dev` (globparts denial of service) (#180).

### Known issues

- `trigger.dev` 4.7.4 keeps `minimatch` 10.2.x: its CLI uses `makeRe`, which
  minimatch 11 removed. `trigger.dev` 4.8.6 drops the dependency; that upgrade
  comes in its own release.
- `i18next` 23.2.3 (`deepExtend` denial of service) needs a migration to
  i18next 26+ and is planned separately.

## [8.5.0] — 2026-11-27

Pending team invites are now visible from every page, and the invite email
always carries a usable link.

### Added

- **Banner for pending team invites.** Invites to join a team only showed up
  in `/settings/teams`. A banner at the top of every page now says how many
  are waiting and links to that page; it goes away once they are accepted or
  declined. Organization invites aren't counted, since that page doesn't list
  them (#179).

### Fixed

- **The team invite email had no visible link outside its button.** The email
  now shows the join link in plain text under the button and has a plain-text
  part with the link (it was empty). It is sent in the invitee's language
  instead of always English (#179).

## [8.4.6] — 2026-11-21

Security hardening from the rest of the 2026-11-20 audit, plus a fix for the
"app disabled" email.

### Security

- **Scheduled webhooks no longer reach internal addresses.** Meeting started
  and ended webhooks were sent to the stored URL without the DNS check the
  other webhooks use, so a hostname re-pointed to an internal address was
  reached by the cron. Every send now re-resolves and checks the hostname
  (#165).
- **A booking uid no longer reveals the rest of its reschedule chain.** The
  public booking page gave any holder the previous and next bookings and the
  email of who rescheduled; only hosts get them now (#166). The booking
  details history only lists bookings the user can access (#167).
- **CSV exports neutralize spreadsheet formulas.** Values starting with `=`,
  `+`, `-`, `@`, tab or carriage return are prefixed with an apostrophe
  (#168).
- **`REQUIRE_2FA_FOR_ADMIN` now applies everywhere.** Ten tRPC handlers and
  the server-rendered admin pages checked the admin role only (#170, #171).
  Every admin page checks access itself instead of relying on the layout
  (#175).
- **API v2 OAuth clients.** `PermissionsGuard` requires the client secret
  with a client id (#169). The conferencing OAuth state is signed and its
  return URLs must be on the web app or an allowed redirect URI of the
  client; client authentication gives one answer for an unknown client and a
  wrong secret and compares secrets in constant time; `managed-users` is
  limited to admins and owners (#173). Role checks are cached 30 seconds
  instead of 5 minutes (#176).
- **Smaller fixes.** Lark and Feishu no longer log webhook secrets, and OAuth
  provider errors stay out of logs and redirect URLs (#172). Team feature
  checks need a session and access to the team, the flag list needs an admin,
  avatar prefill URLs pass the SSRF check, HSTS is sent on https and
  `X-Powered-By` is dropped (#174). The credential sync webhook only accepts
  AES-256-GCM keys (#176).

### Fixed

- **The "app disabled" email crashed** when a non-payment app used by an
  event type was disabled or uninstalled, so it was never sent (#178).

### Removed

- No-op organization and billing stubs in email verification (#177).

### Upgrade notes

- Zoom connections started before the upgrade fail on return; start them again.
- API v2 `GET /v2/conferencing/:app/oauth/auth-url` rejects `returnTo` /
  `onErrorReturnTo` outside the web app and the OAuth client's redirect URIs.
- The credential sync webhook rejects keys encrypted with the legacy CBC format.

## [8.4.5] — 2026-11-20

Security patch: reading a booking through API v2 now requires a relation to it.

### Security

- **API v2 no longer serves bookings to anonymous or unrelated callers.**
  `GET /v2/bookings/:bookingUid` (all versions) and
  `GET /v2/bookings/by-seat/:seatUid` returned a booking, with attendee names
  and emails, to anyone holding its uid. They now require an API key or access
  token whose user is the host, an attendee, or has access to the booking
  through its team; others get 401 (no credentials) or 403. Unknown uids still
  return 404. Public booking links (`/booking/:uid`) are unchanged (#164).

### Upgrade notes

- API v2 integrations that read single bookings without credentials must now
  send an API key or access token of a user related to the booking.

## [8.4.4] — 2026-11-20

Security patch from the 2026-11-20 audit, plus a CRM that no longer goes
silent when its installation is deleted.

### Security

- **Locking an account now ends its sessions.** Sign-in already refused
  locked accounts, but a session issued before the lock stayed valid for up to
  30 days on API routes and server-rendered pages, and could be extended
  through a session refresh or `useSession().update()`. All three now refuse a
  locked user, and locking an account drops its cached sessions. The session
  email can no longer be set by the browser (#162).
- **Booking uids and private links are unguessable.** They were derived from
  the host username, the slot and the creation time, so anyone could recompute
  a booking uid offline in about 60 000 guesses per minute and open the public
  booking page, or cancel it. They now come from a cryptographic random
  generator; the format is unchanged and existing links keep working (#163).

### Fixed

- **CRM stopped silently after its installation was deleted.** An event type
  keeps the CRM installation picked on its Apps tab; once that installation
  was deleted, bookings skipped the CRM without any log. When exactly one valid
  installation of the same app belongs to the event type's owner (the team for
  a team event, the user otherwise), it is now used instead; otherwise a
  warning asks to re-select the installation (#161).

### Changed

- **More logs around integrations** (#161): deleted installations (with the
  event types the uninstall hid), credentials marked invalid, and bookings for
  which the CRM created nothing are logged as warnings; created installations
  and CRM events at info level.

### Upgrade notes

- No migration, no new variable.
- Users whose account is locked are signed out within a minute of the lock.
- Not validated in a browser, against a real Pipedrive account, or by a full
  build or E2E run before release.

## [8.4.3] — 2026-11-20

Patch release: the bookings redesign follows its admin toggle, so the
reschedule history is reachable; the 2FA code after SSO sign-in becomes
opt-in; locked accounts can no longer sign in through SSO or a magic link;
unused feature flags are removed.

### Fixed

- **Bookings redesign ignored its admin toggle.** The bookings page only read
  per-user and per-team assignments of `bookings-v3`, so turning it on "for
  all users" in Settings → Admin → Features did nothing: clicking a booking
  opened its public page instead of the details panel, and the reschedule
  history added in 8.4.0 could not be reached (#159).
- **Locked accounts could sign in through SSO or a magic link.** Only
  email/password sign-in refused locked accounts. A locked Google, Azure AD,
  OIDC or SAML account without 2FA, and any locked account using a magic
  link, got a session. They are now refused with an "account locked" message
  (#158).

### Changed

- **No 2FA code after SSO sign-in by default.** Users who enabled 2FA were
  asked for their code again after Google, Azure AD, OIDC or SAML sign-in.
  This is now off by default (the identity provider handles MFA); set
  `SSO_TWO_FACTOR_ENABLED=true` to turn it back on. Admins are still asked
  when `REQUIRE_2FA_FOR_ADMIN=true` (#158).

### Removed

- **25 feature flags that no code reads** (`teams`, `webhooks`, `workflows`,
  `insights`, `calendar-cache`, …) are deleted, with their per-user and
  per-team assignments. Toggling them had no effect (#160).

### Upgrade notes

- One migration: it deletes the unused `Feature` rows listed in #160. No
  schema change.
- New optional variable `SSO_TWO_FACTOR_ENABLED`. When unset, SSO users with
  2FA stop being asked for their code after this deploy.
- With `bookings-v3` on, the bookings page switches to the redesign (details
  panel, calendar view) for every user.
- Not validated against a real identity provider, in a browser, or by a full
  build or E2E run before release.

## [8.4.2] — 2026-11-20

Patch release: fixes the API v2 build, which made the 8.4.0 deploy fail.

### Fixed

- **API v2 build.** The seated-booking query of API v2 lists every booking
  field by hand and is checked against the full booking model; it was missing
  the two columns added in 8.4.0, so `nest build` failed. Production stayed on
  8.3.5. 8.4.0 and 8.4.1 cannot be built: deploy 8.4.2 instead (#157).

### Upgrade notes

- No new migration. The 8.4.0 migrations most likely already ran during the
  failed deploy (they run before the build); they are additive and the
  database stays compatible with 8.3.5.

## [8.4.1] — 2026-11-20

Patch release: builds no longer print 14 esbuild warnings about the
`@calcom/platform-libraries` exports.

### Fixed

- **Ignored `types` export condition.** In each of the 14 entry points of
  `@calcom/platform-libraries`, the `types` condition came after `import` and
  `require`, so it was never selected and esbuild warned once per entry on
  every build. It is now listed first. Paths and the other conditions are
  unchanged, so runtime resolution is identical (#154).

### Upgrade notes

- No schema change, no migration, no data change. No new variable.
- Merged without a third-party review, at the maintainer's request.

## [8.4.0] — 2026-11-20

Minor release: a reschedule history in the booking details, and safer defaults
for new event types (24-hour notice, host confirmation required).

### Added

- **Reschedule history.** A booking that was rescheduled (on either side of
  the move) now has a History tab in its details panel. It lists every step of
  the reschedule chain, oldest first: the old and new slot, who rescheduled or
  asked for it, the reason and when. Existing bookings are covered; for older
  data, a reason later overwritten by a cancellation or a new reschedule request
  is shown as unknown, and old host requests show no date (#155).

### Changed

- **New event types require confirmation and 24 hours of notice.**
  `requiresConfirmation` now defaults to true and `minimumBookingNotice` to
  1440 minutes, for every creation path (web, API v2, onboarding). Existing
  event types keep their settings. Seated event types are created without
  confirmation through API v2 when no confirmation policy is given, and enabling
  seats through the `2024-04-15` API turns confirmation off, as the web UI does,
  since seats and confirmation are mutually exclusive (#156).
- The unused `booking-audit` feature flag no longer gates anything; the
  bookings page skips its lookup (#155).

### Upgrade notes

- Two migrations: `Booking` gains the nullable `rescheduleReason` and
  `rescheduleRequestedAt` columns; `EventType` column defaults change. No data
  is rewritten. No new variable.
- Dynamic group links (`/user1+user2`) are not stored event types and keep
  2 hours of notice without confirmation.
- Not validated against a real database, in a browser, or by a full build or
  E2E run before release.

## [8.3.5] — 2026-11-18

Patch release: calendars still selected for conflict checking but no longer
listed by their provider are shown again, so they can be unchecked.

### Fixed

- **Selected calendar invisible after an email domain change.** When a Google
  Workspace domain is renamed (here `clever-cloud.com` → `clever.cloud`),
  Google lists each calendar under its new address while the selection keeps
  the old one. Google still resolves the old address as an alias, so the
  calendar kept blocking slots, but the Calendars settings page only showed the
  calendars Google returns: the selection could not be seen or unchecked. Such
  selections are now listed, checked, under their account, so they can be
  unchecked. They are never offered as the calendar bookings are added to, and
  a destination calendar the provider no longer lists is still moved to the
  primary calendar as before (#153).

### Upgrade notes

- No schema change, no migration, no data change. No new variable.
- After an email domain change, a user may see the same mailbox twice, under
  the old and the new address; unchecking the old address is enough.
- Not validated by a full build or E2E run, nor against a real Google account,
  before release.

## [8.3.4] — 2026-11-18

Patch release: team event types set to assign all team members get their hosts
again, so their booking page shows slots.

### Fixed

- **"Assign all team members" left the event with no host.** The Assignment tab
  only stored the `assignAllTeamMembers` flag and created no host, so a
  collective or round-robin event saved with it on had zero hosts and its
  booking page showed no slot at all. Checking the box now fills the hosts list
  with every team member, and saving an event with the flag on adds any accepted
  member who is missing as a host. Events already saved with no hosts are
  repaired the next time they are saved (#152).

### Known limitations

- A member who joins the team later is added as a host only on the event's next
  save: adding new members automatically is not implemented in this fork.

### Upgrade notes

- No schema change, no migration. No new variable.
- After deploying, open and save each team event that has "assign all team
  members" on and shows no host.
- Not validated by a full build or E2E run before release.

## [8.3.3] — 2026-11-17

Security release: patches published advisories in Next.js, Hono, its Node.js
adapter and `glob`.

### Security

| Package | Before | After | Advisories |
|---|---|---|---|
| `next` (`apps/web`, platform example) | 16.4.4 | 16.4.6 | Information disclosure with `use cache` |
| `hono` (via trigger.dev) | 4.13.13 | 4.13.19 | 5 advisories: CSRF, middleware bypass, form validation |
| `@hono/node-server` (via trigger.dev) | 1.19.17 | 2.1.8 | 2 advisories on request path parsing |
| `glob` (`apps/web`, build only) | 10.5.0 | 14.0.6 | `AbortSignal` bypass |

`hono` and `@hono/node-server` are pinned through the existing root
`resolutions`; the MCP SDK and trigger.dev already accept `@hono/node-server`
2.x. `glob` 14 matches the same 259 route files and 105 static files as 10 (#151).

### Not patched

- `glob` 11/13 and `minimatch`: pulled only by dev tooling, would need major
  upgrades of those tools.
- Remaining audit entries are deprecation notices.

### Upgrade notes

- No schema change, no migration. No new variable.
- Not validated by a full build or E2E run before release.

## [8.3.2] — 2026-11-17

Patch release: the Pipedrive CRM app creates its activities again and no
longer duplicates persons.

### Fixed

- **Pipedrive: no activity after install.** Installing the app first created an
  empty `pipedrive-crm_other_calendar` credential, a leftover from the Revert
  integration. Event types could bind to it, which filtered out the real OAuth
  credential: bookings then created nothing in Pipedrive, with only a warning in
  the logs. The empty credential is no longer created (#150).
- **Pipedrive: duplicate persons.** Attendees were never matched to existing
  persons, because the search response was read with the wrong field name, so
  every booking created a new person. Persons are now matched by exact email,
  one per attendee (#150).

### Upgrade notes

- No schema change, no migration. No new variable.
- Installs made before this release keep their empty credential. For each one,
  delete the `pipedrive-crm_other_calendar` credential, then disable and
  re-enable Pipedrive on the affected event types so they bind to the
  `pipedrive-crm_crm` credential:

  ```sql
  DELETE FROM "Credential" WHERE "appId" = 'pipedrive-crm' AND type = 'pipedrive-crm_other_calendar';
  ```

- The Pipedrive app README now documents the OAuth app setup and its scopes
  (Deals, Activities and Contacts, full access).

## [8.3.1] — 2026-11-06

Patch release: builds again on Node.js 26; the API keys page shows changes
right away.

### Fixed

- **Node.js 26 builds.** `yarn install` failed because `deasync` has no
  prebuilt binary for Node 26 and fell back to `node-gyp`; it was unused and is
  removed, with no change in behaviour (Exchange cookie authentication never
  loaded it). `yarn build` then failed in `zod-prisma-types` 3.3.11, which calls
  an `fs.rmdirSync` option that Node 26 removed; a Yarn patch switches it to
  `fs.rmSync` (#149).
- **API keys page.** A new, edited or deleted key now shows up without
  reloading the page. Deleting a key that is already gone returns "not found"
  instead of a server error (#148).

### Upgrade notes

- No schema change, no migration. No new variable.
- Node 24 keeps working. Clever Cloud uses the latest Node.js unless the
  deployment's `package.json` pins it: set `"engines": { "node": "26.x" }` there
  so the next major is not picked up unannounced.

## [8.3.0] — 2026-11-02

Minor release: API v2 can run inside the web app's process, without Redis;
Clever Cloud deployments are about a third smaller; security patches; zod 4.

### Added

- **API v2 served by the web app.** With `ENABLE_API_V2=true` (set for both the
  build and the run), the web app serves API v2 under `/api/v2`, in the same
  process and on the same port: no second application or run command. The
  Clever post-build hook then builds API v2 and keeps its dependencies. Nest is
  initialised once, on the first request (#143).
- **Redis is optional for API v2.** Without `REDIS_URL`, rate limits and caches
  live in the process's memory, which is only correct with a single instance
  (#142).
- `DATABASE_READ_URL` and `DATABASE_WRITE_URL` default to `DATABASE_URL`; set
  them only to send API v2 reads to a replica (#143).
- `scripts/clever/README.md` is now a full Clever Cloud deployment guide (#143).

### Changed

- **Smaller Clever Cloud deployments.** With `PRUNE_DEV_DEPENDENCIES=true`, the
  post-build hook keeps only the dependencies of the web app and the app-store
  apps, not those of API v2 (unless embedded), docs and examples. The new
  `DELETE_SOURCE_MAPS=true` also removes the `.map` files (~270 MB). Measured
  on a release build: 3.0 GB → 2.2 GB, 2.0 GB with both options (#141).
- **zod 3 → 4.6.7** everywhere, with `react-hook-form` 7.91,
  `@hookform/resolvers` 7 and `zod-prisma-types` 3.3.11 (#145, #146, #147).
  44 tRPC input schemas now declare their input type, so tRPC checks what
  callers send again. zod's default validation messages change (e.g.
  `Required` → `Invalid input: expected string, received undefined`); error
  codes and response shapes do not.

### Security

- `next` 16.3.8 → 16.4.4 (critical: image optimizer and `use cache` RCEs, not
  reachable here; high: Server Actions DoS), `body-parser`, `multer`,
  `follow-redirects`, `systeminformation`, `nodemailer`, `fast-uri`, `vite`
  (#144).
- zod 4.6.7 fixes the memory exhaustion on oversized constrained collections
  that affects every zod 3 release (#147).
- Removed the unused `@vercel/og` and its vulnerable `satori` (#144).

### Upgrade notes

- No schema change, no migration. No new required variable.
- The Clever run command must not go through `turbo` when
  `PRUNE_DEV_DEPENDENCIES=true` (e.g. `yarn workspace @calcom/web start`).
- To serve API v2 from the web app, add `ENABLE_API_V2=true` and
  `API_URL=https://<your domain>/api`; `JWT_SECRET` must be set. Leave
  `NEXT_PUBLIC_API_V2_URL` unset. See `scripts/clever/README.md`.

## [8.2.3] — 2026-11-02

Patch release: users created from the admin panel can sign in with the OIDC
provider (e.g. Keycloak), and Jitsi bookings no longer log a misleading warning.

### Fixed

- Users created from **Admin → Users → Add** had no password and no
  `emailVerified`, so OIDC/OAuth sign-in refused to link them
  (`unverified-email`) and they could not log in at all. Their email is now
  marked as verified at creation, since an instance admin vouches for it (#139).
- `EventManager` logged `Could not find conferenceCredentialId ..., trying to use
  last added video credential` as a warning on every booking whose location has
  no credential (e.g. Jitsi), even when a credential was found. It is now a
  debug message describing what actually happens; a truly missing credential is
  still reported by the Jitsi fallback warning (#140).

### Upgrade notes

- No schema change, no migration, no new environment variable.
- Accounts created from the admin panel before this release are not changed. To
  let one of them sign in with OIDC, run
  `UPDATE "users" SET "emailVerified" = now() WHERE id = <id>;` and make sure the
  IdP sends `email_verified: true` for that user.

## [8.2.2] — 2026-10-24

Patch release: installs and builds no longer drown their output in recurring
warnings, and the platform packages' post-install steps no longer race (#138).

### Fixed

- The `@calcom/platform-{constants,enums,types,utils}` post-install tasks ran in
  parallel, so `platform-utils` could compile while `platform-types` was emptying
  its `dist`. They now run in workspace dependency order (#138).

### Changed

- Yarn no longer prints peer dependency mismatches (`YN0002`, `YN0060`, `YN0086`)
  or skipped build scripts (`YN0004`, `YN0005`); `yarn explain peer-requirements`
  still lists the former on demand (#138).
- `@prisma/client`'s own postinstall, which always failed and is not used (the
  client is generated by `@calcom/prisma`), is disabled (#138).
- The Prisma configuration moves from `package.json#prisma` to
  `packages/prisma/prisma.config.ts`, which loads `packages/prisma/.env` when it
  exists (#138).
- Turbo no longer warns about missing outputs for the platform post-install
  tasks and the `@calcom/ui` build (#138).
- `husky install` becomes `husky`; `npx rimraf` and `npx shx cp` become `rm -rf`
  and `cp`, so deploys no longer download them (#138).
- The app-store CLI no longer prints one Biome "Formatted 1 file" line per
  generated file nor the `DEP0190` warning (#138).

### Upgrade notes

- No schema change, no migration, no new environment variable.
- Optional, to silence telemetry and update banners on deploy:
  `NEXT_TELEMETRY_DISABLED=1`, `TURBO_TELEMETRY_DISABLED=1`,
  `PRISMA_HIDE_UPDATE_MESSAGE=1`.

## [8.2.1] — 2026-10-24

Patch release: the production web server no longer fails to load `vitest` at
boot (#137).

### Fixed

- `apps/web/pages/api/book/recurring-event.test.ts` lived in the pages router,
  where Next.js compiles every file as a route. The test shipped as
  `/api/book/recurring-event.test` and the production server logged an
  `unhandledRejection` (`Failed to load external module vitest-…`) at boot.
  The test now lives in `apps/web/test/handlers/` (#137).

### Upgrade notes

- No schema change, no migration, no new environment variable.

## [8.2.0] — 2026-10-24

API v2 release: a functional audit makes every remaining endpoint work, moves the
platform (OAuth clients, managed users, atoms) from organizations to regular teams,
deletes routes backed by removed features, and fixes the e2e suite so it runs again.
It also closes the dependency audit (NestJS 11 / Express 5, runtime advisories) and
fixes booking date handling on servers not running in UTC (#103–#136).

### Added

- Platform OAuth clients, their webhooks and managed users now hang off a **regular
  team** (organizations cannot be created in Cal.diy). The owning team comes from a
  team API key or the new optional `?teamId=` query parameter, and
  `@MembershipRoles` is enforced again by a new `PlatformTeamRolesGuard` (#121, #122).
- `POST /v2/oauth-clients/:clientId/users` creates managed users again. They are
  linked to the team through the OAuth client only (not team members, no
  organization profile). A derived username that already exists answers 409, on
  create and on `PATCH` (#123).
- `openvisio` is accepted as a video integration on event types and booking
  locations (#120).

### Fixed

- Security (#113, #122):
  - `GET`/`PATCH /v2/calendars/:calendar/events/:eventUid` let any authenticated user
    read or modify another user's calendar event. The booking must now belong to the
    caller (404 otherwise).
  - `GET /v2/atoms/emails/verified-emails?teamId=` listed the emails of any team's
    members. It now requires an accepted membership.
  - `GET /v2/oauth-clients` and `GET /v2/oauth-clients/:clientId` returned the client
    secret, which authenticates as the team owner, to plain members. They are now
    ADMIN/OWNER only.
- Endpoints stubbed out during the EE removal work again: `POST /v2/api-keys/refresh`,
  authenticated email code verification, and verified email creation. Adding a
  verified secondary email now requires the email code (#114, #116).
- The API no longer crashes at startup when only `SENTRY_DSN` is set, and
  `POST /v2/oauth/:clientId/exchange` answers 400 instead of 500 without an
  `Authorization` header (#115).
- `GET /v2/provider/:clientId` reports `organizationId: null` for team-owned clients,
  so atoms find managed users' public events (#124).
- Rescheduling a seated booking without `seatUid` and without authentication answers
  400 instead of 500 (#126).
- Bookings with the `cal-video` location are accepted on event types stored as Jitsi
  (#127).
- Every Zod validation error caught by the API (including union errors) answers 400
  instead of 500 (#135).
- Booking date filters (`afterStart`, `beforeEnd`, `afterCreatedAt`/`beforeCreatedAt`,
  `afterUpdatedAt`/`beforeUpdatedAt`), the upcoming/past split and the dates returned
  by the bookings listing were shifted by the server's UTC offset when it does not
  run in UTC. Kysely now reads and writes `timestamp` columns as UTC, like Prisma
  (#134).
- `docs/api-reference/v2/openapi.json` is regenerated. The `GET /v2/calendars`
  response schema no longer loses 7 fields to a name clash with the busy-times input
  (#132).

### Removed

- API v2 routes whose feature is gone, which could never succeed:
  `POST /v2/bookings/{bookingUid}/reassign` and `/reassign/{userId}`, the
  `/v2/verified-resources/phones` routes, and `/v2/stripe/*` (#117, #118).
- `msteams` and ~20 other video integrations whose app no longer exists are rejected
  on input. Event types already stored with them still read as before (#119, #120).
- The unused Bull calendars queue, which also drops a Redis connection at boot (#111).
- Unused dependencies: `@boxyhq/saml-jackson`, `@vercel/edge-config`, `checkly`, and
  `stripe` (with its stale peer declarations) (#108, #118, #131).

### Security

- Dependency audit (#103–#109, #112): patched runtime advisories (follow-redirects,
  markdown-it, sanitize-html, dompurify, ip-address, effect, hono, qs, body-parser,
  multer, fast-xml-parser…), test and build tooling (vitest, turbo, glob, babel,
  faker), majors with open advisories (uuid 11, jimp 1, lingo.dev, Sentry 10,
  nanoid 5, js-cookie 3), and the docs site (mermaid, katex 0.19).
- API v2 moves to **NestJS 11 and Express 5** (`@nestjs/core` 10 had no patched
  release for GHSA-36xv-jgw5-4q75) (#107).
- `otplib` 12 → 13 for TOTP 2FA and email codes. Existing secrets and codes keep
  working (#109).

### Tests

- The API v2 e2e suite loads and runs again (ESM-only dependencies, production app
  options in e2e), and the platform specs are rewritten for regular teams. Full suite,
  run in band in local time: 41 suites, 552 tests passed, 30 skipped (calendar suites need Google credentials) (#125, #128–#130, #133, #136).

### Upgrade notes

- No schema change, no migration.
- `STRIPE_API_KEY`, `STRIPE_WEBHOOK_SECRET`, `IS_TEAM_BILLING_ENABLED` and
  `EDGE_CONFIG` are no longer read and can be removed.
- API v2 clients: the removed routes and integration values above now answer 404 or
  400. They never succeeded on Cal.diy. On OAuth client responses, `organizationId`
  holds the owning **team** id; the field keeps its name.

## [8.1.1] — 2026-10-15

Patch release: team event types can be created again, and a system admin can
manage any event type without being a member of its team (#102).

### Fixed

- Team event type creation was dead: the `TeamEventTypeForm` had been removed
  during the EE cleanup, so the "Add a new team event type" dialog opened
  empty. The form is restored outside `ee/` as
  `packages/features/eventtypes/components/TeamEventTypeForm.tsx` and wired
  back into `CreateEventTypeDialog` for the `teamId` branch (#102).
- The "New" button on the event types page always targeted the personal
  profile. It now reads the active tab and carries the current `teamId` into
  the creation dialog (#102).
- A system admin (`UserPermissionRole.ADMIN`) could not open, update or
  duplicate an event type belonging to a team they are not a member of, nor a
  personal event type owned by somebody else. The PBAC procedure, the
  `getEventTypeById` read path and the duplicate handler now grant the
  admin override. The "assigned users must belong to the team" check still
  applies to everyone (#102).
- `getEventTypeById` resolved the installed conferencing apps and the default
  destination calendar from the *caller*, so an admin saw their own apps and
  their own calendar on somebody else's event type — and saving would have
  pinned that wrong calendar. Both now resolve from the event type's owner
  (#102).
- `duplicate.handler` re-wrapped the `TRPCError`s thrown by its own guards into
  an `INTERNAL_SERVER_ERROR`, turning a 403 into a 500 (#102).

### Upgrade notes

- No schema change, no migration.

## [8.1.0] — 2026-10-15

Cleanup and hardening release: the app store drops from 109 to 25 apps, Cal Video
(Daily.co) is replaced by Jitsi, OpenVisio joins as a sovereign conferencing
option, Unkey and SendGrid are gone, every critical security advisory is patched,
and the remaining hydration errors are fixed (#81–#101).

### Added

- OpenVisio conferencing integration: sovereign, open-source video hosted in
  Europe by Clever Cloud (La Suite Meet), with screen sharing, recording and
  automatic transcription. Requires `apiBaseUrl`, `clientId`, `clientSecret`
  and an optional `meetingUrlPattern` in its `App` keys (#82).
- The instance-wide default conferencing app is now configurable, stored on the
  single-row `Deployment` record (`defaultConferencingAppSlug`). Resolution
  order: the user's own pick, then the deployment default, then Jitsi as a
  built-in fallback that needs neither API key nor credential (#83).
- PostgreSQL token-bucket rate limiting (`RateLimitBucket`) replaces Unkey.
  Admission is decided inside the `WHERE` clause of a single `UPDATE`, so the
  row lock covers both the check and the debit. Callers and the
  `X-RateLimit-*` headers are unchanged (#81).

### Changed

- **Cal Video (Daily.co) is removed and replaced by Jitsi** everywhere it was
  the default or the fallback: EventManager, booking services, dynamic group
  events, edit-location, credential deletion, host locations and user metadata.
  The `dailyvideo` app, the Daily webhook, the `/video/*` pages, recordings,
  transcripts, sessions and Cal Video no-show tasks are gone.
  `integrations:daily` and `daily_video` are still recognised so past bookings
  keep rendering (#87).
- App store pruned from 109 to 25 apps (#81, #84, #86, #87). Every calendar
  integration is kept, along with messaging, `pipedrive-crm`, `qr_code`,
  `jitsi`, `openvisio` and `mock-payment-app` (driven by the e2e suite).
  Removed in passes: 62 unused apps, then `dub`, `zapier`, `make`,
  `wipemycalother`, `vital`, `intercom`, `giphy`, `basecamp3`, four payment
  providers and every CRM but Pipedrive, then `stripepayment` and
  `office365video` (Teams), then `dailyvideo`.
- SendGrid is removed entirely; `NEXT_PUBLIC_SENDGRID_SENDER_NAME` becomes
  `NEXT_PUBLIC_SENDER_NAME` (the old name is still read as a fallback) (#81).
- Premium usernames are gone with Stripe: `IS_PREMIUM_USERNAME_ENABLED` is
  pinned to `false`, since it derived from the Stripe environment and routed
  signup to a handler and provider that no longer exist. Teams links are still
  created through `office365calendar`, and the API v2 conferencing contract
  (`OFFICE_365_VIDEO*`, `ConferencingAppSlug`, `PaymentForm`) is kept (#86).
- Security: 222 → 114 advisories, critical 6 → **0**, high 84 → 16. `next`
  16.3.8 (critical RCE in `next/og` ImageResponse, served by the OG route) and
  15.5.28, `handlebars` 4.7.10, `proxy-addr` 2.0.8, `nodemailer` 10.1.1 (two
  ReDoS advisories in `addressparser`), plus refreshed pins for `@xmldom/xmldom`,
  `axios`, `sharp`, `vite`, `svgo`, `@trigger.dev/sdk` and a dozen more
  (#97, #98, #99).
- `next-themes` 0.2.0 → 0.4.6; its inline theme script stays executable on the
  server and inert on the client, so the theme is still applied before first
  paint without the React 19 script-tag warning (#94).
- 44 dependency declarations that nothing imports or runs are removed
  (#81, #96), and 95 + 14 environment variables that nothing reads are purged
  from `.env*.example`, `turbo.json` and `environment.d.ts`, along with the docs
  that only described removed apps (#90, #92).
- Repository and schema: the `App` rows of the 82 removed apps are deleted,
  cascading to their credentials, webhooks and API keys (Zapier API keys would
  otherwise stay valid); `Payment.appId` is set to NULL first so payments are
  kept (#88).

### Fixed

- Production builds were broken on `master`: a `node:process` import in
  `packages/lib/constants.ts` fails the Edge runtime build, which
  `type-check:ci` and the unit suites cannot see (#85).
- Rescheduling a booking to a slot overlapping its current one always failed
  with 409 `booking_conflict_error`: the slot re-check matched the booking being
  rescheduled, still ACCEPTED at that point in the transaction (#91).
- Recurring series failed as a whole when a later occurrence conflicted: only
  the first `numSlotsToCheckForAvailability` occurrences are checked, and the
  re-check rejected the rest. The skip is now decided server-side from the
  recurring service's own loop index, so forged request counters cannot bypass
  the lock (#91).
- Hydration errors: react-select derived its element ids from a module-level
  counter that never matched between server and client — every select now gets a
  stable `instanceId` from `useId` (0 errors on a 65-page audit, 6 before)
  (#101); the user menu trigger is disabled only once mounted (#100); invalid
  HTML nesting (`<a>` in `<a>` in the navigation badge and the bookings list,
  `<div>` in `<tr>` in data-table separators) is removed (#95).
- `getUsersDefaultConferencingApp` returned `undefined` for users who never
  picked a default, which React Query refuses as query data; it returns `null`
  now (#93).
- `getEventTypesPublic` read a dropped Cal Video column in raw SQL, invisible to
  the type-checker (#89).

### Removed (schema)

- Tables `CalVideoSettings` and `VideoCallGuest`; columns
  `EventType.canSendCalVideoTranscriptionEmails`, `Team.calVideoLogo` and
  `Booking.isRecorded` (#89).

### Upgrade notes

- **Migrations to apply** (`yarn workspace @calcom/prisma db-deploy`):
  `add_rate_limit_bucket`, `add_deployment_default_conferencing_app`,
  `migrate_daily_locations_to_jitsi`, `drop_removed_app_rows`,
  `drop_cal_video_schema`. The Jitsi migration rewrites `integrations:daily`
  event-type locations and `defaultConferencingApp` entries; past bookings are
  untouched.
- Schedule `/api/cron/rate-limit-cleanup` (daily is enough). In production,
  `RATE_LIMIT_STORE="memory"` is now rejected: a per-instance limiter
  multiplies every limit by the number of running instances.
- Environment: `UNKEY_ROOT_KEY` and `SENDGRID_*` can be deleted; rename
  `NEXT_PUBLIC_SENDGRID_SENDER_NAME` to `NEXT_PUBLIC_SENDER_NAME`.
- Credentials, webhooks and API keys belonging to the 82 removed apps are
  deleted by `drop_removed_app_rows`. Payments are preserved with
  `appId = NULL`.
- Provision the OpenVisio add-on keys, or set another deployment default, if you
  do not want Jitsi as the fallback conferencing location.
- API v2 stays backward compatible: `cal-video` is still accepted and books
  Jitsi, legacy reads still return `cal-video`, `calVideoSettings` is accepted
  and ignored, `isRecorded` is always `false`, and `/recordings`,
  `/transcripts`, `/conferencing-sessions` are marked deprecated (404 on an
  unknown booking, empty list otherwise).
- `nodemailer` 10 requires Node ≥ 20 (the project runs on 24).

## [8.0.1] — 2026-10-09

Patch release: the login card stands out from the background again with the
Clever Cloud palette (#80).

### Fixed

- Login page: the card blended into the page (white card on a near-white
  background, pale border) and the background grid used hardcoded neutral
  grays with blurred shadows, giving a washed-out look. The page, card and
  grid now use the theme tokens, the card gets a stronger border and shadow,
  and the grid tiles lose their blurred shadows (#80).

### Upgrade notes

- No schema change, no migration.

## [8.0.0] — 2026-10-09

Rebrand release: the app adopts a Clever Cloud inspired palette, the automatic
theme follows the system again, and the Radix primitives used by the web app
are compatible with React 19 (#78, #79).

### Changed

- New palette inspired by Clever Cloud: lavender-tinted neutrals, navy text
  and dark mode backgrounds, navy primary buttons (lavender in dark mode). The
  default brand colors are now `#1c2045` (light) and `#deddee` (dark) (#78).
- New accent tokens (`--cal-accent`, `-emphasis`, `-subtle`, `-contrast`,
  exposed as `bg-cal-accent`, `text-cal-accent`…) in Clever Cloud red
  (`#cb1c42`, `#f2546a` in dark mode). They color the booker selections
  (selected day, today marker, selected slots), radio buttons, checked
  checkboxes, focus rings, the loader, the active horizontal tab underline,
  text selection, and the active sidebar item (icon and 2px bar). Organizers
  with a custom brand color keep it as their accent (#78).
- Info semantic colors move to Clever violet, errors to raspberry, and four
  visualization colors use Clever accents (#78).
- Radix primitives upgraded off the 1.0 line: popover 1.1.15, radio-group
  1.3.8, checkbox 1.3.3, collapsible 1.1.12, hover-card 1.1.15. The unused
  `@radix-ui/react-select` and `@radix-ui/react-portal` are removed from
  `packages/ui`, and `@radix-ui/react-label` 2.1.7 is declared explicitly
  (#79).

### Fixed

- Appearance: switching the app theme from light or dark back to automatic
  kept the forced theme instead of following the system; booking pages set to
  automatic could also pick up the dashboard's stored theme (#78).
- A custom accent no longer sticks in inline styles after switching mode or
  going back to the default brand colors (#78).
- Development console errors "Accessing element.ref was removed in React 19"
  on the appearance settings (color picker, booker layout selector) and in the
  other components using the upgraded Radix primitives (#79).

### Upgrade notes

- Users who never customized their brand color switch to the new navy default
  and Clever red accent. Users who saved the previous defaults (`#292929`,
  `#fafafa`) through the appearance settings keep them as brand color but get
  the Clever red accent; any other saved brand color is kept and also used as
  accent on their pages.
- `@calcom/atoms`: the prebuilt `globals.css` gains the accent utilities,
  mapped to the brand colors, so atoms rendering is unchanged.
- `cmdk` 0.2.0 and the atoms-specific Radix aliases are not upgraded and may
  still log the React 19 `element.ref` warning in development.
- No schema change, no migration.

## [7.8.0] — 2026-10-09

Performance release: findings of a performance audit of the fork (database
round trips, redundant work, dead code), plus the bookings default segment fix
(#52–#77).

### Fixed

- Bookings page: on a URL without query, "My bookings" showed as selected but
  no filter was applied, so system admins listed every booking. The default
  segment was written to the URL from a client mount effect, a write the
  Next.js router could drop. Blank bookings URLs now redirect on the server to
  the "My bookings" segment and its filters; explicit filters, "All bookings"
  and shared links are kept as is (#76).
- Bookings list: the total count ignored the created/updated date filters, so
  the total and the next page were wrong when they were used (#69).
- Event types list: personal and managed event types were paginated by two
  queries sharing one cursor, so pages could exceed the page size and skip
  rows (#59).
- Tasks: the daily cleanup was a no-op and the `Task` table grew forever. It
  now deletes succeeded tasks older than 30 days and definitively failed tasks
  older than 90 days, in bounded batches (#72).
- Scheduled webhooks cron (`MEETING_STARTED`/`MEETING_ENDED`): requests were
  not awaited, so serverless runtimes could drop them, and overlapping runs
  could send the same webhook twice. Due triggers are now claimed atomically
  (`DELETE ... RETURNING`) and each one is sent once (#73, #77).
- Public dynamic group pages with no existing member return a 404 instead of
  throwing (#60).

### Security

- Profiles looked up by `prof-<uid>` loaded every member of the organization,
  so `isOrgAdmin` was true for any member of an org that had one admin (#53).
- When an attendee booked a slot they had already booked, the response
  returned the organizer's full user row (including 2FA secret and backup
  codes) to the booker; it now returns the same fields as a new booking (#62).

### Changed (performance)

- tRPC: the session user is loaded once per HTTP request instead of once per
  batched procedure (about 5 queries per procedure), and App Router pages
  share one tRPC context; `perfMiddleware` no longer leaks global
  performance marks (#52).
- Public booking pages run their server-side props once per request instead
  of twice (page and metadata), and avoid sequential and duplicate lookups
  (#57, #60).
- Event types list and editor enrich profiles in one query instead of one per
  host, child or member (#58).
- Slots (`getSchedule`): no more discarded, repeated or per-host queries for
  booking limits, seats, blocked hosts and expired reserved slots; team
  booking limits and out-of-office lookups are narrowed (#66–#68).
- Booking creation, reschedule and cancellation: credentials refreshed in one
  query, webhook subscribers resolved in one query for all triggers, fewer
  re-reads of the organizer, profile and original booking (#63–#65).
- Bookings list: redundant seat branches removed from the union, the count
  runs in parallel, no per-booking query for `rescheduledBy`, attendee users
  loaded in the main query; admin user pickers skip the total count
  (#69–#71).
- `viewer.me.get` runs its lookups in parallel and the settings pages share
  one cache entry; `useMeQuery` retries transient errors as intended (#54).
- Removed `unstable_cache` calls keyed on request headers that never hit
  (#55), session and banner stubs (#56), duplicated event type queries (#61)
  and about 60 repository methods without callers (#75).
- Background jobs: the task queue processes at most 200 tasks per run with
  bounded concurrency; the booking reminder cron reads pending bookings once;
  the calendar cache cleanup uses its index (#72, #74).

### Upgrade notes

- The first run of `/api/tasks/cleanup` after upgrading may delete a large
  backlog of old tasks (at most 100,000 rows per run).
- The task queue now drains at most 200 tasks per cron run (1,000 were
  fetched before): a large backlog after an outage drains more slowly.
- No schema change and no migration.

## [7.7.1] — 2026-10-08

### Added

- Bookings page, for system admins: the existing segment selector offers an
  **All bookings** segment next to **My bookings**, and the existing member
  and team filters list every user and team of the instance, searched and
  paginated on the server. "All bookings" is kept in the URL (`scope=all`)
  while filters or pagination change; an "All bookings ×" badge removes it.
  The team filter shows bookings of the team's event types (managed children
  included). Non-admins keep today's options (#45, #46, #49, #51).
- System admins can confirm or reject, change the location of, request a
  reschedule of and cancel any booking. Location changes and reschedule
  requests use the organizer's calendar/video credentials and send the
  standard emails as the organizer; cancellations follow the host rules
  (mandatory reason, no no-show fee) and record the admin's email in
  `cancelledBy`. Every action outside the admin's own scope goes to the admin
  audit log (#47, #48).

### Fixed

- Bookings page: the **My bookings** segment was never applied, so the list
  also showed bookings of administered teams. The filter validator waited for
  a teams list that the Cal.diy refactor no longer loads, and a segment read
  from the URL was displayed but not applied. "My bookings" is now the
  default on a blank URL and only shows bookings where the viewer is
  organizer, host or attendee; a URL that already carries filters, page or
  size is kept as is (#50, #51).

### Security

- A single admin policy (`getSystemAdminDenialReason`) — role ADMIN, account
  not locked, 2FA enabled when `REQUIRE_2FA_FOR_ADMIN=true`, not
  impersonating — now gates the admin routes, impersonation and the new
  bookings admin powers. An admin who does not meet it keeps the ordinary
  rights on their own bookings (#45, #47–#49).

## [7.7.0] — 2026-10-08

Security release: findings of a full audit of the fork (#16–#36, #44) and new
instance-admin features (#37–#43).

### Before deploying

- `CRON_API_KEY` must not be empty, a placeholder or the public value from
  `.env.example`: the app now refuses to boot in production otherwise.
  `CRON_SECRET` must be set if a scheduler calls `/api/tasks/cron`,
  `/api/tasks/cleanup`, `/api/cron/calendar-subscriptions*` or
  `/api/cron/selected-calendars`; those routes now reject every request when
  it is unset (#22, #26).
- `CAL_VIDEO_RECORDING_TOKEN_SECRET` must be set for Cal Video recording
  download links; the hard-coded fallback secret is gone (#27).
- Outgoing requests (webhooks, CalDAV, Exchange, ICS feeds, logos) to private
  networks are now blocked. List internal servers in
  `SSRF_ALLOWED_PRIVATE_HOSTS` (hostnames, IPs or CIDRs, comma-separated).
  Loopback, link-local and cloud metadata addresses are always blocked, and a
  DNS resolution failure blocks the request (#34).
- Analytics apps only load scripts from vendor-hosted origins. Self-hosted
  Umami, Plausible, Matomo, PostHog or Databuddy need
  `NEXT_PUBLIC_ANALYTICS_ALLOWED_SCRIPT_ORIGINS`; Google Tag Manager needs
  `NEXT_PUBLIC_ANALYTICS_ALLOW_GTM=true`. Both are inlined at build time (#19).
- Migration `20261008120000_recreate_impersonations_log` recreates the
  `Impersonations` table (#41).

### Added

- Instance admins can promote and demote users from the admin users table
  (`viewer.admin.setUserRole`). Changing your own role, demoting the last
  admin or changing a locked user is refused, and every change is audited.
  Demotions apply immediately server-side; a promotion only grants admin
  access after the user signs in again, so the admin password/2FA policy
  runs. Role and identity provider are no longer editable through the
  generic user form (#38–#40).
- Instance admins can impersonate non-admin users from
  `/settings/admin/impersonation` or the admin users table. Sessions last one
  hour, are logged in `Impersonations` and the admin audit log, end when the
  author is demoted or locked, and show a banner with "Stop impersonating".
  Password, 2FA, email, API key, account deletion, identity linking, app
  installs and admin procedures are blocked while impersonating (#41–#43).

### Security

- Team access control: the PBAC stubs that always granted access are replaced
  by a membership check (accepted ADMIN/OWNER) everywhere (bookings, webhooks,
  watchlist, viewer queries, event types). Any signed-in user could previously
  confirm, reject, report or read team bookings, attach a webhook to another
  team, or read team webhook secrets. Team admins see their teams' bookings
  again; pending invitations never widen access (#16, #17, #30–#33).
- Teams: an admin can no longer invite someone as owner, team credentials can
  only be deleted by team admins, and private teams hide member emails and
  pending invitations from plain members (#18).
- Stored XSS through analytics app values and `javascript:` success redirect
  URLs (#19).
- `/api/link` only accepts authenticated (GCM) tokens and answers a uniform
  error, closing a padding oracle that allowed forging booking accept/reject
  links. Approval links emailed before v7.0.0 stop working (#20).
- tRPC rejects cross-site mutations (non-JSON content type or foreign
  origin); private app pages can no longer be framed by other sites (#21).
- Cron routes and shared secrets (cron key, credential sync, Daily webhook
  signature, recording tokens) are compared in constant time and fail closed
  when the secret is unset (#22, #26, #27).
- OAuth callbacks of every app-store integration require a signed,
  session-bound `state`, and the nonce exemption list is gone (#23, #28, #29).
- SSRF: Exchange URLs are validated and every EWS request re-checked;
  CalDAV discovery validates each URL returned by the server; tsdav 2.4
  routes every request (redirects included) through the SSRF policy (#24,
  #34–#36).
- Event types can only use the creator's own schedules; login logs no longer
  contain email addresses (#25).
- Admin user pages and `viewer.users.*` no longer send 2FA secrets and backup
  codes to the browser; `cancelledBy` is derived from the session instead of
  the request body (#37).

### Changed

- tsdav 2.0.3 → 2.4.0. A CalDAV calendar that cannot be read now fails
  availability (slots blocked) instead of looking free, and an event
  create/update/delete that the server did not perform raises an error (#36).

### Fixed

- Booking-scenario tests resolve RFC 2606 webhook hosts, which the new DNS
  check otherwise blocked (#44).

## [7.6.0] — 2026-10-05

### Added

- Secondary hostnames: a new `SECONDARY_HOSTNAMES` variable (comma-separated)
  lists alias domains attached to the instance. Requests on an alias get a
  308 to the same path and query on `NEXT_PUBLIC_WEBAPP_URL`. Aliases are
  redirected rather than served because the canonical URL is baked into the
  client bundle and drives NextAuth cookies, the OIDC redirect URI and CSP;
  the Keycloak client keeps its single redirect URI. `/api/*` is served in
  place on aliases so webhook senders and API clients that don't follow
  redirects keep working, except `/api/auth/*` and `/api/trpc/*`, which stay
  canonical. `robots.txt`, `sitemap.xml` and `favicon.ico` are now matched by
  the proxy so they redirect too. Webhooks whose signature covers the full
  URL (Twilio) must keep using the canonical URL (#15).

### Fixed

- Settings and availability pages: `my-account/calendars`,
  `my-account/conferencing`, `my-account/profile`, `developer/webhooks/new`
  and `availability/[schedule]` called session-guarded tRPC procedures
  before checking the session. Layouts and pages render in parallel in the
  App Router, so the settings layout redirect did not stop them: logged-out
  requests, mostly scanner bots, logged bursts of `TRPCError: UNAUTHORIZED`.
  Each page now checks the session first and redirects to
  `/auth/login?callbackUrl=…` (#13).

### Upstream sync

Fork synchronised with `upstream/main` up to #30190: five commits
cherry-picked with `-x`, no conflict (#14). Indonesian locale (#30134);
the embed iframe ready handler is guarded (#30135); duplicated words removed
from three user-visible strings (#30190). #30140 and #30171 cancel out: only
the `CacheProvider` `@ts-expect-error` comment changes.

## [7.5.6] — 2026-09-15

### Added

- Event types page: a "New team" button to the right of the profile / team
  tabs, linking to `/settings/teams/new`. The tab bar is hidden when the user
  only has a personal profile, so there was no visible way to create a team
  from the main page; the button is shown in that case too (#11).

### Fixed

- Settings sidebar: "All teams" and "New team" were both highlighted on
  `/settings/teams/new` because the list entry was matched by URL prefix.
  `VerticalTabItem` now supports `matchFullPath` like `HorizontalTabItem`.

### Changed

- Settings sidebar: the teams list entry reads "My teams" instead of
  "All teams" — it only lists the user's own memberships, the instance-wide
  view being the admin-only `/settings/admin/teams`. The unused `all_teams`
  translation key is removed (#12).

## [7.5.5] — 2026-09-14

### Removed

- Login page: the "last used" badge shown on the sign-in method used last
  time (`localStorage` key `last_cal_login`). It was absolutely positioned at
  the right edge of the button and overlapped a long OIDC provider label, both
  on the second line once the label wrapped (7.5.4) and on a single line when
  the label filled the button. The `useLastUsed` hook is removed with it.

## [7.5.4] — 2026-09-14

### Fixed

- Login page: the OIDC button label (`Sign in with <provider>`) overflowed the
  card on mobile. The `Button` component forces `whitespace-nowrap`; the OIDC
  button now wraps its label and grows in height when needed. Desktop rendering
  is unchanged.

## [7.5.3] — 2026-09-11

Third attempt at the `PRUNE_DEV_DEPENDENCIES=true` path of the Clever Cloud
post-build hook, and the first that deploys. The 7.5.1 and 7.5.2 GitHub
releases are withdrawn, tags included —
and this one is the reference: Docker packaging removed, post-build hook
working in both modes.

The `prisma generate` added in 7.5.2 failed the deploy: the schema's enum, zod
and kysely generators run through `ts-node`, a devDependency the prune had just
removed. It was also unnecessary — the client is generated into
`packages/prisma/generated` (`output = "./generated/prisma"`), a workspace
directory the `node_modules` re-link never touches; the zod and kysely outputs
live in the workspace too. The line is removed.

The default, cache-only path of the hook has been fine since 7.5.1.

## [7.5.2] — 2026-09-11

Fixes the `PRUNE_DEV_DEPENDENCIES=true` path of the Clever Cloud post-build
hook introduced in 7.5.1, which aborted the deploy:

```
calcom-monorepo@workspace:. STDERR command not found: husky
[ERROR] POST_BUILD_HOOK failed, aborting
```

`YARN_ENABLE_SCRIPTS=0` only silences dependency build scripts; the root
workspace's own `postinstall` (`husky install && turbo run post-install`) still
ran during `yarn workspaces focus --all --production`, and both `husky` and
`turbo` are devDependencies the focus had just removed.

The `postinstall` is now stripped from `package.json` for the duration of the
re-link and restored afterwards — a `trap` on `EXIT` covers a failing focus.
The Prisma client is regenerated after the prune
(`yarn workspace @calcom/prisma prisma generate`; `prisma` is a regular
dependency and survives) rather than trusting that the re-link of
`@prisma/client` left it in place.

The default path of the hook — caches only, no prune — was unaffected.
Verified in a sandbox with a stub `yarn`: `package.json` is restored
identically whether the focus succeeds or fails.

## [7.5.1] — 2026-09-11

The fork is deployed to Clever Cloud as a Node application, not as a
container, and the deployed directory is the whole checkout after
`yarn build` — 7.8 GB on v7.5.0. This release drops the Docker packaging and
adds a post-build hook that trims what `next start` never reads.

### Docker packaging removed

`Dockerfile`, `docker-compose.yml`, `.dockerignore`, the `release-docker`
workflow — which was rebuilding an 8 GB image on every `v*` tag — the
`docker-build-and-test` action and the three scripts only the Dockerfile used
(`start.sh`, `replace-placeholder.sh`, `wait-for-it.sh`) are gone. All of it is
recoverable from `v7.5.0` if a container build is ever wanted again. Dev-only
compose files (prisma, emails, api v2) stay.

### Clever Cloud post-build trim

`scripts/clever/post-build.sh`, wired through
`CC_POST_BUILD_HOOK=./scripts/clever/post-build.sh`:

- always removes the build caches — `.turbo` (1.1 GB), `.yarn/cache` and
  `install-state.gz` (0.8 GB), `apps/web/.next/cache` (~1 GB);
- deletes the browser source maps once Sentry has them, i.e. when
  `SENTRY_AUTH_TOKEN` is set and `yarn build` uploaded them; without an upload
  they stay, being the only way to read a stack trace;
- prunes devDependencies with `yarn workspaces focus --all --production`
  (~2 GB of the 3.5 GB `node_modules`) behind `PRUNE_DEV_DEPENDENCIES=true`, a
  custom variable read by the hook. Opt-in because `turbo`, `ts-node` and every
  other devDependency disappear: the run command must not go through `turbo`
  (`yarn workspace @calcom/web start` works) — `prisma` itself stays, being a
  regular dependency of `packages/prisma`. Lifecycle scripts are disabled
  during the re-link, since native modules were already built and the root
  `postinstall` needs `turbo`.

Expected: 7.8 → ~4.5 GB by default, ~2.5 GB with the prune. Verified with a
dry run of the hook on a mock tree; the first real deploy with the hook is the
actual validation.

## [7.5.0] — 2026-09-11

Fork synchronised with `upstream/main` up to #30124, and the runtime
dependencies brought back under the `high` advisory line — `next`, `nodemailer`,
`sharp` and `kysely` all carried an open advisory reachable from a request.

### Upstream sync

Nine commits cherry-picked with `-x`; `git cherry` confirmed the other
forty-six upstream commits were already applied by v7.3.0, and #29648 was
already present with the fork's trailing-newline fix. No conflict. Notable
ones: HitPay (#30039) and PayPal (#29984) no longer scale amounts in
zero-decimal currencies (JPY, KRW…) — a ¥1000 booking was charged ¥10;
`updateUser`'s `tempOrgRedirect` rewrite now runs on the transaction client
instead of the global one (#30096), so a failed rename no longer leaves stale
redirects behind; dynamic group bookings pick the conferencing app of the
*first* username in the URL, as `handleNewBooking` already did (#30124) —
the booking page could advertise a different location than the one booked;
`Tooltip` wraps non-element children in a `<span>` and renders bare children
when it has no content, silencing the React 19 ref deprecation warning
(#30111); `CalVideoSettings` booleans document `default: false` in the v2
OpenAPI spec (#30088); the unused `TokenHandler` component is removed (#30084);
Japanese (#29970) and Polish (#30107) translations.

### Security — dependencies

- `next` 16.2.12 → 16.3.4 on `apps/web` — GHSA-2xp9-vwfh-vxw4, unauthenticated
  RCE through the image optimisation endpoint on a crafted AVIF file. Mitigated
  on this fork by `images.unoptimized: true`, but the endpoint still exists;
  also GHSA-p293-qw3h-jr36 (Windows hosts only). Docs and example workspaces
  aligned on 15.5.25 / 16.3.4.
- `nodemailer` 9.0.5 → 9.1.1 — GHSA-2x7j-588g-ccc2, quadratic `addressparser`
  on a crafted address list. Reachable: attendee addresses come from the
  booker. Aligned in `packages/features/auth` too, which still declared 9.0.5.
- `sharp` 0.33.5 → 0.35.4 — inherited libvips and libheif CVEs
  (GHSA-f88m-g3jw-g9cj, GHSA-rgj7-g3m4-5g8c), on the logo/avatar upload path.
  `metadata().format` is now typed as `keyof FormatEnum`, which exposed two
  dead branches in `detectImageFormat`: libvips has always reported AVIF as
  the `heif` container and `jpg` never existed. The fallback now matches
  `heif` with `compression === "av1"`, so AVIF files without the `ftyp` magic
  at offset 4 are actually detected.
- `kysely` 0.28.14 → 0.28.17 — GHSA-pv5w-4p9q-p3v2, JSON-path injection through
  unsanitised metacharacters in `JSONPathBuilder.key()`/`.at()`.
- Via `resolutions`: `multer` 2.2.0 → 2.3.0 (three multipart DoS, API v2),
  `express-rate-limit` 8.2.2 → 8.7.0, `ws` 8.21.3 / 7.5.13 (fragment memory
  exhaustion), `engine.io` 6.6.10 (polling connection exhaustion, WebTransport
  SID DoS), `postcss` 8.5.28 (arbitrary file read through `sourceMappingURL`).

Highs on runtime dependencies 29 → 0; the one remaining critical
(`next` 15.x, Windows-only) sits on the docs workspace. No major-version
change, no new peer-dependency warning.

### Still open

`ip-address` 9.0.5 (SSRF through leading-zero octets) is reached only through
`socks` and needs a major bump; `fast-xml-builder` and `vite` (Windows-only
`server.fs.deny` bypass) are build tooling. None is reachable from a request.

The `apps/web` production build was not run locally; verified with
`type-check:ci` (9/9), `TZ=UTC yarn vitest run` on HitPay/PayPal (10 green)
and `packages/lib/server packages/features/auth apps/web/lib` (248 green
across 20 files), and Biome.

## [7.4.0] — 2026-08-17

Adds a generic OpenID Connect login provider, so a self-hosted instance can
authenticate against Keycloak — or any other compliant IdP (Authentik, Zitadel,
Okta…) — instead of Google.

### Generic OIDC provider

Endpoints are resolved from the IdP's discovery document
(`${OIDC_ISSUER}/.well-known/openid-configuration`) rather than hardcoded, so one
implementation covers every compliant provider. Google, Azure AD and credentials
login are untouched.

The provider is opt-in and inert by default: it is only registered when
`OIDC_LOGIN_ENABLED=true` *and* issuer, client id and client secret are all set.
Existing deployments see no change. `IdentityProvider.OIDC` is a new enum value —
the migration is purely additive (`ALTER TYPE … ADD VALUE`) and touches no
existing rows.

### Accounts are namespaced per issuer

`sub` is only unique within its own issuer, so persisting it alone would let a
replacement IdP that reuses a subject identifier resolve the account created for
the previous one — NextAuth looks the account up before the `signIn` callback
ever runs. The persisted `providerAccountId` is `sha256(issuer):sub`, so a
different issuer yields a different account.

The practical consequence: changing `OIDC_ISSUER` detaches the accounts created
under the previous one. Users are signed back in through the regular
verified-email matching on their next login.

### UserInfo claims are read, not just the ID token

NextAuth builds the raw profile from the ID token claims when `idToken: true` and
never calls UserInfo on its own, which rejected compliant IdPs that only release
`email`, `email_verified` or `name` there. A `userinfo.request` handler — which
takes precedence over `idToken` in NextAuth's OAuth callback — now merges both,
the ID token winning on conflicts so a signed `email_verified: false` cannot be
overridden by a laxer UserInfo response. The UserInfo `sub` must be present and
identical to the token's (OIDC Core 5.3.2); `openid-client` performs no such
check here, since it is handed the raw access token rather than a `TokenSet`. A
UserInfo network failure falls back to the token claims.

### Account linking

Linking reuses the existing matrix rather than introducing a parallel path. An
OIDC identity auto-merges onto a matching account whose email is verified on both
sides — including an account originally created through Google, which keeps its
bookings, username and teams. Converting a `CAL` account still requires
`emailVerified` to already be true, so the anti pre-hijacking guard added for
Google and Azure AD applies unchanged. The merge trusts the IdP's
`email_verified` claim, as it already does for Google and Azure AD.

`checkIfUserShouldBelongToOrg` accepts `OIDC` alongside Google and Azure AD; this
has no effect unless `ORGANIZATIONS_AUTOLINK` is enabled.

### Not covered

The real OAuth negotiation was never exercised: discovery, PKCE and the code
exchange need a live IdP. The tests cover claim handling and identity linking
only, so a manual run against a real Keycloak instance is still advisable before
enabling this in production.

Every new variable is documented in `.env.example`. Verified with
`type-check:ci` (9/9), `TZ=UTC yarn vitest run packages/features/auth/lib` (131
green across 8 files), and Biome.

## [7.3.1] — 2026-08-17

Closes the last `high` advisory v7.3.0 left open, on `nodemailer` — bumped
7.0.12 → 9.0.5.

The advisory: the message-level `raw` option bypassed `disableFileAccess` /
`disableUrlAccess`, allowing arbitrary file read and full message forgery
(fixed in 9.0.1). The bump also clears five more advisories on the same
package — SMTP command injection via `envelope.size` and via CRLF in the
transport name, CRLF injection in `List-*` header comments, a `jsonTransport`
bypass of the same file/url access flags, and improper TLS certificate
validation when fetching OAuth2 tokens.

Three breaking changes sit between the two versions; none applies here:

- `8.0.0` renames error code `NoAuth` to `ENOAUTH` — neither is referenced in
  this repository.
- `9.0.0` makes remote content fetches validate TLS certificates by default
  (attachment `href`/`path`, OAuth2 token endpoints, proxy `CONNECT`). The two
  templates that attach transcripts fetch them themselves and pass a `Buffer`
  as `content`, so nodemailer issues no request of its own; `icalEvent` is
  likewise inline through `generateIcsFile`; and `detectTransport()` produces
  neither an OAuth2 transport nor a proxy. Distinct from the SMTP connection's
  own `tls.rejectUnauthorized`, which this change does not touch and which
  stays driven by `serverConfig` — self-hosters on a self-signed SMTP
  certificate are unaffected.
- `7.0.0` (SESv2 SDK) predates the version in use.

`@types/nodemailer` moved 6.4.5 → 8.0.1 in the same pass, the old types still
describing nodemailer 6. Nodemailer still ships no types of its own, so the
`@types` package remains necessary.

Production advisories 106 → 100, highs 29 → 28. No new advisory. Verified with
`type-check:ci` (9/9), `TZ=UTC yarn vitest run packages/emails
packages/features/auth/lib` (129 green across 13 files), and Biome.

## [7.3.0] — 2026-08-17

Fork synchronised with `upstream/main` up to #29940, and the security
`resolutions` block brought back up to date.

### Upstream sync

Nineteen commits cherry-picked with `-x`; `git cherry` confirmed the other
twenty-eight upstream commits were already applied to the fork. Notable ones:
`parseIpFromHeaders` now trims whitespace (#29857) — untrimmed headers let a
crafted `X-Forwarded-For` slip past the IP banlist; all seat payments are
refunded when a paid seated booking is cancelled (#29685); cancelled bookings
send `METHOD:CANCEL` in their ICS (#29708); `customReplyToEmail` is no longer
dropped when `hideOrganizerEmail` is set (#29940); `getEventLocationType` is
renamed to `getLocationByType` (#28567).

One conflict, in `markdownToSafeHTML.ts` and `markdownToSafeHTMLClient.ts`:
#29648 rewrites the `.replace()` chain the fork had amended for SEC-203. Both
intents are kept — the fork's `rel="noopener noreferrer"` on every new-tab link
**and** upstream's `h1`/`h2` rendering.

### Security — dependencies

The CI `security-audit` job was already failing: it blocks on
`yarn npm audit --severity critical` and three critical advisories were open.
None of them comes from the sync — no cherry-picked commit touches a manifest.
The cause is that the security `resolutions` block had drifted, several entries
pinning a version that had since become vulnerable (`axios` held at 1.15.0 when
the fix landed in 1.16.0, likewise `tar`, `form-data`, `multer`, `hono`,
`protobufjs`).

- `next-auth` 4.24.13 → 4.24.15 — GHSA-7rqj-j65f-68wh: the email normaliser
  validates the address *before* Unicode normalisation, so an `@` homoglyph
  bypasses account matching on the magic-link flow. The only one of the three
  criticals on a real authentication path, and on a flow this fork already
  hardened (SEC-008).
- `tar` 7.5.11 → 7.5.22 (decompression DoS, via `sqlite3` ← `saml-jackson`) and
  `websocket-driver` 0.7.4 → 0.7.5 (message corruption, via `faye-websocket`).
- Markdown path, widened by #29648 now that headings render: `sanitize-html`
  2.17.0 → 2.17.7 (incomplete URI scheme validation let `javascript:` through
  `action`/`formaction`/`poster`), `dompurify` 3.3.2 → 3.4.13, `linkify-it`
  5.0.0 → 5.0.2 (quadratic DoS on attacker text).
- `next` 16.2.3 → 16.2.12 on `apps/web` — App Router middleware bypass, SSRF via
  rewrites, Server Actions DoS. Docs and example workspaces aligned too: no
  production code, but they accounted for 43 advisories and drowned the signal.
- `axios` 1.19.0, `form-data` 4.0.6, `multer` 2.2.0, `hono` 4.13.2,
  `protobufjs` 7.6.5, `@xmldom/xmldom`, `brace-expansion`, `nanoid` 3.x,
  `js-yaml` 4.3.1, `fast-uri` 3.1.5.

Production advisories 265 → 106; criticals 3 → 0; highs 93 → 29. No new
advisory, no major-version change, no new peer-dependency warning.

### Still open

`nodemailer` stays on 7.0.12 with a `high`: the message-level `raw` option
bypasses `disableFileAccess`/`disableUrlAccess`, allowing arbitrary file read.
The fix requires 9.x — a major on the email path, deliberately left to its own
change. The remaining highs are mostly build-tooling DoS (`vite`, `postcss`,
`glob`, `tmp`, `svgo`) or transitives not reachable from a request.

## [7.2.1] — 2026-07-15

The 2FA login screen returned a bare "something went wrong" for every kind of
failure. The two-factor branch of `authorizeCredentials` had three unguarded
throw sites — `symmetricDecrypt`, `totpAuthenticatorCheck`, and the dynamic
import of `@calcom/lib/totp`. None was caught or logged, so a raw exception
escaped `authorize()` and reached the client as an **unmapped** error code,
which the login view renders through its `t("something_went_wrong")` fallback.
That message is indistinguishable from a wrong password, a wrong code, or a
rate limit, and it left no trace in the logs whatsoever. v7.0.4 instrumented
the OAuth path but left the classic and 2FA branches silent.

Each throw site now logs and maps to a known `ErrorCode`:

- `2fa-secret-decrypt-threw` — key does not match the ciphertext, or corrupt row
- `2fa-totp-check-threw` — bundle import failure, or non-base32 secret
- `2fa-secret-bad-length` — decrypted, but unexpected length
- `incorrect-2fa-code` — genuinely wrong TOTP
- `incorrect-password` / `no-password-hash` — classic credentials path

The decrypt log carries `storedFormat` (`v1-cbc` / `v2-gcm`). A wrong key and a
corrupted row raise the same exception; the payload's format is what tells them
apart.

User-visible change: these failures now surface as `InternalServerError`, which
the client maps to a real message. The previous bare error literally meant
"unrecognised error code".

This release is observability only — it changes no authentication logic.

- `next-auth-options.ts`: catch, log and map the three throw sites; instrument
  the classic credentials path.
- `crypto-clever.ts`: `isLegacyCiphertext` is now read at runtime, so its
  docstring no longer claims it is test-only.
- `next-auth-options.test.ts`: 5 cases, one per mapping. The two covering the
  raw throws fail against the unpatched code.

## [7.0.5] — 2026-05-27

Team invitations were effectively broken end to end. The "Accept invite"
button in the invite email linked to
`/auth/login?callbackUrl=/teams?inviteToken=…`, which (a) targeted `/teams` —
a route that does not exist in this fork (only `/settings/teams`) — and (b)
left the nested `?inviteToken=` unencoded, so it was parsed as a param of
`/auth/login` and dropped. The in-app team list also showed pending invites
with only a "pending" badge and no way to accept them; clicking the row
navigated to the team profile, which threw `FORBIDDEN` and rendered as
"Team not found".

- `inviteMember.handler.ts`: point `joinLink` at the existing `/settings/teams`
  route with a properly URL-encoded `callbackUrl` carrying the invite token.
- `settings/teams` view: add Accept/Decline buttons on pending invites,
  auto-accept the matching invite when arriving via `?inviteToken=`, and stop
  linking pending teams to the profile page (which 403s for non-members).
- `inviteMember.test.ts`: new tests covering the encoded invite link and the
  no-account no-op.

The backend `acceptOrLeave` handler already supported both tokenless in-app
accept and the token defense-in-depth path, so it was unchanged.

## [7.0.4] — 2026-05-23

Follow-up to v7.0.3. The previous fix only triggered when `user.password.hash`
was null, which left **hybrid accounts** broken — e.g. an account created
through email/password that later linked Google. The signIn callback would
correctly redirect those to TOTP, but `authorizeCredentials` then fell into
the classic credentials branch with an empty `password` field and rejected
the login. Discovered in production with `idP=GOOGLE`, `hasPasswordHash=true`,
`twoFactorEnabled=true`.

Authorization mode is now driven by the **presence of `totpToken`**, not by
the absence of a password. The signed JWT (HS256, 2-min TTL, issued by the
signIn callback after the IdP step) is the canonical proof of having
completed OAuth — its presence routes the request through the OAuth+2FA
branch regardless of whether a password is also set on the account.

- `next-auth-options.ts`: split authorize logic into `isOAuthContinuation`
  (totpToken present, JWT verified, idP !== CAL, totpCode present) vs
  classic credentials. Adds instrumentation at every reject point
  (`authorize:entry`, `:user-lookup-result`, `:reject:user-not-found`,
  `:reject:user-locked`, `:reject:rate-limit`, `oauth-2fa-*`) so future
  regressions are diagnosable from logs alone.
- `next-auth-options.test.ts`: new test for the hybrid case
  (password hash + idP=GOOGLE + 2FA + valid JWT → success).

Operational note: this fork's rate limiter (`packages/lib/rateLimit.ts`)
fails closed in production when `UNKEY_ROOT_KEY` is missing or its key lacks
`ratelimit.*` permissions. The same login symptom (`401` with no
`authorize:entry` log) will appear if Unkey returns a permission error,
since `checkRateLimitAndThrowError` runs before any auth logic. See
SEC-200 docstring in `rateLimit.ts`.

## [7.0.3] — 2026-05-22

Hotfix: Google/Azure OAuth users with 2FA enabled could no longer complete login.
Upstream #25563 simplified the credentials provider authorize flow and removed
the branch that allowed OAuth users (no password hash) to authenticate via TOTP
alone. After the IdP step the signIn callback still redirects to
`/auth/login?totp=<signed JWT>`, but the TOTP form submission was then rejected
with `IncorrectEmailPassword` because the user has no password.

We re-allow this path under a stricter contract: the JWT issued by the signIn
callback is now forwarded as a hidden credential (`totpToken`) and re-verified
inside `authorizeCredentials`. The password check is skipped only when (a) the
user has no password hash, (b) `identityProvider !== CAL`, (c) a valid
unexpired JWT (HS256, matching issuer/audience) is supplied, and (d) its email
matches the user. The existing TOTP code check still runs unchanged.

- `packages/features/auth/lib/verifyTotpLoginJwt.ts` (new)
- `packages/features/auth/lib/next-auth-options.ts`: accept `totpToken`; gated
  bypass of password check for OAuth users; preserves all previous reject paths.
- `apps/web/modules/auth/login-view.tsx`: forward `?totp=` query param as
  `totpToken` in `signIn("credentials", …)`. Also seed `email` via
  `useForm({ defaultValues })` when arriving on the TOTP step from the JWT
  redirect — the email input is not rendered in 2FA mode, so without a
  seeded default the Zod schema rejected `email: undefined` and
  `handleSubmit` silently swallowed the click.
- Tests: 4 new cases in `next-auth-options.test.ts` (happy path; email mismatch;
  invalid/expired JWT; CAL user with JWT still rejected). 41/41 passing.

## [7.0.0] — 2026-05-22

Closes the 5-sprint security audit remediation (Sprints 0 → 4). 62 commits, 193 files,
+14 581 / -472 lines. ~47 tickets resolved in code; remaining items deferred to
`audit/OPS_TODO.md` (ops/PM responsibility).

This is a **major** release: several behavioural defaults change in ways that are visible
to operators and end-users. See **Breaking Changes** below.

### Breaking Changes

- **Password minimum length raised from 7 to 12 characters.** Existing users keep their
  passwords; new sign-ups and password resets are rejected below 12. [`SEC-005`]
- **Admin tRPC routes optionally require 2FA** via `REQUIRE_2FA_FOR_ADMIN=true`. Off by
  default in this release; flip after admins enroll. [`SPRINT3-041`]
- **`teams.create` defaults `isPrivate=true`.** Previously public-by-default.
  [`SEC-307+308-FORK`]
- **Per-user team-creation quota.** `MAX_TEAMS_PER_USER` (default 50). [`SEC-303-FORK`]
- **Admin team deletion refuses to drop teams with future ACCEPTED/PENDING bookings**
  unless `force: true` is passed. [`SEC-306-FORK`]
- **`adminList` returns `{ teams, nextCursor }`** instead of a bare array. Callers must
  paginate. [`BUG-101-FORK`]
- **`requireMember` returns `{ id: null, isSyntheticAdmin: true }`** for system admins
  instead of fake `id: -1`. Update any downstream consumers reading `.id` blindly.
  [`BUG-102-FORK`]
- **Avatar / team-image upload caps tightened.** `imageField` 1 MiB → **256 KiB** with
  MIME `refine` (`png|jpe?g|svg+xml|webp`); base64 avatar route hard-capped at 8 MiB with
  PNG/JPEG magic-bytes validation. [`SEC-015`, `SEC-304-FORK`]
- **`/api/logo` capped at 5 MiB** (returns 413 above). [`PERF-011`]
- **Markdown links emit `target="_blank" rel="noopener noreferrer"`.** [`SEC-203`]
- **CSP enforced on `/auth/login` and `/login`**, Report-Only everywhere else;
  `script-src` reduced to `'nonce-{nonce}' 'strict-dynamic'`. Inline scripts without the
  nonce will be blocked once Report-Only is flipped to enforce. [`SEC-201`, `SEC-205`]
- **Reset-password tokens are atomically consumed** via `updateMany({ where: { id, expires: { gt: now } } })`.
  Tokens are single-use; double-submits return 404. [`BUG-002`]
- **`/api/auth/two-factor/totp/disable` always requires password**, even for OAuth-only
  identities. [`SEC-011`]

### Added

- `FORK-NOTES.md` — branch model, shim pattern, divergence inventory, rebase procedure
  against upstream. [`FORK-301-FORK`]
- `audit/REMEDIATION_STATUS.md`, `audit/OPS_TODO.md` — sprint-by-sprint remediation
  tracking and ops backlog.
- `packages/prisma/migrations/MIGRATIONS.md` — documents the `CREATE INDEX CONCURRENTLY`
  pattern and `@prisma:no-transaction` directive. [`BUG-011`]
- `packages/features/audit-log/adminAuditLog.ts` — structured `recordAdminAction` audit
  trail (`granted` / `denied` outcomes, actor, target, reason) wired into every admin
  tRPC handler. [`SEC-305-FORK`]
- `packages/lib/crypto-clever.ts` — externalised AES-256-GCM logic with `v2:` prefix
  shim; reduces `crypto.ts` divergence from upstream to 3 lines. [`FORK-REFACTOR`]
- `packages/trpc/server/routers/viewer/webhook/authorization-clever.ts` — externalised
  webhook authorization helpers; `util.ts` diff vs upstream now ~5 lines. [`FORK-300-FORK`]
- OAuth refresh in-process mutex via `Map<userId::appSlug, Promise>` to coalesce
  concurrent token refreshes. [`SEC-107`]
- SSRF validation for CalDAV and ICS feed URLs. [`SEC-104`]
- Sentry `beforeSend` PII scrubbing with edge-runtime guard. [`RGPD-302`]
- Renovate config with `rangeStrategy: pin` and `@radix-ui/*` grouping. [`SEC-309-FORK`]
- GitHub Actions workflows: Semgrep (OWASP/TS/React/Node/secrets) + CodeQL
  (`security-extended`), both uploading SARIF. [`FORK-302-FORK`]
- `isSillyEnabled(log)` helper guarding hot-path `logger.silly` call sites
  (`EventManager`, `getBusyTimes`). [`PERF-002`]
- DST-aware `getWorkingHours` via optional `forDate` on `relativeTimeUnit`. [`BUG-004`]
- DST-aware `getUTCOffsetByTimezone(zone, date)` in booking time-bounds validation.
  [`BUG-003`]
- Recurring booking creation batched at 5 concurrent (`Promise.all` bounded). [`BUG-006`]
- `adminList` cursor pagination (`take: limit + 1`, `nextCursor`). [`BUG-101-FORK`]
- Invite email + atomic invite-token consumption. [`SEC-302-FORK`, `BUG-100-FORK`]

### Changed

- `EnvVars`: new `REQUIRE_2FA_FOR_ADMIN`, `MAX_TEAMS_PER_USER` (default 50),
  `MAX_BASE64_IMAGE_BYTES`. See `.env.example`.
- `getCspHeader` accepts a tri-state `{ mode: "enforce" | "report-only" | "off" }` in
  addition to the legacy `{ shouldEnforceCsp }` signature.
- `apps/web/proxy.ts` matcher broadened to cover all page paths for CSP injection.
- Lark / Feishu / Webex calendar+video adapters no longer swallow OAuth errors silently
  (`catch (err) { logger.warn(..., err); throw }`). [`BUG-007`]

### Fixed

- Reset-password token race condition (atomic consume). [`BUG-002`]
- Booking time-zone DST handling at slot boundaries. [`BUG-003`]
- Working-hours DST handling. [`BUG-004`]
- Recurring booking unbounded parallelism. [`BUG-006`]
- Webhook authorization branching (5-line diff vs upstream now isolated in
  `authorization-clever.ts`). [`FORK-300-FORK`]

### Security

This release closes ~47 audit findings. Headline tickets:

| ID                  | Theme                                                  |
| ------------------- | ------------------------------------------------------ |
| `SEC-005`           | Password min length 7 → 12                             |
| `SEC-011`           | 2FA disable requires password (incl. OAuth identities) |
| `SEC-015`           | Avatar base64 upload size + magic-bytes                |
| `SEC-104`           | SSRF validation (CalDAV, ICS feeds)                    |
| `SEC-107`           | OAuth refresh mutex (no concurrent refresh)            |
| `SEC-201` `SEC-205` | CSP Report-Only rollout + script-src tightened         |
| `SEC-203`           | Markdown links `rel="noopener noreferrer"`             |
| `SEC-302-FORK`      | Invite email + atomic token consumption                |
| `SEC-303-FORK`      | Per-user team-creation quota                           |
| `SEC-304-FORK`      | Team imageField size + MIME refine                     |
| `SEC-305-FORK`      | Admin audit trail (structured `recordAdminAction`)     |
| `SEC-306-FORK`      | adminDelete refuses future bookings without `force`    |
| `SEC-307+308-FORK`  | `teams.create` defaults `isPrivate=true`               |
| `SEC-309-FORK`      | Strict-pin Radix, Renovate config                      |
| `RGPD-302`          | Sentry PII scrubbing + edge-runtime guard              |
| `FORK-300/301/302`  | Webhook auth shim, fork notes, Semgrep+CodeQL          |

### Deferred (tracked in `audit/OPS_TODO.md`)

- Flip `REQUIRE_2FA_FOR_ADMIN=true` after admin enrollment.
- Flip CSP Report-Only → enforce after 48 h observation window.
- Wire admin-audit log to SIEM.
- Install Renovate GitHub App; enable GitHub Code Scanning (GHAS).
- Prisma indexes pending EXPLAIN ANALYZE on prod data (`SPRINT3-010/011/012`).
- Reset-token SHA-256 storage + schema migration (`SEC-007`, PM decision).
- ISR for public pages (`PERF-003`), `getPublicEvent` bundle (`PERF-009`).
- RGPD documentation: DPIA, `/privacy`, retention policy, breach notification
  (`SPRINT4-100..103`).
- Investigations: `INVEST-001..003`.
- P3 batched cleanup epic (~20 items): `SEC-004/010/013/014/016/017/108/207`,
  `BUG-008/010/012/014`, `PERF-006/007/008/100-FORK`.

### Notes

- This fork is now tagged `v7.0.0`. Upstream Cal.com `v6.x` continues on its own line;
  see `FORK-NOTES.md` for rebase procedure.
- The monorepo root `package.json` is bumped from `0.0.0` to `7.0.0` to track the fork
  release line; `apps/web/package.json` is bumped from `6.2.0` to `7.0.0` accordingly.
- Pre-remediation baseline preserved as tag `pre-remediation-20260520`. Sprint
  checkpoints: `sprint-0-closed` … `sprint-4-closed`.

[7.0.0]: https://github.com/sebartyr/cal.diy/releases/tag/v7.0.0
