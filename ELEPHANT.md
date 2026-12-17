---
> Team memory managed by elephant (github.com/tonone-ai/elephant). Commit this file: decisions, traps and context that every session should know.
---
2026-09-09 18:54 : feat(api): add saved funnel and goal resources and stats — @mike
2026-09-09 18:55 : feat(api): split performance and UTM analytics datasets — @mike
2026-09-09 18:58 : refactor(ui): use feature analytics and saved definition routes — @mike
2026-09-09 19:23 : feat(api): publish feature contracts and migrate SDK and MCP — @mike
2026-09-09 19:28 : docs(api): deprecate report routes and document migration compatibility — @mike
2026-09-09 23:01 : Make Umami MCP binary executable — @mike
2026-09-09 23:11 : Route legacy report APIs through compatibility handlers — @mike
2026-09-09 23:27 : Add date range, event, and session analytics tools to MCP — @mike
2026-09-09 23:36 : Add MCP tools for funnels, goals, segments, annotations, and performance metrics — @mike
2026-09-10 21:19 : Publish MCP with versioned API client dependency — @mike
2026-09-11 16:53 : wrap lavel in span to show title — @jorgemon.lopez
2026-09-11 09:56 : Fix reconciliation warning — @franciscao
2026-09-11 19:22 : Harden API test Docker setup and stabilize coverage fixtures — @mike
2026-09-11 20:39 : Update dependencies and add security overrides — @mike
2026-09-11 22:00 : Upgrade pnpm and refresh core React dependencies — @mike
2026-09-12 21:47 : Reject partial 2FA tokens and bind sessions to password fingerprints — @mike
2026-09-12 22:14 : Ignore websiteId when updating reports — @mike
2026-09-13 12:08 : Exclude deleted teams from access and invalidate join codes — @mike
2026-09-13 21:12 : Upgrade @umami/react-zen to 0.253.0 — @mike
2026-09-13 21:58 : Use menu trigger for team navigation and refine top navigation selectors — @mike
2026-09-13 22:30 : Update annotation date picker and place annotation actions beside chart legend — @mike
2026-09-13 23:06 : Remove controlled search value from website selector — @mike
2026-09-14 21:26 : Add Gitleaks secret scanning workflow — @mike
2026-09-15 11:46 : fix: separate identified sessions by distinct id — @franciscao
2026-09-15 13:48 : Support session property filters on segments. Closes #4507 — @franciscao
2026-09-16 10:13 : resolve git leaks error — @franciscao
2026-09-16 13:16 : Fix Postgresql/Clickhouse timezone inconsistencies. Closes #4541. Closes #3810. — @franciscao
[!!] 2026-09-16 20:49 : Fix API client path parameter handling and release version 3.4.0 — @mike
2026-09-30 10:27 : OIDC: send PKCE and authenticate with client_secret_basic — @alejandro.abraham
2026-09-30 10:31 : style: wrap discovery call way Biome formats it — @alejandro.abraham
2026-09-30 10:43 : OpenAPI: hand-authored contracts for OIDC login and callback routes — @alejandro.abraham
2026-10-01 13:24 : feat(brand): Umami's favicon is CHANWE orange bar-chart tile — @alejandro.abraham
2026-10-01 17:20 : feat(brand): CHANWE app veil with Umami icon, hand-off from Espacios — @alejandro.abraham
2026-10-01 21:43 : feat(brand): Satoshi as Umami body face via next/font/local — @alejandro.abraham
2026-10-01 21:49 : fix(fonts): Satoshi files from hub with corrected name tables — @alejandro.abraham
2026-10-02 10:18 : feat(brand): CHANWE theme layer — orange primary, slate neutrals, kit shell and charts — @alejandro.abraham
[!!] 2026-10-02 11:57 : ci: run on GitHub's standard runners; gitleaks via its CLI; drop upstream cloud deploy — @alejandro.abraham
2026-10-05 22:45 : feat: no sign-out button — @alejandro.abraham
2026-10-06 07:34 : feat: /signout page clears Umami's stored session — @alejandro.abraham
2026-10-06 08:09 : feat: Umami in CHANWE app shell, to brandbook — @alejandro.abraham
2026-10-06 11:17 : fix(auth): Umami sessions expire after 7 days — @alejandro.abraham
2026-10-08 00:08 : chore(brand): sync brand files from chanwe-brandbook c47129f (#4) — @alejandro.abraham
2026-10-08 12:48 : chore(brand): sync brand files from chanwe-brandbook fde5d60 (#5) — @alejandro.abraham
2026-10-10 14:47 : PDrive: rename Nextcloud to PDrive — @alejandro.abraham
2026-10-14 11:05 : Require 16-byte AES-GCM auth tags (Semgrep gcm-no-tag-length) — @alejandro.abraham
2026-10-15 10:35 : chore: add accurate .env.chanwe.example and ignore local .env files — @alejandro.abraham
2026-10-16 08:29 : docs(env): complete repository and service environment examples — @alejandro.abraham
2026-10-17 08:45 : feat(navigation): group web utilities and preserve desktop controls — @alejandro.abraham
2026-10-17 10:01 : feat(navigation): show shared account photo and profile summary — @alejandro.abraham
2026-10-27 08:31 : Umami 3.4.1-chanwe.1: upstream security fixes, Next.js 16.4.2, React 19.3.1 (#9) — @alejandro.abraham
2026-10-27 14:02 : brand: sync tokens from chanwe-brandbook 0.85.0 (canvas, pane, radii) — @alejandro.abraham
2026-10-29 12:16 : Brand copies: CHANWE v2 tokens (kit 0.93.0) — @alejandro.abraham
2026-10-29 15:39 : Brand copies: slate tint (kit 0.95.2) — @alejandro.abraham
2026-10-29 16:03 : App icons v2: brandbook's new icon for this app — @alejandro.abraham
2026-10-29 18:48 : Brand tokens from kit 0.97.0 (brand-v2 T1.4): space, control, type and plot groups — @alejandro.abraham
2026-10-30 08:46 : Favicon: app's v2 symbol in orange, no tile — @alejandro.abraham
2026-11-02 11:12 : CHANWE v2 in Umami (brandbook brand-v2.md, unification plan T5.4) — @alejandro.abraham
2026-11-02 14:24 : Umami: bar runs edge to edge above rail — @alejandro.abraham
2026-11-03 09:05 : Docs: es/en start_here, data-tree, guide; CHANGELOG; .env.example; local run — @alejandro.abraham
2026-12-16 22:30 : TRAP pnpm test locally on Node 26: ~17 files fail (localStorage undefined, timeouts) on clean dev too; CI (Node 22, DATABASE_URL dummy) is the gate. A worktree needs DATABASE_URL set and pnpm 12.3.4 (engines) — @sal
2026-12-17 12:00 : Umami runs on middle, not apps (2026-12-17): deploy with `ssh middle chanwe-update --infra umami --rebuild`; `ssh apps ...` finds no stack — @alga
