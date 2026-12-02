# Public readiness — VisionVend/.github

This repo is **already public**, so everything below is already visible.
This list flags what is questionable rather than deleting David's content
silently. Nothing in this pass was removed as "not David's": all 9 files
are his (sole contributor `Data-based-eng`, 8 commits, all authored
"Data", 2026-10-20 to 2026-10-27). The one third-party-derived file,
`CODE_OF_CONDUCT.md`, is an attributed adaptation of the Contributor
Covenant, version 2.1, and stays.

## Flagged — kept, needs David's decision

1. **Internal operating rules are public — `CONTRIBUTING.md`.**
   Written as an internal org handbook: Secure Vault for credentials,
   Trash-only deletion, repo-transfer redirect cases
   (`vv-capture` / `vv-capture-fork-legacy`, `visionvend-cam`), and the
   statement "VisionVend repos are private" — in a public repo.
2. **Security posture is described in public — `SECURITY.md`.**
   Scope notes state that several VisionVend services run on LAN /
   Tailscale networks with unauthenticated endpoints by default (hub
   dashboards, camera bridges, training consoles) and that deployed kits
   may still run default or placeholder credentials. Useful for
   reporters; also a map for anyone else.
3. **Licensing internals are public — `LICENSE-GUIDANCE.md`.**
   Names `visionvend-cam` as GPLv3 (a fork of MiBee Cam), states that
   several org repos carry license contradictions, and records the
   free-models-only rule for 3D models. It also says the org repos are
   "currently all private", which is no longer true for this repo.
4. **Broken owner references (October 2026 name scrub).**
   The scrub that removed the owner's name, phone, and location from
   this public repo also left broken sentences in the health files:
   `CONTRIBUTING.md` ("without 's explicit approval", "needs 's
   explicit word first", "anything  will act on"), `LICENSE-GUIDANCE.md`
   ("without 's approval"), `.github/PULL_REQUEST_TEMPLATE.md` ("this PR
   has 's explicit approval to merge"), and `CODE_OF_CONDUCT.md`
   ("reported to the org owner (, via the business contact...)").
   The owner's name appears nowhere in this repo.
5. **Contact references point at a contact that is not there.**
   `CODE_OF_CONDUCT.md` and `SECURITY.md` both direct readers to "the
   business contact in `profile/README.md`", but the Contact section was
   removed from the profile on 2026-10-27 (commit `8d8edf4`). Security
   reporting still works because `SECURITY.md` itself prints
   info@vision-vend.com. This pass deliberately did **not** re-add a
   contact section, pricing, or a repository list to the profile:
   all three were removed on purpose on 2026-10-27 (commits `8d8edf4`,
   `abde348`, `44d0f9f`), and restoring any of them is David's call.
6. **Stale repo-table requirement.**
   `CONTRIBUTING.md` step 5 and the pull request template both require
   updating "the repo table in `profile/README.md`" whenever a repo is
   created or archived. The table, and then the plain repository list,
   were removed from the profile on 2026-10-27, so that gate cannot
   currently be satisfied as written.
7. **Git history still contains what was stripped.**
   Pricing, the contact section, the full repository table (with
   per-repo descriptions), and the removed owner details are all still
   readable in this public repo's history (commits before `44d0f9f`).
   Removing them from history would mean a history rewrite and
   force-push of a public repo — gated, not done here.
8. **No LICENSE in this repo — intentional, noted for completeness.**
   Per `LICENSE-GUIDANCE.md` there is deliberately no org-wide license
   file; GitHub does not inherit one from the `.github` repo anyway.

## What this pass changed

- `profile/README.md` rebuilt as a product landing page: David's
  positioning text kept verbatim, plus benefit, setting, and
  shopper-journey sections and a Mermaid journey chart. No pricing,
  no repository links, no contact details, no technical stack,
  no internal or how-it-works detail — matching the deliberate
  2026-10-27 stripping decisions recorded above.
- This flag list added. No other file was changed or deleted.
