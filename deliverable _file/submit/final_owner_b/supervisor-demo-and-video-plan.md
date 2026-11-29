# Supervisor demonstration script and video/PDF assembly plan (Part E draft)

B prepared this walkthrough (`@Atip-Infa`) for [Issue #38 (`R3-B04`)](https://github.com/zerotwobook/fastTrack/issues/38) to accompany A's Student demonstration script in [PR #148](https://github.com/zerotwobook/fastTrack/pull/148). The original outline used a four-minute target because the course materials state four- and ten-minute limits.

## Joint narration timeline & B walkthrough script

- **Assessed target:** Must be recorded live against the **frozen Final assessed deployment** matching the exact Final Git tag, commit SHA, and Cloud Run serving revision (use synthetic accounts/URLs only; keep credentials, cookies, tokens, and internal secrets out of frame).
- **Preconditions:** Disjoint synthetic teams on the deployed Final instance — **Team A** (with Student A, Supervisor A, one active milestone for live `F-05B` / `F-06` walkthrough, and completed vs overdue work) plus **Team B** (for cross-supervisor `404` demonstration). Wait states during deadline expiry are rehearsed off-camera.

| Segment & Timing | Presenter | On-Screen Actions (Deployed Final App) | Narration / Evidence Point |
| --- | --- | --- | --- |
| `0:00–0:20` Intro | A + B | Show deployed landing/header & verified Final version/URL (or release slide referencing exact SHA & tag). | Introduce **fastTrack** (Theme 6 Course Project Management System), team (`@zerotwobook` & `@Atip-Infa`), goal, and exact Final assessed release identity. |
| `0:20–1:30` Student submit & Supervisor `v1` feedback | A + B handoff | A creates/shows Student work `v1`; **B switches to Supervisor A profile**, opens `v1`, saves version-specific feedback, then hands back to A for `v2` revision & `Version history` proof (`v1` feedback stays on `v1`, `v2` starts clean). | B demonstrates `F-04` / Lab 7 `6,000`-code-point feedback attachment tied strictly to `submission.version = 1` rather than mutating across revisions. |
| `1:30–2:25` Planning, lock & multi-team `F-08` Summary | B -> A | B opens Team A's unsubmitted milestone, edits details (`F-05B`), shows submitted milestone lock (no edit/cancel on `M` with history), then opens **`/summary`**: reads weighted completion (`X/Y`, e.g. `1/10 = 10.0%`), filters by **Overdue** + team, clicks a milestone, clicks **Back to summary** (filters/page preserved), and verifies out-of-range page recovery (`Go to page 1` / `"Page 2 (1 page total)"`). | Highlight single repeatable-read snapshot parity between `F-07` team progress and `F-08` multi-team summary, URL filter/page persistence, and `CANCELLED` denominator exclusion. |
| `2:25–3:10` Rule/access rejection & persistence | A + B | A shows Student deadline rejection (`F-03` no write on refresh); **B shows access isolation**: Student signed in sees no `Summary` nav & gets `Summary is restricted to supervisors` (`403`), and disjoint Supervisor B requesting Team A's milestone gets generic `Milestone unavailable` (`404`) without foreign disclosure; optionally confirm persisted records across deployed `/api/ready`. | Prove `BR-02`, `NFR-01/02`, and `NFR-03`: role guards, uniform foreign `404` non-disclosure, and PostgreSQL durability without data leaks. |
| `3:10–3:45` Engineering QA, CI & traceability wrap | B | Show concise summary visual: clean `Project_code/` modular layout, CI `test-and-docker` pass counts, `F08-STS-04` & `T-26` excerpts, two cross-sprint Issue/PR/review/release chains (S2 `#118` + S3 `#134`), and Final UAT status (`#36`). | Connect automated regressions (`unit`, `postgres:16.8` runtime, legacy tag upgrades, Unix-socket images, browser/accessibility widths `320–1440px` + `200%` zoom) directly to Final release readiness. |
| `3:45–4:00` Closeout | A + B | Recap completion status, honest known limitations/remaining scope, and immutable release tag/URL reference. | Joint sign-off on Final assessed delivery boundaries. |

## Recorded demonstration and closeout

- Both members appear in the [joint demonstration](https://youtu.be/yTT1OpPIbqo). It runs 2:08 and identifies the assessed application as version 1.0 Final.
- The report owner confirmed playback to completion while signed out. The [timestamp index](https://github.com/zerotwobook/fastTrack/blob/53533281186fd695a98cd657313deac7d95f8d47/deliverable%20_file/submit/final_owner_a/demonstration-video.md) records the available audio and playback evidence.
- The project owner confirmed the course submission. Joint package acceptance and GitHub publication are tracked in [G6](https://github.com/zerotwobook/fastTrack/issues/39).
