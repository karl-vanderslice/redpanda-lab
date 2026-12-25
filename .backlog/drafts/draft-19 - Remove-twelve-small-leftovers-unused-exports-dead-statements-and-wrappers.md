---
id: DRAFT-19
title: 'Remove twelve small leftovers: unused exports, dead statements and wrappers'
status: Draft
assignee: []
created_date: '2026-12-25T19:01:51Z'
labels:
  - sweep-2026-12
  - slop-audit
  - needs-owner
dependencies: []
references:
  - labs/agent-chat/server.mjs:8
  - labs/agent-chat/server.mjs:229
  - labs/common/default.nix:94
  - labs/common/model.nix:62
  - labs/pos/model.mjs:56
  - labs/pos/providers.mjs:50
  - app/public/app.js:37
  - labs/agent-messaging/inference.mjs:94
priority: low
type: chore
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SLOP AUDIT | Win: low | Risk: low

Twelve small pieces of code across the labs do nothing or repeat what is next to them. Each is minor, but together they are one quick reading. Four of them remove no whole line and only make a line simpler.

Confirmed findings by pattern: setting nobody changes 1, repeated branch 1, unused export 3, forwarding wrapper 2, repeated check 1, statement with no effect 3, needless fallback 1. A second reading confirmed every location.

Locations:
- `labs/agent-chat/server.mjs:8-9` (0 lines): `CHAT_TOPIC` and `MODEL_URL` overrides are only ever set to their own defaults; `labs/agent-chat/compose.yml:7-8` and `docs/labs/agent-chat.md:115-116` must change with them
- `labs/agent-chat/server.mjs:229-232` (3 lines): the HEAD branch repeats the static file fallback at 226-227
- `labs/common/default.nix:94` (0 lines): `kafkaClient` is exported but nobody reads it
- `labs/common/model.nix:62` (0 lines): `engine` is exported but nobody reads it
- `labs/pos/model.mjs:56` (1 lines): `same()` only forwards to `isDeepStrictEqual`; its five callers are in `labs/pos/server.mjs`
- `labs/pos/providers.mjs:50` (1 lines): `providerScope` checks the provider, then `request()` at line 25 checks it again
- `app/public/app.js:37` (1 lines): a second "use strict" in the middle of the file has no effect
- `labs/agent-messaging/inference.mjs:94-96` (0 lines): `chunk.toString()` on a stream that already yields text
- `labs/trading/public/app.js:101-106` (6 lines): builds market buttons that `labs/trading/public/index.html:18` already contains
- `labs/trading/public/app.js:25-27` (3 lines): ID fallback for browsers that could not run this page anyway
- `labs/terraform/default.nix:61-63` (3 lines): `provider`, `providerMirror` and `cliConfig` are exposed but nobody reads them
- `labs/sports/server.mjs:54` (1 lines): `fingerprint()` only forwards to `JSON.stringify`; two callers

**Win:** 19 lines removable in total (estimate from reading, nothing was changed or run).

**Risk:** low. No behavior should change. Keep two things in mind: a HEAD request must still not reach the chat API routes, and the market buttons matter only if someone adds a commodity to the server without editing the page.

**Direction:** Delete or inline each one.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: about 19 lines removed (estimate, confirmed by a second reading)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 None of the twelve listed leftovers remains
- [ ] #2 just check passes
- [ ] #3 The agent-chat, agent-messaging, point of sale, sports, terraform and trading end-to-end scripts pass
<!-- AC:END -->
