# Authority Studio — Cowork Workflow Playbook
**Last updated: 31 Aug 2026**
This document maps all recurring and one-off Cowork tasks across Authority Studio. Run these in order of priority. Each task has a prompt saved in the Monday health check notes or can be reconstructed from this document.
---

## Budget & Decision Framework

Agreed 23 Jul 2026, following a full all-time cost audit (see Cost Tracking section).

Runway commitment: ~$570/month in ad spend across Portrait, Presence, and VectorFI campaigns, reset from 23 Jul 2026 — not from original product launch dates — since the core funnel (empty-photo bug, watermark rendering, account-gate friction) was only fully fixed in the week leading up to this date. Prior spend was substantially testing a broken funnel, not a fair read of true product-market fit.

Evaluation horizon: 6 months from reset date — target checkpoint ~23 January 2027. Budgeted total ad spend over this window: approximately $3,400, plus separately tracked dev costs (e.g. anonymous auth ~$400) and existing infrastructure run-rate (Supabase, Vercel, Resend).

Decision framework at checkpoint (or earlier if a clear, unambiguous signal emerges sooner):
- If one product demonstrates materially stronger traction and scaling potential than the other two (Portrait currently shows the strongest engagement/CTR of the three) — increase ad spend on that product specifically
- The remaining product(s) shift to organic-only / minimal ad spend
- VectorFI specifically: before any decision to deprioritize, first test a significant price reduction, since price may be a more likely barrier there than product-market fit
- This is a pre-committed, bounded budget and timeline — not an open-ended spend — to allow a fair, patient test of the now-fixed funnel without requiring premature go/no-go calls on partial data

Google Ads account ownership: Bruno, Claude, and Cowork manage and execute all three Google Ads accounts (Authority Studio Portrait, Authority Studio Presence, VectorFI) directly. Minh has no involvement in Google Ads — this is intentionally kept separate from his development scope.
---

## Recently Fixed

### Admin Console — Presence 'View' button bug
Status: ✅ Fixed and verified live, 31 Jul 2026
Found by: Cowork investigation, 30 Jul 2026
What was wrong: Superadmin 'View' button on the Presence tab hung indefinitely for any report not owned by the logged-in admin account. Root cause: report.ts ownership check (report.user_id !== authUser.id → 403) had no admin bypass, since the admin View link opened the same URL structure as a regular customer's own report view. Confirmed via DevTools Network/Console on 3 test rows — 403 on reports not owned by the admin, success on the admin's own report.
Fix: Minh added a server-side superadmin allowlist check that only runs after the ownership check fails (zero added cost to normal customer requests), re-verified against the admin allowlist server-side each time (not browser-assertable), with access logging — every admin report view is now recorded (who opened what), intentional given this is someone else's career history being read.
Bonus catch during implementation: naive admin access would have silently consumed a customer's paid bundle credit when an admin opened their report. Minh caught this and built the admin path to bypass credit consumption entirely — verified zero credits touched on a real report.
Second, broader fix: the report page had no error handling at all for failed requests (403s, server errors, dropped connections) — it silently hung on the loading spinner forever with no message and no way out. This affected any user hitting any unexpected error on that page, not just admins. Now shows a proper error state with 'back to dashboard' and 'try again' options. Minh flagged this as a pattern worth checking on other pages — follow-up requested (see T2-J below).

### Error handling sweep — app-wide
Status: ✅ Fixed and verified live, 1 Aug 2026
What was found: Following the Presence admin View bug (silent infinite spinner on unhandled errors), Bruno asked Minh to sweep other pages for the same pattern. Minh checked all 23 pages and found 5 more instances:
- Presence account-creation dialog (the $39 paywall gate) — a failed sign-in left both buttons permanently dead on top of the filled-in form. The equivalent Portrait dialog already handled this correctly; the Presence copy never got the same fix. This is the most significant of the five, given it sits directly at the highest-intent purchase moment.
- Login, Signup, and password reset pages — could leave their only button spinning/disabled indefinitely, locking out a returning customer until they thought to reload.
- Generation progress screen — an unreadable job row could skip past every timeout, freezing the progress bar indefinitely.
- Minh's own earlier report-page fix was found to not fully reset state on error, still resulting in a spinner via a different path — corrected.
All verified on production by testing the actual failure path (not just the success path). Main flows now confirmed clean.
Context: this is the third distinct Presence-specific issue found and fixed within about a week (paywall bypass, missing free-tier teaser, and now this dialog freeze) — worth watching whether Presence conversion shows any real movement once this has had time to settle alongside anon auth's growing volume.
---

## MONDAY MORNING — WEEKLY HEALTH CHECK
Run every Monday. Takes 20-25 minutes.
Prompt: saved in Notes app as "AS Monday Health Check Prompt"
Covers:
- Supabase: signups, portrait jobs, presence reports, purchases, bypass rows, stuck jobs
- LemonSqueezy: orders, revenue, product status
- Resend: email delivery, duplicates, portraits ready, presence ready
- Google Ads: all 3 campaigns — clicks, CTR, spend, status
- GA4: full funnel data for Portrait and Presence
- Update Founder OS dashboard DATA object
- Commit index.html to github.com/bcpina/founder-os-dashboard
- Generate plain language weekly report → paste into Claude chat

**Update 5 Aug 2026 (health check):** First health check in 10 days (traveling 27 Jul – 4 Aug). New tooling gap discovered this run: GA4's events-drilldown view could not be used to pull individual event-level detail this week (see Section 5 GA4 funnel notes) — flagged as a new limitation to work around in future checks, separate from the checkout/purchase tracking gap in T1-B/T2-G. Google Ads (vectorfiapp@gmail.com — Authority Studio Portrait + Presence) was blocked/inaccessible during this session, so campaign status, spend, and CTR could not be independently re-verified this week — see "Current Campaign Status" below, which still reflects the last confirmed figures (27 Jul 2026) until next week's check confirms access is restored. VectorFI Google Ads (bcpina@gmail.com) was likewise not checked this week for the same reason.

**Update 10 Aug 2026 (health check):** Full weekly run, both Google accounts (vectorfiapp@gmail.com and bcpina@gmail.com) confirmed accessible and correctly identified this session. Geo-targeting fix effect (Afghanistan/Tanzania/Malaysia exclusion list, applied to both Authority Studio campaigns since last week): mixed result. Afghanistan traffic dropped 26 to 6 and Malaysia dropped 21 to 11 this week, but Tanzania actually rose 23 to 26 and remains the #1 country by active users — the exclusion list alone has not fully closed the gap. Root cause still open: the campaigns' "Location options" setting remains on "Presence or interest" rather than strict "Presence" on both Portrait and Presence campaigns (checked again this week, unchanged) — this is the more likely lever for fully resolving the anomaly, not yet actioned. Portrait page_view to upload_started conversion this week: 4.3% (7 of 162), essentially flat versus last week's 4.1% and still far below the 27 Jul baseline of 17.2% — the funnel leak has not recovered. Re-engagement send (T1-A pattern, cold-signups-first): correctly sequenced cold cohort first this time per the standing instruction below, but the very first send attempt returned 429 ("Weekly send cap reached") — the cap had not reset since the 6-7 Aug gap-fill send, which falls inside the same rolling 7-day window. Stopped immediately per protocol; 0 emails sent this session. Watermark (T3-E): re-confirmed no change since the 23 Jul completed audit below — status remains a passed audit with an open hardening recommendation (randomize the tiling pattern), not an unresolved vulnerability; no new report has been flagged to Minh this week.

**Update 17 Aug 2026 (status-check):** Ads reactivated ~14 Aug 2026 (3 days before this check) after a period paused; this is a status-check/first-read week, not a standard week-over-week comparison, given ads only just resumed and several changes shipped mid-week (new watermark design, GA4 analytics/CSP fix, photo-selection instrumentation). Google Ads geo-targeting fix (T2 anomaly): CONFIRMED FIXED this week -- "Location options" on both Portrait and Presence campaigns is now set to strict "Presence" (previously "Presence or interest"), the root cause flagged unfixed in the 10 Aug check. The 8-country exclusion list remains intact. City-level GA4 data for the post-resume window shows no trace of the Afghanistan/Tanzania/Malaysia traffic that previously anomalous -- consistent with the fix holding. GA4 CSP/analytics fix shipped this week -- prior weeks were undercounted by an unknown amount, so this week's GA4 totals are a fresh baseline only; do not compare against prior weeks. Photo-selection instrumentation (started_photo_selection, reached_8_photos, generate_pressed, photo_rejected, upload_failed) appears deployed but fired zero events in the post-resume window (very small sample, 19 active users) -- a first-read gap to monitor, not yet an alarm. Team-account flagging: confirmed no is_test/is_team-style column exists anywhere in the Supabase public schema -- flagging is not implemented at the database level. Re-engagement send (cold-signups-first): has NOT gone out this week despite the 7-day cap clearing around 13-14 Aug -- no matching send activity in Resend's Emails log or Broadcasts list. LemonSqueezy check blocked this session -- 2FA code required, only the user can supply it; orders/discount-code status not independently re-verified this week. Full week-over-week comparison should resume next Monday once there is a genuinely clean, comparable week.

**Standing instruction — re-engagement send order:** always send the cold-signups cohort first, then Portrait non-converters, then Presence non-converters. The weekly send cap is shared account-wide across all three cohorts, and cold signups is consistently the largest group — sending it first ensures it gets priority for available send slots before the cap is hit.
---
## TIER 1 — HIGH IMPACT (run when credits available)
### T1-A: Send Re-engagement Email Campaign
Status: Completed 19 Jul 2026
What: Send 4 email groups via Resend Broadcasts
Groups:
- Group 1: 10 Portrait completers → PORTRAIT20 discount
- Group 2: 8 Presence viewers → PRESENCE20 discount
- Group 3: 36 cold signups → WELCOME20 discount
- Group 4: 3 failed generation users → RETRY20 discount
Send order: Group 4 first → Group 1 → Group 2 → Group 3
Wait 30 minutes between groups
Discount codes: all created and Active in LemonSqueezy CareerVector store
Prerequisite: Minh to confirm branded templates ready + send files
Expected outcome: First revenue possible within 24-48 hours of sending
Summary: Re-engagement campaign sent 19 Jul 2026 — Group 4 (1 of 3 sent, only Joshua Redman found in Resend; other 2 failed-generation users from Minh's list could not be located), Group 1 (9 of 9 Portrait completers), Group 2 (7 of 8 Presence viewers, 8th recipient not found), Group 3 (18 of 18 cold signups). Total 35 of 38 targeted delivered, 0 bounces, 0 failures. Discount codes: RETRY20, PORTRAIT20, PRESENCE20, WELCOME20 — all expire 31 Jul 2026.
**Update 20 Jul 2026:** Weekly health check re-checked Broadcasts in Resend and found Group 1 (Portrait completers) now shows 1 bounce (8/9 delivered, 11.1%) — a transient bounce that registered after the original 0-bounce verification. Redemptions since send: PORTRAIT20, PRESENCE20, WELCOME20, RETRY20 all still at 0 — no conversions from the campaign yet. Open/click rates remain unmeasurable because tracking is not enabled on the authoritystudio.app sending domain (see T2-C-adjacent note below).
**Update 22 Jul 2026:** Removed nstrndstneshan@gmail.com from the "Portrait completers" Resend segment after Bruno sent that recipient a manual, out-of-band email directly (not via the automated Broadcast). All discount codes still show 0 redemptions.
### T1-B: Pull GA4 Funnel Data
Status: Completed 18 Jul 2026
Summary: 14-day pull (Jul 4-17) shows healthy top-of-funnel (220 Portrait page views, 55 Presence page views, 83.5% mobile) but a severe mid-to-bottom funnel tracking gap — Portrait converts page_view to purchase at just 0.9% with only 1 checkout_started event logged against 2 purchases, and Presence shows 0 presence_purchase_completed events in the period, pointing to broken/missing checkout and purchase event tracking as the real paywall blocker, not traffic quality.
- Portrait: 52 uploads → only 20 previews (61% drop before paywall)
- Portrait: 2 purchase events with 1 checkout — tracking bug flagged to Minh
- Presence: analysis rate only 1.8% — very low top of funnel engagement
- 83.5% mobile traffic — mobile upload experience flagged for investigation
Pull:
- Portrait funnel: page_view → upload_started → preview_generated → checkout_started → purchase_completed
- Presence funnel: page_view → analysis_started → results_viewed → checkout_started → purchase_completed
- Conversion rate at each step
- Mobile vs desktop split
- Top 3 countries
- Average session duration on each product page
Expected outcome: Identifies exact paywall drop-off point to inform conversion fix
**Update 20 Jul 2026:** 7-day pull (Jul 13-20) confirms the tracking gap is still present and now looks worse in isolation: Portrait went page_view (206) → upload_started (50, 24.3%) → preview_generated (20, 40.0%) → checkout_started (0) — zero checkout events despite 20 previews generated. Presence is effectively flat: page_view (27) → analysis_started (0) → results_viewed (1) → checkout_started (0). Both checkout_started and purchase_completed events read zero across both funnels this week, which matches this week's real $0 revenue/0 purchases in Supabase, but the complete absence of checkout events even for users who reached preview strongly suggests the GA4 checkout event simply isn't firing, not that nobody attempted to buy. See task T1-F below.
**Update 22 Jul 2026:** Third consecutive weekly pull (Jul 15-21) with the identical pattern: Portrait page_view (184) → upload_started (35) → preview_generated (10) → checkout_started (0) → purchase_completed (0). Presence: page_view (24) → analysis_started (0) → results_viewed (1) → checkout_started (0) → purchase_completed (0). Zero checkout/purchase events three weeks running despite real users reaching preview each week — this is now a well-established tracking gap, not noise. Still waiting on Minh (T1-F/T2-G).
**Update 27 Jul 2026:** Fourth consecutive weekly pull (Jul 20-26), same pattern: Portrait page_view (116) → upload_started (20, 17.2%) → preview_generated (8, 40.0%) → checkout_started (0) → purchase_completed (0). Presence: page_view (31) → analysis_started (1) → results_viewed (1) → checkout_started (0) → purchase_completed (0). Encouragingly, Portrait's upload→preview conversion rate this week (40.0%) matches the best week seen so far (also 40% two weeks ago) and is well above last week's 28.6% — the mobile/upload-flow fixes appear to be helping at that stage even though checkout/purchase tracking is still fully broken. Also newly noticed this week: the event `portrait_preview_generated` (8 events) and the older `preview_generated` (6 events) both fired in the same week — two different event names apparently tracking the same action, likely a legacy/duplicate instrumentation left over from before the per-product event rename referenced in T2-H. Worth a quick check with Minh on whether the old generic events can be retired now that the per-product ones are live, to avoid double-counting or confusing future funnel pulls.
### T1-C: Fix Portrait Keyword — Add Exact Match Negatives
Status: READY TO RUN
What: ai professional photo generator (QS 5, 35% of Portrait budget) is triggered by generic terms
Add as exact match negatives to Portrait campaign:
[ai image generator]
[ai photo generator]
[free ai image editor]
[free ai image generator]
Expected outcome: ~$15-20/month saved, QS improvement over time
### T1-D: Mobile Upload Experience Audit
Status: Completed 18 Jul 2026
What: 83.5% of traffic is mobile. Test the full Portrait upload flow on mobile viewport — file picker, photo upload, quality check, generation progress screen
Specifically check: does drag-and-drop work on mobile? Is the minimum 8 photos requirement clear? Does the progress screen display correctly on small screens?
Expected outcome: Identifies mobile friction causing 61% upload-to-preview drop-off
Summary: Audited the mobile upload flow for Authority Studio. Browser viewport resize did not propagate to actual page rendering in this environment (confirmed via window.innerWidth staying at desktop width), so structural findings below are verified but visual layout specifically at 390px is inferred, not confirmed - tested at desktop width per your direction. Reaching the upload step takes 1 tap from the CTA, and the 8-photo minimum is stated clearly 3 times, but a mandatory account-creation gate (Google OAuth or email/password) blocks users right at the Generate Portrait Previews click with no guest path - this directly explains the Supabase-confirmed gap where 43 of 52 uploaders never triggered a backend job. Error handling for under-8 photos is passive (Generate button just stays disabled, no live photo count or explicit message), and the landing page hero has a fade-in animation that sticks at roughly 26% opacity until the user scrolls, creating a blank-feeling first impression. Ratings (desktop-width, unconfirmed at true 390px): Landing page 3/5, Navigation to upload 4/5, Upload interface 3/5, Error handling 2/5, Progress screen 4/5. Top friction points: mandatory account creation at the generation step, no live feedback on photos still needed, and the stuck hero animation. Top fixes: allow guest generation with account creation deferred to results/checkout, add a live X of 8 photos selected counter with camera-roll guidance, and fix the hero fade-in to complete on load without requiring a scroll.
### T1-E: Brief Minh on Mobile Upload Fixes
Status: Ready to run
What: Mobile audit found 3 concrete conversion blockers - mandatory account-creation gate at the Generate click with no guest path, passive error handling for under-8-photo uploads (no live count or clear message), and a landing page hero animation that sticks at ~26% opacity until scroll
Expected outcome: Minh implements guest-mode generation (account creation deferred to results/checkout), live photo-count guidance, and fixes the stuck hero animation - directly targeting the 43/52 upload abandonment gap confirmed in the Supabase investigation
### T1-F: Investigate GA4 Checkout Event Tracking Gap
Status: NEW — needs scoping with Minh
What: Both Portrait and Presence funnels show zero checkout_started and purchase_completed events in GA4 across two consecutive weekly pulls (14-day and 7-day), even in weeks where users reached preview_generated (Portrait, 20 this week) or where real purchases exist elsewhere in the stack. This points to the checkout event simply not firing client-side, rather than zero checkout attempts.
Ask Minh to: confirm the GA4 event trigger for checkout_started/portrait_checkout_started and presence_checkout_started is actually wired into the checkout button/flow, and test end-to-end with GA4 DebugView
Expected outcome: Restores accurate funnel visibility into the paywall step — currently the dashboard cannot tell the difference between "nobody is trying to buy" and "the tracking is broken"
---
## TIER 2 — HIGH VALUE (run after Tier 1)
### T2-A: Supabase Revenue Data Quality Audit
Status: IN PROGRESS — root cause identified 20 Jul 2026
What: Investigate $508 Supabase vs $40 LemonSqueezy revenue discrepancy
Query purchases table for all rows, identify which are sandbox/manual/fake
Give Minh precise list to clean permanently
Expected outcome: Clean revenue data, accurate dashboard figures
**Update 20 Jul 2026:** This week's health check re-ran the all-time revenue query against the Supabase project queried for weekly health checks (xqfrfbfukebhutrdxglv, "AI Portrait Generator App") and got $508.10 in "real" purchases, while LemonSqueezy's own dashboard shows only $1.10 all-time (3 lifetime orders — see T3-C). Checked LemonSqueezy's webhook configuration (Settings → Webhooks) and found it points to a **different** Supabase project (pfylwkwldztmrzzqkcvg) than the one being queried every week for this health check. This means the "purchases" table read for the weekly numbers may not be the one actually receiving live transaction data from LemonSqueezy — the $508.10 figure is very likely the same T3-C phantom/bypass rows (or similar), not real revenue, and the health check has potentially been reading from the wrong database this whole time. **Priority: confirm with Minh which Supabase project the production app.authoritystudio.app backend actually writes purchases to, and repoint either the webhook or the weekly query so they match.** See T2-F.
### T2-B: Fix VectorFI Google Ads Campaign
Status: ✅ Completed 23 Jul 2026 — removal verified by reloading the list after the change, not just clicking save
What: Campaign named "Search - USA" instead of "VectorFI - Search - Coast FIRE"
Issues: blocking negative keyword [fire number calculator] needs removal
Actions: rename campaign, remove blocking negative, confirm serving
Expected outcome: VectorFI ads start delivering correctly
Update 20 Jul 2026 (health check): Campaign name found as "VectorFI- Coast Fire" — a third distinct name, matching neither "Search - USA" nor the target "VectorFI - Search - Coast FIRE". The [fire number calculator] exact-match negative keyword was still active (confirmed on page 2 of a 28-item negative keyword list), not yet removed. Campaign status that week: Eligible (Limited by budget), 32 clicks, 615 impressions, 5.20% CTR, €1.47 avg CPC, €46.93 spend (bills in EUR, unlike the two Authority Studio campaigns which bill in USD — flagged so ad-spend totals aren't silently mixed across currencies).
Resolution 20 Jul 2026: [fire number calculator] negative keyword removed by Bruno directly in Google Ads. Campaign now serving correctly. Renamed to VectorFI - Coast Fire.
**Update 22 Jul 2026:** This week's health check re-checked the campaign and found it still not matching the intended "VectorFI - Search - Coast FIRE" name, and the negative-keyword list still contains entries blocking relevant traffic ([fire calculator] / [free fire calculator]). Campaign status this week: Eligible (Limited by budget), 48 clicks, 4.61% CTR, €70.31 spend. Either the 20 Jul fix didn't persist, was reverted, or a fresh set of conflicting negatives was added since — needs a direct check with Bruno/Minh on what changed. Reopening until confirmed stable across two consecutive weeks.
**Resolution 23 Jul 2026:** Re-fixed with reload-based verification after every step, to close out why the 20 Jul fix didn't hold. (1) Renamed campaign to "VectorFI - Search - Coast FIRE" — first save attempt appeared to revert on same-tab reload (replicating the original mystery), traced to an incomplete keystroke sequence; redone carefully with a triple-click select + verified typed text, confirmed via Google Ads' own network requests (CampaignService.Mutate → 200, followed by CampaignService.List refetch → 200) AND via an independent freshly-opened tab loading the same URL, which showed the new name persisting. (2) On the negative keyword list (27 entries), found [fire calculator] and [free fire calculator] present and removed both; [fire number calculator] — the third term originally flagged — was not present in the list at all (confirmed by reviewing every row alphabetically), so nothing to remove there. (3) Verified the removal in a brand-new tab (not the same tab used to make the change) navigated fresh to the negative keywords page: list now shows 25 entries (down from 27), with the list running cleanly from "free" straight to "house fire" — no trace of the removed terms — screenshot captured as verification evidence. (4) Campaign status confirmed "Enabled" / "Limited by budget" in the same fresh tab — a budget-pacing status, not a policy or negative-keyword blocking issue, so no separate serving problem. This closes out the discrepancy: the 20 Jul "fix" likely didn't fully save due to an incomplete UI interaction, not a mysterious reversion — the fix this week was independently confirmed to have actually persisted server-side before being marked done.
### T2-C: Resend Failure Email Audit
Status: READY TO RUN
What: Verify Minh's Part A automatic failure email is firing correctly
Check: any new failed jobs in Supabase → cross-reference Resend logs → confirm email sent
Also verify Joshua received reply to personal apology email
Expected outcome: Confirms automation working or flags gap to Minh
**Update 20 Jul 2026:** Partial evidence found opportunistically this week — 3 "Something went wrong with your portraits" emails were delivered this week, all to internal monitoring addresses (anhminh10a2hoa+postdeploy, +sweepguard, +stucktest), suggesting Minh has synthetic health-check probes wired into the failure-email pipeline and that it is firing correctly for those tests. No real user-facing failure emails were triggered this week (consistent with 0 stuck jobs and 0 bypass rows found in Supabase). Whether Joshua replied to the personal apology email is still not verifiable — Resend has no inbound receiving domain configured on authoritystudio.app, so reply tracking is unavailable via Resend for any of the above. Full manual verification with Minh still outstanding.
### T2-D: Portrait Upload Drop-off Root Cause
Status: Completed 18 Jul 2026
What: 32 of 52 uploaders never reached preview in last 14 days
Minh investigating: jobs between upload and completion in Supabase
Expected outcome: Determines if drop-off is abandonment or generation failure
Summary: Ran 7 Supabase queries on generation_jobs for the 14-day window. Only 9 job rows were created by 8 distinct uploaders (7 completed, 2 failed) — versus 52 portrait_upload_started events in GA4 for the same period, meaning roughly 43 people who started uploading never triggered a backend job at all. This gap, not backend reliability, explains most of the "32 never reached preview" figure. The 2 backend failures that did occur both passed quality check cleanly (8/8 photos) with no error_message logged, and neither user retried; one job also sat unresolved for 7.1 days before being marked failed, pointing to no active stuck-job monitoring. Verdict: primarily a client-side/mobile upload UX issue (consistent with 83.5% mobile traffic), with a secondary backend reliability gap worth a quick flag to Minh (silent failures, no retry/cleanup logic).
### T2-E: Presence conflicting negative keyword removed
Status: ✅ Completed 20 Jul 2026 — re-confirmed still holding 23 Jul 2026
What: Google flagged 'linkedin profile for job search' as conflicting negative blocking Presence ads
Fix: Removed by Bruno directly in Google Ads — Presence campaign exiting Limited status
**Update 23 Jul 2026:** Re-checked as part of the VectorFI verification pass. Read all 58 negative keywords currently on the Presence campaign (2 pages) — 'linkedin profile for job search' is genuinely absent, confirming the 20 Jul removal held. Scanned the rest of the list for anything else that might block legitimate Presence traffic: the remaining entries are the intentional navigational-negatives batch from an earlier fix (country/city names, "linkedin login/sign in", "resume", "cv", "template", etc., aimed at filtering job-seekers away from this LinkedIn-optimization product) — nothing looks newly or erroneously added. No action needed.
### T2-F: LemonSqueezy webhook wrong Supabase project
Status: ⏳ Waiting for Minh — flagged 20 Jul 2026
What: Webhook points to pfylwkwldztmrzzqkcvg but health check queries xqfrfbfukebhutrdxglv — root cause of $508 vs $1.10 revenue discrepancy
Expected outcome: Webhook repointed to correct project, revenue data trustworthy
**Update 27 Jul 2026:** Still unresolved — this week's Supabase all-time revenue query again returned $0.00 real revenue against the confirmed $1.10 LemonSqueezy figure, i.e. the reconciliation gap persists in its current (post-cleanup) form. No fix from Minh yet. Dashboard's LemonSqueezy Webhook status flipped from "unverified" to "broken" this week to reflect that this is now a confirmed, understood root cause rather than an open question.
### T2-G: GA4 checkout tracking fix
Status: ⏳ Waiting for Minh — flagged 20 Jul 2026, now 3 weeks running
What: Zero checkout_started and purchase_completed events for three consecutive weeks despite real funnel traffic. Events not firing on checkout click.
Expected outcome: Checkout events wired correctly, Google Ads optimising toward real conversion signals
**Update 22 Jul 2026:** Corroborating signal found this week — all 4 conversion actions in the Authority Studio Google Ads account (Purchase, Add to cart, Begin checkout, Sign-up) show "Needs attention" status in Goals → Summary. Consistent with the checkout/purchase events not firing client-side. Still unresolved, still needs Minh.
**Update 27 Jul 2026:** Re-checked all 4 conversion actions — all four still show "Needs attention." Fourth week running with zero checkout_started/purchase_completed events in GA4 (see T1-B). Not resolved by anything shipped since the 22 Jul check.
### T2-H: Google Ads conversion actions importing stale GA4 event names
Status: ⏳ Waiting for Minh — flagged 20 Jul 2026
What: Checked ads.google.com → Tools → Conversions (Authority Studio account, vectorfiapp@gmail.com) to confirm exactly which GA4 events the primary conversion goals import. Two distinct, separate problems found:
1. The primary "Begin checkout" conversion action (Account-default goal, Group 2) imports the event **checkout_started** — an old generic alias, not the current per-product events. This is a different, separate conversion action from portrait_checkout_started / presence_checkout_started, which also exist in the account (under the "Add to cart" bucket) and are also sitting at 0 — consistent with T2-G, the app-side event isn't firing.
2. The primary "Sign-ups" conversion action similarly imports the old generic event **preview_generated** instead of the current portrait_preview_generated.
Both stale conversion actions need repointing to the current per-product event names, on top of the T2-G fix to make the per-product events fire in the first place — repointing alone will not fix this if the underlying events still aren't firing, and vice versa.
Expected outcome: "Begin checkout" and "Sign-ups" goals repointed to portrait_checkout_started/presence_checkout_started and portrait_preview_generated respectively, so Google Ads bidding optimises against real, current conversion signals
### T2-I: All-time signup count keeps declining week over week
Status: NEW — flagged 22 Jul 2026
What: The fresh Supabase all-time signup count keeps coming in lower each week it's queried: 62 (13 Jul), 59 (16 Jul), 53 (20 Jul), 47 (22 Jul). All-time counts should never decrease. Most likely cause is an inconsistent query/filter (e.g. the test-email exclusion regex or a date-window bug) rather than real user deletion, but this hasn't been confirmed.
Expected outcome: Pin down why the query result keeps shrinking and lock in one authoritative, reproducible query for "all-time signups" so the figure can be trusted week to week
**Update 27 Jul 2026:** This week's fresh count came back at 52 — up from 47 (22 Jul), breaking the declining streak. This confirms the figure is not stable/reproducible in either direction and reinforces that the root cause is very likely query/filter inconsistency (e.g. which test-email patterns get excluded each run) rather than a real signal about user count. Still unresolved — needs one locked, documented query definition so this stops moving around week to week.
### T2-J: Error handling audit — other pages
Status: ⏳ Requested from Minh, 31 Jul 2026
What: Following the discovery that the Presence report page had no error handling (silent infinite spinner on any failed request), asked Minh to do a pass across other main pages (upload, generation progress, checkout, dashboard) to confirm they handle unexpected errors with a proper message rather than the same silent hang.
Expected outcome: Confirms or closes out this failure pattern across the rest of the app, not just the one page where it was found.
### T2-K: Google OAuth consent screen shows raw Supabase domain
Status: ⏳ Flagged to Minh, 1 Aug 2026
What: Google's Sign-in consent screen displays 'Proceed to xqfrfbfukebhutrdxglv.supabase.co' instead of a recognizable Authority Studio domain — flagged as a potential trust/conversion issue right at the sign-in step, since this looks like the kind of unfamiliar domain users are trained to be cautious of.
Expected outcome: OAuth consent screen displays authoritystudio.app or similar recognizable branding instead of the raw Supabase project URL, via Google Cloud Console OAuth app configuration and/or custom auth domain routing.
---
## TIER 3 — USEFUL (run when time allows)
### T3-A: Competitor Paywall Benchmark
Status: Completed 18 Jul 2026
What: Visit Aragon AI, Secta Labs, HeadshotPro
Evaluate: paywall design, pricing, social proof, urgency mechanics, CTA copy
Compare against Authority Portrait paywall
Expected outcome: Specific paywall improvement ideas informed by what competitors do
Summary: Visited Aragon AI, Secta Labs, and HeadshotPro as a cold visitor. All three gate account creation (or payment, in Secta's case) immediately - before any photo upload or preview - which is earlier than Authority Portrait, which lets visitors upload photos and pick a style before hitting its account gate at the Generate click. Secta is the most aggressive, routing straight to a $49 Stripe checkout before any account exists. HeadshotPro states a striking "1-3 selfies" minimum as a headline differentiator versus Authority's 8-photo minimum, and offsets having no free trial with a prominent "100% money-back guarantee, no questions asked" badge. Aragon and HeadshotPro both place trust signals (ratings, guarantees, customer counts) directly on their account-creation screen, which Authority Portrait's gate currently lacks - the single most transferable fix. Pricing: Aragon $35-75, Secta $49, HeadshotPro EUR29-59, all one-time.
### T3-B: Portrait Watermark Mobile Check
Status: READY TO RUN
What: 83% of traffic is mobile — check if watermarked preview is usable/screenshottable on mobile
Resize browser to mobile width, attempt to screenshot/save watermarked preview
Expected outcome: Confirms watermark is painful enough on mobile to motivate payment
### T3-C: LemonSqueezy $39 Order Investigation
Status: Completed 18 Jul 2026
What: Weekly report flagged ~$40 in LemonSqueezy ($1.10 + $39)
The $39 matches Presence price exactly — could be first real customer
Check LemonSqueezy orders → confirm product, date, customer, payment status
Cross-reference Supabase purchases table
Expected outcome: Confirms or rules out first real Presence sale
Order finding: Confirmed via LemonSqueezy Orders (all-time, 23 Feb-19 Jul 2026) that only 3 orders have ever been placed in the CareerVector store, all Paid: $0.00 VectorFI Pro (bcpina, 100% discount), $1.10 Authority Portrait Starter (anhminh10a2hoa@gmail.com, 13 May), and $0.00 VectorFI Core (bcpina, 100% discount). No $39 order exists in LemonSqueezy, ever - real revenue to date is $1.10 total. Cross-referencing Supabase purchases (amount_cents >= 3000) found 17 rows marked status=paid that do NOT correspond to any real LemonSqueezy order (1x Portrait $39, 16x Presence $39 = $663 total), with fabricated ls_order_id values outside the real order-number range, traced to just 3 user accounts across 5 different IPs plus 4 rows with no IP logged, all dated 2-5 Jun 2026. Verdict: NOT a real customer - this is a purchase-confirmation bypass creating phantom paid rows in Supabase, not a missed first sale. Flagged as a priority follow-up for Minh (see T2-A).
**Update 20 Jul 2026:** One new LemonSqueezy order this week — VectorFI Core, $0.00 (100% discount), 15 Jul 2026. Still 0 paying orders in the store all-time; all-time real revenue remains $1.10. See T2-A for the deeper webhook/project-mismatch finding this uncovered.
### T3-D: Dashboard Health Check
Status: Completed 20 Jul 2026
What: Confirm v2 dashboard loading correctly at bcpina.github.io/founder-os-dashboard
Check: all 6 tabs loading, computed alerts rendering, sparklines showing, DATA values current
Expected outcome: Confirms dashboard working correctly for Monday report
Summary: DATA.week and DATA.systems updated with this week's figures and committed to main (commit 2091ae9, "Weekly health check — 20 Jul 2026"). Code-level verification only this session (structure and values confirmed correct in the committed file); did not separately re-render and click through all 6 live tabs on the published GitHub Pages URL — recommend a quick visual spot-check next session if time allows.
### T3-E: Watermark strength audit
Status: ✅ Completed 23 Jul 2026
What: Full watermark strength audit on Authority Portrait preview images — fresh test session (8 test photos, Studio style, Male), visual assessment, screenshot test, right-click/save test, DevTools direct-URL test, mobile simulation, competitive comparison against Aragon.ai and Secta.ai, and a Network-tab technical read of the image-serving endpoint.
Summary: The preview watermark is a dense diagonal tiled pattern of "AUTHORITY STUDIO" / "authoritystudio.app" text repeated edge-to-edge across the frame (crossing directly over the face and eyes), plus a solid bottom info bar ("PREVIEW · date · time · authoritystudio.app" with a lock icon). Images are served at a low 400×533px resolution through an authenticated API endpoint (`/api/image?id=...&token=...`) gated by a user-scoped Supabase JWT — accessing the URL directly in a new tab returns the identical watermarked file, confirming there is no separate clean/HD endpoint exposed and that right-click-save or screenshotting both capture the same watermarked raster (the watermark is baked into the image pixels, not a removable CSS overlay, so it scales proportionally and stays visible at any display size, including mobile). Strength rating: 7/10 — dense and unmissable enough that a screenshot clearly cannot pass as a real LinkedIn profile photo, but the text is semi-transparent enough that the underlying face remains fully recognizable, which is the one real weakness: because the tiling is a perfectly uniform, static repeating pattern, it is exactly the kind of watermark that off-the-shelf AI inpainting/watermark-removal tools are good at learning and stripping out. Competitively, this is already stronger than what's visible from Aragon.ai (light corner badge only in marketing examples, gates account creation before any preview) or Secta.ai (no free preview at all — payment required upfront). Verdict: strong enough to motivate payment over screenshotting today. Recommendation: keep the low preview resolution as a secondary deterrent, and harden the watermark itself by randomizing the tiling (angle/offset/spacing/slight per-instance distortion) per generated image instead of one fixed repeating grid, since a randomized pattern is significantly harder for AI inpainting tools to remove than a uniform one; a moderate opacity increase would add further margin without hurting the "does this look professional" first impression.

**Update 17 Aug 2026 -- watermark saga closed out:** Final watermark version confirmed live and hardcoded as the default: cream background tiling with a hairline edge border and updated CTA wording, replacing the original dense diagonal "AUTHORITY STUDIO" tiled pattern audited above. Security re-confirmed on the new design -- watermark is still baked into the served image pixels (not a removable CSS overlay), no clean/HD endpoint exposed, and right-click-save/screenshot both still capture the same watermarked raster. No open vulnerability; this closes out the watermark saga. The randomize-the-tiling hardening recommendation from the 23 Jul audit was not implemented as part of this redesign -- worth a future revisit if watermark-removal attempts are ever observed in the wild, but not currently blocking.
### T3-F: Anonymous auth implementation
Status: ✅ Live in production, shipped Monday 27 Jul 2026
What: Remove account gate before portrait preview using Supabase anonymous auth. Users see watermarked previews as guest, account creation only required at Unlock HD click.
Expected outcome: 43+ additional users reaching preview per 2 weeks — highest conversion impact change available
**Update 27 Jul 2026:** Mobile QA fully completed — automated WebKit/Chromium testing plus a manual real-iPhone camera-roll test, both clean. First 3 days in production clean: zero stuck sessions, zero failed generations, and one real guest completed the flow unaided.
---
## ONE-OFF TASKS — PENDING
### Minh API Endpoint Brief
Status: NOT STARTED — needs scoping session with Claude first
What: Brief Minh to build /api/health-stats endpoint
Covers: Supabase + LemonSqueezy data in one JSON call
Dashboard fetches live data on load — no weekly manual update needed
Estimated Minh hours: 5-6
### Email Campaign Tab — Dashboard
Status: NOT STARTED
What: Add 5th product tab to Founder OS dashboard for email campaigns
Shows: campaigns sent, delivery rates, discount code redemptions, revenue attributed
Prerequisite: first email campaign sent and data available
### Unexplained Automated Weekly Report Email
Status: NEW — needs confirmation with Minh
What: An email titled "Authority Studio — Weekly Report (Jul 13 – Jul 20)" was found in Resend, delivered to anhminh10a2hoa@gmail.com + 2 others, sent automatically ~7 hours before this health check ran. Origin and purpose unclear — may be a Minh-built automation (possibly related to the "Minh API Endpoint Brief" one-off above) or a monitoring artifact. Flagging so it isn't mistaken for noise; confirm with Minh what it is and whether it should stay.
---

## COST TRACKING
### C-1: All-Time Cost Audit — Authority Studio + VectorFI
Status: ✅ Completed 24 Jul 2026
What: Full all-time spend pull across Google Ads (both accounts), Supabase, Vercel, Gemini/Google Cloud, LemonSqueezy, Resend, and domains, to establish a true net-position baseline against the confirmed $1.10 all-time revenue (see T3-C).
Period covered: 03 Mar 2026 (earliest platform start, Supabase) to 24 Jul 2026

**ALL-TIME COSTS SUMMARY — AUTHORITY STUDIO + VECTORFI**

FIXED/RECURRING COSTS:
- Supabase (Pro plan, org-level "Vector Lab" — covers both Authority Studio + VectorFI projects combined, not separable): $94.05 (03 Mar-24 Jul 2026, 6 invoices)
- Vercel: $0.00 (Hobby plan, no payment method on file. Only "bruno-pinas-projects" team is accessible under bcpina@gmail.com this session; a previously-known second project "authority-studio-launch" under team "brunos-projects-d97a4883" returned 404 this session and could not be checked — flag as a possible gap if that project still exists under a different login)
- Resend: $0.00 (confirmed live — Transactional 3,000 emails/mo free + Marketing 1,000 contacts/mo free, no paid plan)
- Domains: not verified this session. The Cloudflare session was logged out and no credentials were entered, per policy. Typical combined renewal cost for one .app + one .com domain is commonly $25-35/yr, but this is a general estimate, not a figure pulled from your account.

VARIABLE/USAGE COSTS:
- Google Ads, Authority Studio (USD, Portrait + Presence combined, vectorfiapp@gmail.com): $1,341.19 (May 2026-24 Jul 2026)
- Google Ads, VectorFI (EUR, bcpina@gmail.com): €229.80 (Apr 2026-24 Jul 2026, net of two small refund/credit months)
- Gemini API (Google Cloud billing account 016E33-441279-ACA3C3): €112.33 gross usage, -€104.40 in savings/free-tier credits, €7.93 net billed (Jan-24 Jul 2026 YTD; all charges flagged "New" vs €0 in the prior comparison period, so this is effectively the all-time figure). Google's own breakdown attributes the full €7.93 to "Project VectorFI" in Google Cloud, with the largest single SKU being Gemini image output — consistent with portrait generation. Could not further separate Authority Studio vs. VectorFI usage within this GCP project without per-app labeling, which doesn't currently exist in the account — flagged for Minh.
- LemonSqueezy fees: $0 (not independently re-verified this session — the LemonSqueezy session was logged out and, per policy, no login credentials were entered. LemonSqueezy's pricing is transaction-based only with no monthly platform fee, and per T3-C only $1.10 in real revenue has ever been processed across 3 lifetime orders, 2 of which were $0.00 fully-discounted — so transaction fees to date are negligible, treated as $0 here.)

TOTAL SPEND TO DATE:
- USD-denominated: $1,435.24 ($1,341.19 Google Ads Authority Studio + $94.05 Supabase + $0 Vercel + $0 Resend + $0 LemonSqueezy)
- EUR-denominated: €237.73 (€229.80 Google Ads VectorFI + €7.93 Gemini API net)
- Blended total (EUR to USD at 1 EUR = 1.1391 USD, 24 Jul 2026 rate): $1,706.04

TOTAL REVENUE TO DATE: $1.10 (confirmed real, per T3-C — 3 lifetime LemonSqueezy orders, only 1 non-zero)

NET POSITION: -$1,704.94

RUN-RATE PROJECTION (based on each platform's observed average monthly pace since its own start date — not a forecast of future budget decisions):
- Google Ads Authority Studio: ~$479/mo (dominant driver, ~84% of monthly burn)
- Google Ads VectorFI: ~€60/mo (~$68/mo)
- Supabase: ~$20/mo (list price is $25/mo Pro; observed average is lower due to a partial first month)
- Gemini API: ~€3/mo (rough estimate — usage is ramping with portrait volume, so this will likely rise, not stay flat)
- Vercel / Resend / LemonSqueezy: $0/mo at current usage
- Domains: unverified, likely small (~$2-3/mo equivalent)

Blended monthly run-rate: ~$570/month. If nothing changes:
- +30 days: ~$2,276 total spend
- +60 days: ~$2,846 total spend
- +90 days: ~$3,416 total spend

Ad spend is ~96% of the monthly run-rate and is the one lever directly under Bruno's control — cutting or pausing Google Ads has an outsized, near-immediate effect on this trajectory.

**Data-quality notes / open items:**
1. Supabase billing is org-level only ("Vector Lab" org) and cannot be split between Authority Studio and VectorFI projects from the billing UI.
2. Vercel's $0 figure only covers the one team/account reachable under bcpina@gmail.com this session; a previously-referenced separate project could not be checked (404, different login required).
3. LemonSqueezy and Cloudflare/domain figures could not be independently re-verified this session because both sessions were logged out and re-authenticating was out of scope (no credentials entered, per policy) — both are estimated from prior audits/public pricing, not freshly pulled this session.
4. Gemini API spend is attributed by Google Cloud to a project literally named "VectorFI," which may or may not cleanly map to "VectorFI the product" vs. "Authority Studio backend hosted in that GCP project" — flagged for Minh to confirm which app(s) that GCP project actually serves.
---

### C-2: All-Time Cost Audit Refresh — 22 Aug 2026
Status: Completed 22 Aug 2026
What: Refreshed the C-1 all-time cost audit (baseline 24 Jul 2026) with current figures across all platforms, plus a since-23-Jul delta to isolate the last four weeks of spend for run-rate purposes. LemonSqueezy could not be independently re-verified this session — the account is protected by 2FA and only Bruno can supply the code — so LemonSqueezy fee figures are carried forward unchanged from the last verified pull (20 Jul 2026: $0, transaction-based pricing only, $1.10 all-time real revenue, negligible fees).

Period covered: 3 Mar 2026 (earliest platform start, Supabase) to 22 Aug 2026.

**AUTHORITY STUDIO — ALL-TIME COSTS**
Period covered: 11 May 2026 (Google Ads start) to 22 Aug 2026. Google Ads (Portrait plus Presence combined, USD) totalled $2,039.78, made up of Portraits $1,292.13, Presence $747.66, and Performance Max $0.00. Supabase (org-level "Vector Lab," shared with VectorFI and not separable historically, so a 50/50 estimate is used based on this cycle's actual per-project compute split) came to $78.94. Vercel (team "brunos-projects-d97a4883," also shared with VectorFI and not separable, same 50/50 estimate) came to $90.00. Gemini API is shown as $0.00 here because all Gemini spend is currently attributed by Google Cloud to the project literally named "VectorFI" (see the attribution note below) and is not counted twice. Resend remains confirmed live at $0.00, still on the free Transactional 3,000/mo plus Marketing 1,000 contacts/mo plan. LemonSqueezy fees are $0.00, not re-verified this session due to the 2FA block, carried forward from the 20 Jul pull. TOTAL: $2,208.72. Revenue to date: $1.10, confirmed still accurate — the LemonSqueezy CareerVector store has had exactly 3 lifetime orders, only 1 non-zero, the $1.10 Authority Portrait Starter order from 13 May 2026. Net position: -$2,207.62. Current monthly run-rate at present ad spend levels is approximately $754/month, made up of roughly $722/mo Google Ads at the last-4-week pace plus roughly $32.50/mo shared infra share.

**VECTORFI — ALL-TIME COSTS**
Period covered: 1 Apr 2026 (Google Ads start) to 22 Aug 2026. Google Ads (EUR) totalled €518.34, made up of Coast FIRE €491.06 and Performance Max €27.27. Supabase (shared, 50/50 estimate) came to $78.94. Vercel (shared, 50/50 estimate) came to $90.00. Gemini and API costs came to €11.34 net for the period Jan 2024 to 22 Aug 2026 (€127.44 gross usage offset by -€116.10 in savings and free-tier credits). Google Cloud attributes this in full to the GCP project literally named "VectorFI" (ID gen-lang-client-0203794329), the only project with nonzero spend in the account's single billing account (016E33-441279-ACA3C3), which also holds four other $0.00 unrelated side-project GCP projects. This attribution is still unconfirmed: it was not possible to verify from Vercel environment variables this session, since attempts to search or scroll the authority-studio-launch env var list for a GEMINI_API_KEY were blocked by the session's own safety controls around viewing credential values. So it remains unresolved whether this project serves VectorFI's usage only, or is a shared or misattributed project that also powers Authority Studio's portrait generation. Flagged for Minh to confirm directly. TOTAL: €529.68 (Ads plus Gemini) plus $168.94 shared USD infra, approximately €826 or $941 blended at roughly 1 EUR = 1.1391 USD, the same rate used in the 24 Jul audit for continuity and not a freshly pulled rate. Revenue to date: $0 confirmed real revenue. LemonSqueezy order history shows only 2 VectorFI orders ever, both $0.00 on 100% founder-discount codes, so there have been no paying VectorFI customers to date. Net position: approximately -€826 or -$941. Current monthly run-rate at present ad spend levels is approximately $376/month, made up of roughly €298/mo (about $339/mo) Google Ads at the last-4-week pace, plus roughly $32.50/mo shared infra share, plus roughly $4/mo Gemini.

**SINCE LAST AUDIT (24 Jul 2026 to 22 Aug 2026, approximately 29 days) — cost of the last month**
Google Ads Authority Studio rose by $698.59, from $1,341.19 to $2,039.78. Google Ads VectorFI rose by €288.54, from €229.80 to €518.34. Supabase (combined, paid-invoice basis) rose by $35.00 newly invoiced, from $94.05 to $129.05 paid, plus $28.82 accruing in the current cycle not yet invoiced, for roughly $63.82 total incurred. Gemini API rose by €3.41 net, from €7.93 to €11.34. Vercel is not comparable this round: the 24 Jul figure of $0.00 was a data-access gap (wrong team or login reachable that session), not a real zero, so no valid delta exists — today's $180.00 all-time figure ($140.00 paid plus roughly $40.00 accruing this cycle) is the first reliable read of this platform. Resend and LemonSqueezy show no change ($0 both periods). Combined last-29-day spend, excluding Vercel since it has no valid prior baseline, comes to approximately $1,095 total ($698.59 plus $328.60 VectorFI Ads in USD-equivalent plus $63.82 Supabase plus $3.88 Gemini USD-equivalent), roughly a $1,130/month blended run-rate — well above the approximately $570/month runway commitment agreed on 23 Jul 2026. This is driven almost entirely by higher Google Ads spend on both accounts and is worth a direct look against the Budget and Decision Framework above.

**Data-quality notes / open items:**
Supabase and Vercel remain org or team level billing only, so the 50/50 splits above are an estimate — Supabase's own current-cycle compute-cost breakdown showed a near-even $6.91/$6.91 split between the VectorFI and AI Portrait Generator App projects, which is the basis for applying 50/50 to the all-time totals too. Gemini API attribution to the "VectorFI" named GCP project is still unconfirmed as VectorFI-only versus shared with Authority Studio — this is now the single largest unresolved cost-attribution question in this audit and should be confirmed with Minh before the next refresh. LemonSqueezy fees and revenue were not independently re-verified this session because the account is 2FA-blocked, and figures are carried forward from the 20 Jul 2026 pull; recommend Bruno runs this one check manually next time, since Cowork cannot supply 2FA codes. The FX conversion above uses the same 1 EUR = 1.1391 USD rate as the 24 Jul audit for like-for-like continuity, not a freshly pulled rate, so blended USD figures should be treated as directional, not exact.

### C-3: Daily Spend Investigation — Portrait Pause/Resume — 26 Aug 2026

Status: Investigated and resolved — self-correcting pattern, no budget decision needed right now.

Trigger: C-2 flagged an elevated ~$754/month Authority Studio run-rate versus the $570/month commitment agreed 23 Jul 2026. This entry investigates whether that elevation is a temporary blip from the AI Portraits pause/resume cycle or a genuine new steady state.

Method: pulled day-by-day Cost from the Google Ads Report Editor for both Authority Studio campaigns separately over the trailing 30 days (27 Jul to 25 Aug 2026), cross-validated against each report's own Total row — Portrait $417.40 and Presence $295.58, combined $712.98 — both sums matched exactly, confirming no days were missed or double-counted.

Pause/resume dates: confirmed via Change History detail-row expansion. AI Portraits was paused 10 Aug 2026 at 6:14:29 PM and resumed 15 Aug 2026 at 10:01:31 AM, a gap of roughly 4.7 days. Portrait spend was exactly $0.00 for all five fully-paused days, 11 to 15 Aug. The Presence campaign was never touched by the pause and shows no gap.

Daily breakdown, Portrait: Jul 27 $11.81, Jul 28 $11.29, Jul 29 $11.51, Jul 30 $14.99, Jul 31 $16.22, Aug 1 $16.69, Aug 2 $17.93, Aug 3 $16.20, Aug 4 $20.77, Aug 5 $20.47, Aug 6 $12.47, Aug 7 $8.16, Aug 8 $30.17, Aug 9 $20.90, Aug 10 $7.23 (paused mid-day), Aug 11 to 15 $0.00 (fully paused), Aug 16 $10.82, Aug 17 $33.30, Aug 18 $32.38, Aug 19 $20.15, Aug 20 $16.44, Aug 21 $8.03, Aug 22 $9.12, Aug 23 $14.46, Aug 24 $3.19, Aug 25 $32.69.

Daily breakdown, Presence, unaffected by the pause and shown for reference: Jul 27 $5.46, Jul 28 $6.30, Jul 29 $9.07, Jul 30 $7.55, Jul 31 $17.32, Aug 1 $10.91, Aug 2 $9.23, Aug 3 $8.12, Aug 4 $13.51, Aug 5 $11.45, Aug 6 $11.14, Aug 7 $7.81, Aug 8 $8.72, Aug 9 $9.72, Aug 10 $11.41, Aug 11 $3.86, Aug 12 $12.65, Aug 13 $9.41, Aug 14 $10.96, Aug 15 $8.02, Aug 16 $13.66, Aug 17 $13.17, Aug 18 $8.06, Aug 19 $8.48, Aug 20 $8.72, Aug 21 $10.61, Aug 22 $7.72, Aug 23 $10.46, Aug 24 $13.24, Aug 25 $8.84 — steady throughout with no anomaly, confirming the spike is Portrait-specific and not an account-wide issue.

Pattern analysis: Portrait's 14-day pre-pause baseline (27 Jul to 9 Aug) averaged $16.40 per day. The first three days immediately after resume, 16 to 18 Aug, spiked to a $25.50 per day average, 55% above baseline and peaking at $33.30 on 17 Aug — consistent with Google Ads' typical learning-phase CPC volatility when a paused campaign restarts and the algorithm re-learns optimal bidding. Days four through nine after resume, 19 to 24 Aug, reverted to an $11.90 per day average, 27% below the pre-pause baseline, showing clear self-correction rather than a sustained new level. One single-day spike to $32.69 on 25 Aug breaks that reverted pattern and is worth watching, but one day is not enough to call a trend, especially with the surrounding week averaging well below baseline.

Learning status: checked the Campaigns list Status column directly. AI Portraits currently shows Eligible, with a tooltip confirming "Your campaign is serving ads" — not a Learning badge. The campaign has already exited any post-resume learning phase as of this check.

Verdict: this reads as a temporary, self-correcting blip tied to the Portrait resume, not a genuine new steady state. The elevated spend is concentrated almost entirely in the three days immediately following resume; spend since then has mostly run at or below the pre-pause baseline, and the campaign has already exited its learning phase. No explicit budget decision is needed right now. Recommend one more check in 5 to 7 days to confirm the 25 Aug spike was a one-off and not the start of a new pattern before revisiting the $570/month commitment.

---

## Infrastructure / Maintenance

### Infrastructure maintenance — 1 Aug 2026
- DMARC policy moved from monitoring to quarantine (25%, ramping to full over coming weeks) — spoofed emails claiming @authoritystudio.app now filtered to spam. Bruno's own email confirmed unaffected before rollout.
- Upgraded to Node 24 ahead of Vercel's Node 20 retirement (1 Oct deadline). Image processing and watermark generation specifically tested post-upgrade, confirmed clean.
---

## SYSTEM REFERENCE
### Product URLs
- Authority Portrait: https://authoritystudio.app
- Authority Presence: [https://authoritystudio.app/presence](https://authoritystudio.app/presence -)
[-](https://authoritystudio.app/presence -) VectorFI: https://myvectorfi.com
- Founder OS Dashboard: [https://bcpina.github.io/founder-os-dashboard](https://bcpina.github.io/founder-os-dashboard -)
[-](https://bcpina.github.io/founder-os-dashboard -) GitHub Dashboard Repo: https://github.com/bcpina/founder-os-dashboard
### Discount Codes (LemonSqueezy — CareerVector store)
- PORTRAIT20: 20% off Portrait tiers, expires 31 Jul 2026
- PRESENCE20: 20% off Presence, expires 31 Jul 2026
- WELCOME20: 20% off all products, expires 31 Jul 2026
- RETRY20: 20% off Portrait + Presence, expires 31 Jul 2026
### Key Contacts
- Developer: Minh (WhatsApp) — $25/hr
- Google Ads account: bcpina@gmail.com
- Resend sending address: bruno@authoritystudio.app
- LemonSqueezy store: CareerVector
### Current Campaign Status (as of 10 Aug 2026)
- Portrait: Eligible, 4.98% CTR, $123.27 this week, 403 clicks, $2.00 CPC cap still confirmed active; no policy flags, no concerning search terms this week
- Presence: Eligible (Limited by budget), 4.38% CTR, $78.09 this week, 75 clicks; no policy flags; a few low-relevance navigational search terms noted (link, linkedin formatter, linkedin fette schrift, linkedin comment, short linkedin link) — low volume, recommended as future negatives
- VectorFI: Eligible (Limited by budget), 3.62% CTR, €65.12 this week (billed in EUR, unlike the two Authority Studio campaigns which bill in USD), 46 clicks; campaign name confirmed fresh as "VectorFI - Search - Coast FIRE"; negative keyword list reloaded fresh (25 entries), no blocking terms re-added
- Note 5 Aug 2026: all 4 Google Ads conversion actions (Purchase, Add to cart, Begin checkout, Sign-up) now show "Active" status — first time recording correctly after 4 straight weeks of "Needs attention"; Add to cart recorded 12 results this week, Begin checkout and Purchase still at 0 results (consistent with $0 revenue this week), see T2-G/T2-H
- Note: Resend duplicate-welcome-email bug shows 0 duplicates this week (vs 3 the week before) — dashboard's duplicateEmailBug status moved from "active" to "fixed"; worth one more clean week before fully closing out
- Resolution 6 Aug 2026: Gap-fill session confirmed Google Ads access restored on both accounts (vectorfiapp@gmail.com and bcpina@gmail.com) — all figures above are freshly re-verified, not carried over. See T1-F for the related GA4 Explore/drilldown limitation, worked around this session via the standard Reports → Engagement → Events report.
- Traffic investigation 6 Aug 2026: Top-3-country anomaly (Afghanistan, Tanzania, Malaysia) traced via GA4 Explore — all traffic arrives via Paid Search (Google Ads), correlating directly with this week's 403 Portrait clicks, not a separate/unrelated channel. Sessions spread naturally across Jul 31–Aug 5 (not a single burst); engagement rates 20–100% (week avg ~61%) and 6–18 events/user — well above a near-zero-engagement bot signature. All anomalous countries are 100% mobile. Read: not classic bot/scraper traffic, but also not likely genuine target-market prospects for a premium US-market service — plausibly explains part of this week's page_view to upload_started collapse (17.2% to 4.1%) via low-intent volume inflating page_views without converting proportionally. Investigation only, no changes made.
- Re-engagement send 6 Aug 2026 (via new endpoint, all 3 cohorts, per Minh's update): Portrait non-converters 13 total — 10 sent, 3 skipped (team_account: anhminh10a2hoa@gmail.com, b.pina@boluda.eu, bcpina@gmail.com), code PORTRAIT20. Presence non-converters 16 total — 14 sent, 2 skipped (team_account: anhminh10a2hoa+test123@gmail.com, bcpina@gmail.com), code PRESENCE20. Cold signups (never used product) 44 total, code WELCOME20 — only 3 attempted before hitting the endpoint's weekly send cap: 1 sent (aayushman44660@gmail.com), 1 skipped too_new (abdulmohammedi894@gmail.com, signed up <3 days), then 3rd call returned 429 rate_limited ("Weekly send cap reached") on abidtrader5556@gmail.com — stopped immediately per instructions, remaining 41 cold-signup addresses not attempted this session. Totals: 25 sent, 6 skipped (team_account), 1 skipped (too_new), 41 not attempted (rate-limited, pending next window). No 404 unknown_user or 503 seen. Follow-up: resume cold-signup cohort once weekly cap resets.
---
- Weekly health check 10 Aug 2026: Portrait Eligible, 5.64% CTR, $129.13 this week, 347 clicks. Presence Eligible (Limited), 4.20% CTR, $70.47 this week, 66 clicks. VectorFI Eligible (Limited by budget), 4.13% CTR, EUR72.91 this week, 50 clicks, campaign name still "VectorFI - Search - Coast FIRE." All 4 conversion actions (Purchase, Add to cart, Begin checkout, Sign-up) re-checked and confirmed still Active — pure confirmation this week, no action needed. Geo-targeting exclusion list (Afghanistan, Bangladesh, India, Malaysia, Nepal, Pakistan, Sri Lanka, Tanzania) confirmed applied to both Portrait and Presence campaigns, but the campaigns' "Location options" setting is still "Presence or interest" rather than strict "Presence" on both — this is very likely why the fix only partially worked (see GA4 note below). Presence search terms this week were dominated by zero-converting generic/navigational LinkedIn queries (~48% of weekly Presence spend, $33.56 of $70.47) — candidate negatives for next week.
- GA4 geo-targeting before/after (10 Aug 2026): Afghanistan 26 to 6 and Malaysia 21 to 11 (both down, consistent with the exclusion list working), but Tanzania 23 to 26 (up) and remains the #1 country by active users this week — mixed result, not fully resolved. Portrait page_view to upload_started conversion 4.3% (7 of 162) this week, versus 4.1% last week and 17.2% on 27 Jul — still not recovered. Mobile 93.3% / desktop 6.7% this week.

- ## Admin / Ads / GA4 Tasks — 17 Aug 2026

- **Task 1 — team-account list check (Admin Console):** No "teamActivity" section or "teamActivity.accounts" field exists anywhere in the current Admin Console — checked Overview, Users, Portraits, Presence, Revenue, Funnel, and Applications tabs, confirmed via accessibility-tree search that this data point simply doesn't exist in this build. Confirmed the underlying facts a different way instead, via the Portraits tab: both bcpina@gmail.com and b.pina@boluda.eu are real, active accounts with completed portrait jobs. Minh's own account confirmed via the Applications tab as anhminh10a2hoa@gmail.com. Could not check or fix QUOTA_EXEMPT_EMAILS in Vercel as a result — the actual Authority Studio production Vercel project isn't visible under the only logged-in Vercel account (bcpina@gmail.com), there's no vectorfiapp@gmail.com Vercel session, and switching would require entering credentials, which isn't permitted. Open blocker, flagged to Bruno.

- **Task 2 — Google Ads conversion action renamed:** Renamed "Authority Studio (web) preview_generated" (grouped under the "Sign-ups" goal, imports the GA4 event preview_generated) to "Preview generated" in the Authority Studio Google Ads account. Value setting: uses the value/currency from the GA4 property if present, otherwise defaults to $1 — not a fixed revenue figure. Left unchanged as instructed.

- **Task 3 — GA4 event glossary compiled:** Pulled the full 27-event list from Admin > Events plus last-7-day counts from Reports > Engagement > Events for the Authority Studio property. Full glossary with plain-language meanings and counts is in the 17 Aug 2026 Cowork chat, not duplicated here. Headline finding: the photo-selection instrumentation events Minh built are live and firing — portrait_preview_lightbox_opened (28), portrait_upload_started (6), portrait_generate_clicked (3), portrait_job_created (3), portrait_photos_ready (2) in the last 7 days. Naming differs from what Minh described (e.g. portrait_photos_ready instead of reached_8_photos, portrait_generate_clicked instead of generate_pressed) but functionally matches. portrait_photos_rejected and portrait_upload_failed exist as defined events but haven't fired in the last 7 days. No custom parameter breakdowns (e.g. rejection reason, file type) are visible in the standard event report for these events.

## Vercel Fixes, Blocked-Tag Investigation, Re-engagement Send — 17 Aug 2026

**Task 1 — 'Blocked' tag investigation:** The red "Blocked" tags Bruno spotted are not in the app's own Admin Console (confirmed again this session — no Recent Previews section, no blocked status anywhere in Users/Portraits/Presence/Revenue/Funnel/Applications tabs) and not in Supabase (generation_jobs has only 2 distinct status values, completed=36 and failed=12, no 'blocked' status exists, and no tables matching block/quota/limit/preview exist in the public schema). The tags are on Vercel's own dashboard, in the team's "Recent Previews" widget (vercel.com/brunos-projects-d97a4883). Both blocked entries diagnosed via their deployment detail pages: (1) "fix(auth): resolve users upsert 409 on returning sign-in" (PR #2, deployment Gzx5GjSacU38HHZPzwb2YRdZswjA) and (2) "fix(presence): prefill LinkedIn from landing hero + render generated exec summary" (PR #1, deployment EhKWK6p6D463hAcZXjxMcBr2fV1L). Both show the identical reason: "The deployment was previously blocked because anhminh10a2hoa did not have contributing access to the project on Vercel" — both pushed by Minh (anhminh10a2hoa), both dated May 25, both note "anhminh10a2hoa is a member of your team. The deployment can be redeployed." Verdict: benign — a Vercel project-permissions gate at push time, not a security/abuse block or failed quality check, and not a real customer or rate-limiting issue. No action needed; either entry can be redeployed if that old branch is still wanted.

**Task 2 — QUOTA_EXEMPT_EMAILS:** Confirmed logged into Vercel as vectorfiapp-6141 (team Bruno's projects / brunos-projects-d97a4883), the "authority-studio-launch" production project — this resolves the prior session's blocker where this same team/project returned 404 under a different login. In Project Settings → Environment Variables, QUOTA_EXEMPT_EMAILS (Production, added Jul 27) already contained the value b.pina@boluda.eu — matching exactly what was requested, so no edit was needed. Before/after: unchanged, b.pina@boluda.eu. Also located REENGAGE_API_KEY (Production, added Jul 30) in the same Environment Variables list for use in Task 3.

**Task 3 — Re-engagement send (cold → Portrait → Presence):** Pulled fresh cohort lists from Supabase per the standing cold-first send order: cold signups (43), Portrait non-converters (13, includes b.pina@boluda.eu, bcpina@gmail.com, anhminh10a2hoa@gmail.com as real rows returned by the query), Presence non-converters (17). Called POST /api/email/re-engage for the cold cohort first, in order. Result: 27 of 43 cold-signup calls completed before hitting the weekly send cap — 25 sent (200, new send), 1 skipped (200, ok true skipped true code already_sent, for aayushman44660@gmail.com), then a 429 (error Weekly send cap reached, code rate_limited) on the 27th email (mehrabanali2@gmail.com). Stopped immediately per protocol — did not proceed to the remaining 16 cold-signup emails or to the Portrait (13) or Presence (17) cohorts this session. This mirrors the same weekly-cap pattern noted in the 10 Aug and 17 Aug health-check updates above (cap did not clear before this send). Next session should retry starting from mehrabanali2@gmail.com onward in the cold cohort, then Portrait, then Presence, once the weekly cap has reset.


## Weekly Health Check — 31 Aug 2026 (first check in 2 weeks, gap since 17 Aug)

Ran the full Section 1-8 check after a 2-week gap. Supabase, Google Ads (both accounts), and GA4 all confirmed in the correct identities before pulling data. LemonSqueezy session had expired again and was skipped rather than fought with, per standing instruction.

Gap-window headline numbers (14-day Supabase pull, 17-30 Aug): 2 real signups, 7 anonymous signups, 6 completed Portrait jobs, 1 Presence report, 0 real purchases, $0.00 revenue, 0 stuck jobs, 5 unique users in the trailing 7 days. All-time totals: 89 users, 37 Portrait jobs, 49 Presence reports, 1 real purchase, $0.00 all-time revenue.

Three items changed or surfaced during the gap and need Bruno's attention. First, a second VectorFI campaign called "Campaign #1" (Performance Max, paused, EUR7.00/day budget) now exists in the account. It has zero impressions, clicks, or spend, meaning it was never actually launched, but nobody on this task has a record of creating it — worth a quick check of who or what added it. Second, the Resend re-engagement automation fired this cycle despite the expectation (recorded in the prior check) that it would stay on hold; delivery itself was healthy, but the trigger condition needs review so it does not fire again unexpectedly. Third, the all-time Supabase query returned exactly 1 row with status='paid' in the purchases table, but that row's amount_cents sums to $0.00 revenue. That is either a real $0 promotional/test transaction or a broken amount field on checkout — worth a direct look at that single row before the next check.

GA4 data was cross-validated against Supabase twice this cycle: portrait_job_created matched generation_jobs completions exactly (6 for the 14-day window), and presence_results_viewed matched presence_reports exactly (1 for the same window). Confidence in both pipelines is high. The Presence funnel remains the biggest confirmed leak in the product: presence_page_view to presence_analysis_started converts at only ~2.4-4.2% depending on the exact window measured, versus Portrait's page_view-to-upload_started rate of roughly 12-16%. Sample sizes are thin (single digits past the first funnel step for Presence), so this is a strong directional signal, not yet a statistically solid one.

Google Ads: Authority Studio Portrait spent $124.79 and Presence spent $64.62 in the trailing 7 days (Aug 24-30), for a combined $189.41; the 30-day total across both campaigns was $732.90. The $2.00 max CPC cap on Portrait looks respected (average CPC $0.60-1.07 across the two windows, well under cap), and neither campaign shows renewed learning-phase spend spikes like the one investigated in mid-August. VectorFI spent EUR61.56 over 7 days and EUR299.03 over 30 days on the "VectorFI - Search - Coast FIRE" campaign, still 0 tracked conversions.

Dashboard (index.html) and this file were both updated and committed. Next check should independently verify the $0-revenue purchase row and confirm whether the new VectorFI Performance Max campaign was intentional.


---

## Strategic Snapshot — 8 Sep 2026

Covers Authority Studio only (Portrait and Presence). All figures pulled fresh this session from Google Ads (vectorfiapp@gmail.com), GA4 (Authority Studio property), and Supabase. VectorFI is not included in this snapshot.

### 1. All-time (as of 8 Sep 2026)

| Metric | Portrait | Presence | Combined |
|---|---|---|---|
| All-time ad spend | $1,579.90 | $834.83 | $2,414.73 |
| All-time real revenue | — | — | $0.00 |
| Net position (revenue minus ad spend) | — | — | -$2,414.73 |
| Launch date | 12 May 2026 (first real signup and first generation_jobs row, Supabase) | same | Google Ads started 11 May 2026, one day earlier |
| Days / weeks since launch | — | — | 119 days / 17.0 weeks |

Note: net position above reflects ad spend versus revenue only. It does not include shared infrastructure costs (Supabase, Vercel) that are billed at the org level across both Authority Studio and VectorFI and were not re-audited this session; the last full infrastructure cost audit (22 Aug 2026) put Authority Studio's all-in net position at -$2,207.62 as of that date, see Cost Tracking section above. All-time revenue remains $0.00 despite one purchases row marked status='paid' with a $0.00 amount — this is the unresolved data-integrity anomaly flagged in the 31 Aug check.

### 2. Last 30 days (Aug 9 – Sep 8, 2026)

| Metric | Portrait | Presence | Combined |
|---|---|---|---|
| Ad spend | $427.95 | $218.95 | $646.90 |
| Real conversions (excl. team/test) | 0 | 0 | 0 |
| Cost per real conversion | undefined | undefined | undefined |

Real conversions are 0 purchases rows with status='paid' in the last 30 days per Supabase (fresh query run this session). This matches GA4, which also shows 0 purchase_completed events for both products in the same 30-day window.

### 3. Last 30-day funnel

| Product | Step | Event count | Conversion rate at this step |
|---|---|---|---|
| Portrait | page_view | 231 | — |
| Portrait | upload_started | 31 | 13.4% of page_view |
| Portrait | job_created (completion) | 11 | 35.5% of upload_started, 4.8% of page_view |
| Portrait | purchase_completed | 0 | 0.0% of page_view |
| Presence | page_view | 54 | — |
| Presence | analysis_started | 1 | 1.9% of page_view |
| Presence | results_viewed (completion) | 1 | 100% of analysis_started (n=1), 1.9% of page_view |
| Presence | purchase_completed | 0 | 0.0% of page_view |

Presence's analysis_started sample is a single event this window — directionally consistent with prior checks (2.4-4.2% range seen in the 31 Aug 14-day pull) but too small to treat as statistically solid. Zero purchase_completed events for either product is consistent with every GA4 pull since 20 Jul 2026 — see the open checkout-tracking gap in Section 6 below.

### 4. Trend over last 4 distinct health checks

| Check date | Portrait completed jobs | Presence completed reports |
|---|---|---|
| 5 Aug 2026 | 4 | 5 |
| 9 Aug 2026 | 0 | 3 |
| 16 Aug 2026 | 0 | 0 |
| 30 Aug 2026 | 6 | 1 |

Source: Founder OS dashboard DATA.history (portraitJobs, presenceReports), the two metrics this workflow has consistently tracked check-to-check. Portrait: volatile, no clean direction — two flat/zero checks followed by a rebound to 6 in the most recent check. Presence: declining across the 4 checks, though volumes are already low single digits so this is a thin signal. Note: presence_analysis_started specifically (as opposed to completed reports) was not pulled with comparable windows across these 4 checks, so a clean 4-point analysis_started trend is not available from the record; today's fresh 30-day pull shows presence_analysis_started = 1.

### 5. Current campaign status (as of 8 Sep 2026)

| Campaign | Status | Daily budget |
|---|---|---|
| Authority Studio - Search - AI Portraits | Active / Eligible | $16.67/day |
| Authority Studio - Search - Presence | Paused | $10.00/day |
| Campaign #1 (Performance Max) | Paused, zero all-time activity, never launched | $15.00/day |

Presence is now Paused — this is a change since the 31 Aug check, which had it at Eligible (Limited by search volume). Reason for the pause was not recorded on this task. Campaign #1 remains the unexplained Performance Max campaign first flagged 31 Aug 2026; still no record of who created it.

### 6. Structural / technical fixes made to date

| Fix | Product | Status | Date |
|---|---|---|---|
| Anonymous auth — removed mandatory account-creation gate before preview | Portrait | Shipped | 27 Jul 2026 |
| Watermark redesign — cream tiling with hairline border, replacing dense diagonal pattern | Portrait | Shipped | ~17 Aug 2026 |
| $2.00 max CPC cap set | Portrait (ads) | Shipped | 20 Jul 2026 |
| 31 negative keywords added; "headshot generator online" keyword paused | Portrait (ads) | Shipped | 20 Jul 2026 |
| Geo-targeting tightened to strict "Presence" (was "Presence or interest") | Portrait and Presence (ads) | Shipped, confirmed holding | 17 Aug 2026 |
| Conflicting negative keyword 'linkedin profile for job search' removed | Presence (ads) | Shipped, re-confirmed | 20 Jul 2026 |
| 28 negative keywords added | Presence (ads) | Shipped | 20 Jul 2026 |
| Paywall dialog error-handling fix — failed sign-in no longer leaves both buttons dead | Presence | Shipped | 1 Aug 2026 |
| Error-handling sweep — Login, Signup, password reset, generation progress screen | Both | Shipped | 1 Aug 2026 |
| GA4 CSP / analytics undercounting bug fixed | Both | Shipped (data before this date not comparable) | ~17 Aug 2026 |
| Photo-selection funnel instrumentation deployed | Portrait | Shipped, confirmed firing this cycle | ~14 Aug 2026 |
| Checkout and purchase event tracking (portrait_checkout_started, presence_checkout_started, purchase_completed) | Both | Not fixed — 0 events every pull since 20 Jul 2026, including today | Open |
| Stale Google Ads conversion-action event names ("Begin checkout", "Sign-ups") | Portrait (ads) | Partially addressed — one action renamed; underlying per-product event firing not confirmed | Open |
| Live "X of 8 photos selected" counter | Portrait | Not shipped | Open |
| Landing-page hero animation stuck at ~26% opacity until scroll | Portrait | Not shipped | Open |
| LemonSqueezy webhook pointing to wrong Supabase project | Both (revenue pipeline) | Not confirmed resolved | Open since 20 Jul 2026 |
| Watermark tiling randomization (hardening recommendation) | Portrait | Not implemented | Open |
| Google OAuth consent screen shows raw Supabase domain instead of authoritystudio.app | Both (sign-in) | Not fixed | Open since 1 Aug 2026 |

This list is pulled directly from cowork-workflow.md task entries above. The two biggest open items for interpreting weak conversion performance: checkout/purchase event tracking is confirmed broken (not just quiet), so GA4 cannot currently distinguish "no purchase attempts" from "purchases not being tracked"; and two of the three mobile UX blockers identified in the original 18 Jul audit were never shipped.


## Checkout Tracking Correction — 11 Sep 2026

Correction to the checkout/purchase tracking row above ("Checkout and purchase event tracking... Not fixed — 0 events every pull since 20 Jul 2026"). A live Realtime test run today (11 Sep 2026) confirmed that checkout_started and portrait_checkout_started DO fire correctly when a real user clicks through the checkout flow. The prior "not fixed" status is superseded: the tracking mechanism itself works. The historical (standard-report, non-Realtime) counts below, pulled the same day, show that actual checkout/purchase attempt volume has genuinely been very low — this is a real low-volume signal, not a broken pipe.

| Week | Dates (2026) | checkout_started | portrait_checkout_started | presence_checkout_started | purchase_completed | portrait_purchase_completed | presence_purchase_completed |
|---|---|---|---|---|---|---|---|
| W31 | 1 Aug | 0 | 0 | 0 | 0 | 0 | 0 |
| W32 | 2-8 Aug | 1 | 0 | 1 | 0 | 0 | 1 |
| W33 | 9-15 Aug | 0 | 0 | 0 | 0 | 0 | 0 |
| W34 | 16-22 Aug | 0 | 0 | 0 | 0 | 0 | 0 |
| W35 | 23-29 Aug | 0 | 0 | 0 | 0 | 0 | 0 |
| W36 | 30 Aug-5 Sep | 0 | 0 | 0 | 0 | 0 | 0 |
| W37 | 6-11 Sep | 0 | 3 | 0 | 0 | 0 | 0 |

Processing-latency note: W37's portrait_checkout_started count of 3 was already present before today's live Realtime test was run, and the paired generic checkout_started event does not show up in this same W37 historical pull even though both events fired together in the Realtime test. This is most likely explained by GA4's standard reports lagging Realtime by several hours, so today's live test event(s) had not yet propagated into the standard report at the time of this pull, not a sign that one event type is broken while the other works.


## Update 28 Sep 2026 (organic baseline + 3-product functional QA)

Ran a one-week organic baseline (ads paused) plus a full functional test pass across all three products, using ?qa=1 on every test URL to keep this activity out of real GA4 traffic/conversions. No real payment was completed anywhere.

**Organic baseline, last 7 days (21-27 Sep), ads paused:**

| Product | Users | Sessions | Key engagement | Traffic mix |
|---|---|---|---|---|
| Authority Studio (GA4, vectorfiapp@gmail.com) | 3 active users / 7d | low single digits | 0 key events in period; Portrait/Presence funnels essentially flat | Mostly direct/organic, no ad spend this week |
| VectorFI (GA4, bcpina@gmail.com) | 34 active users | 34 sessions | 10 key events logged | 32 direct/(none), 1 referral (scriblihelp.com), 1 (data not available) |
| Authority Studio (Supabase) | 0 signups, 0 completed Portrait jobs (any status), 0 Presence reports in 7d | - | - | - |
| VectorFI (Supabase) | 0 profiles updated in 7d | - | - | - |

The drop vs the prior ads-running week is expected since Google Ads was paused for both accounts this period -- near-zero paid traffic, so these numbers reflect organic-only baseline, not a regression.

**Functional test results (all via ?qa=1, no real payment):**

- Authority Studio Portrait: PASS. Landing loads, upload flow works (8-photo test set), generation completed in ~15-20s (well under the ~3 min estimate), exactly one pricing tier shown ($14.99, clear "Unlock HD Portraits" CTA), Unlock leads to a working LemonSqueezy checkout for the correct product ("Authority Studio - Starter") at US$14.99. Stopped before paying.
- Authority Studio Presence: PASS. Landing loads ($9.99 messaging correct), form flow (job title/seniority/target role) submits, analysis completes in under a minute, snapshot renders (Positioning Clarity/Authority Signals/Keyword Alignment scores), "Unlock Full Report" leads to a working LemonSqueezy checkout for "Authority Presence - Strategic Positioning Report" at US$9.99. Stopped before paying. Minor note: the test LinkedIn profile could not be read (private), so the analysis correctly fell back to form-input data only and flagged this to the user in the UI -- working as intended, not a bug.
- VectorFI: PARTIAL -- see findings below.
- GA4 Realtime check: PASS. Checked both properties within minutes of live test activity (including the completed Portrait generation and Presence analysis run) -- both showed zero active users / "no data available." This confirms ?qa=1 suppression is working end-to-end, including through client-side route changes where the ?qa=1 param itself gets dropped from the URL (the app appears to persist the suppression flag client-side rather than re-checking the URL per event).

**Findings needing Bruno's attention:**

1. **VectorFI pricing mismatch**: the live pricing page shows Plus at $6.99/mo and Pro at $14.99/mo -- not $19.99 as expected. Either pricing changed since the $19.99 figure was set, or something is misconfigured. Needs confirmation on which number is correct.
2. **VectorFI refund policy says 14 days, not 30**: confirmed on the live /legal/refund page (in English, after switching off the default Turkish). If 30 days is the intended policy, the copy needs updating; if 14 days is intentional, flagging in case this was meant to say 30.
3. **VectorFI in-app buy-button test not completed**: reaching the actual in-app buy buttons (where the historical session-ID bug lived) requires creating an account or logging into an existing one on the live production app. Per standard safety guardrails, account creation / credential entry is restricted to localhost/dev builds, not live production sites, so this step was not completed. All four marketing-site CTAs ("Get Started" x2, "Upgrade to Plus", "Upgrade to Pro") do correctly route to /register. Recommend either clicking through the authenticated buy flow directly, or flagging an existing test/team login for a future session to use.
4. **VectorFI locale quirk**: homepage/refund page loads in Turkish by default on first load despite the header showing "EN" -- same pattern as a previously-noted cookie-banner quirk. Low priority but worth a look.
5. **Mobile viewport testing limited**: this session's browser tool couldn't force a true phone-width (~375-390px) render (capped around 1000px), so a genuine mobile-layout pass wasn't completed for any of the three products this round. No errors were seen at the width that was achievable. Recommend a manual spot-check on an actual phone.
6. Console errors: none on Authority Studio Portrait/Presence or the VectorFI homepage. One non-blocking third-party JS error was seen on the LemonSqueezy-hosted checkout iframe (a Sentry-proxy TypeError) that didn't affect checkout rendering or the displayed price.

---

## Cost audit, 12 Oct 2026

Full read-only audit of every paid service across Authority Studio and VectorFI, ~2 weeks after ads were paused, to find ongoing/unnecessary costs. No settings changed, nothing cancelled/paused/downgraded.

**Mystery charge:** matching skipped at Bruno's request (no merchant/amount/date supplied). Known recurring charges to check it against: Google Ads Authority Studio (Visa ...1305, 1st of month or $500 threshold -- last charge Oct 1, -$316.40, balance flat at $0.00 since); Google Cloud (same Visa, 1st of month -- Oct 1 was EUR4.20); Supabase (separate payment method, 1st of month -- Oct 1 was $34.35).

**Campaign status (confirmed, unchanged):** Authority Studio -- both campaigns (AI Portraits, Presence) and old Performance Max "Campaign #1" all Paused. VectorFI -- old "Campaign #1" Removed, "Coast FIRE" Paused. No re-enablement on either account.

**(a) Necessary -- keep:**
- Supabase (Vector Lab org): ~$35/mo (Sep invoice $35.00, Oct invoice $34.35 per email receipts). Org dashboard itself was inaccessible this session (session expired, login wall) so plan tier and per-project split weren't re-verified live.
- Google Cloud / Gemini API (VectorFI project only -- the other 4 projects in the billing account are dormant, Google auto-capped them at EUR88/mo each on Oct 7 as an inactivity safeguard, not real spend): ~EUR3.83 (~$4.10)/mo, 2-month Aug-Sep total EUR7.65, 84% of which is actual image-generation output. EUR20/mo budget alert configured, no spend cap, no billing anomalies.
- LemonSqueezy: no monthly fee, transaction fees only -- confirmed via Gmail (both recent orders were $0 net after 100% discount codes).
- GitHub (bcpina): Free + Copilot Free, $0/mo confirmed directly in billing settings.
- Vercel (bcpina@gmail.com, "Bruno Pina's projects" team): Hobby/free, $0/mo, no payment method. Appears to host side/dev projects (promptvault etc.) rather than live commercial traffic -- not confirmed either way this session.

**(b) Possibly reducible / unverified -- blocked by login walls, needs Bruno:**
- Vercel (vectorfiapp@gmail.com, the actual paid account): could not sign in. Still need plan, cost, seat count, confirmation Minh's seat is gone, and whether a proration credit is pending.
- Google Ads VectorFI (bcpina) billing/transactions page: blocked by a fresh Google login requirement mid-session (campaign-pause status was already confirmed earlier while the session was live). Gmail shows an Oct 2 invoice was issued (so Sept had some spend) -- amount unknown, balance not reconfirmed.
- Resend, Cloudflare (authoritystudio.app + myvectorfi.com renewals/add-ons), Lovable, Claude/Cowork billing, Google Workspace for authoritystudio.app: all blocked -- no cached session (Resend, LemonSqueezy dashboard, Cloudflare, Lovable), a forced re-auth (Claude.ai billing), or a 2FA/passkey challenge (Google Workspace admin). No Gmail receipts found for Resend, Cloudflare, Lovable, or Anthropic in the last 90-120 days either, which is suggestive but not conclusive of free tiers.

**(c) Candidates to cancel:** none confirmed -- both services with real visible spend (Supabase, Gemini API) are necessary live infrastructure, not ad-related waste. Any cancellation candidates would surface from the blocked items above (e.g. if Lovable turns out unused, or Minh's Vercel seat is still billing).

**Total known fixed monthly cost with ads off: ~$39/month confirmed** (Supabase ~$35 + Gemini API ~$4 + LemonSqueezy/GitHub/bcpina-Vercel $0 each), plus whatever the 6 blocked items above add once Bruno logs in.

**ToS flag:** Vercel's Hobby plan prohibits commercial use. Don't downgrade or touch the bcpina Hobby account's tier without first confirming, via the vectorfiapp login, that it isn't quietly hosting a live product -- all indications this session are that it only hosts side/dev projects, but this wasn't fully verified.

---

## Cost audit follow-up (interactive), 12 Oct 2026

Bruno logged into the 6 blocked services himself (Claude in Chrome, his authenticated browser) so the gaps from the same-day read-only audit above could be closed. No settings changed, nothing cancelled/paused/downgraded -- read-only throughout.

**Now confirmed:**
- **Vercel (vectorfiapp@gmail.com, paid account):** Pro Plan, Active. Billing cycle Sep 28 - Oct 28. Included Credit $0.01/$20.00 used (negligible overage). Upcoming Invoice: $20.00 flat. Next billing date Oct 28, 2026. Team Members: **1 only** (vectorfiapp, Owner) -- Minh's seat is confirmed gone, no pending extra seat cost. "Auto-add committers as $20/mo Developers" toggle is Off, so no surprise seat additions.
- **Google Ads VectorFI (bcpina@gmail.com, 572-181-1068):** Balance EUR0.00, no upcoming automatic payment. October (current month) net cost EUR0.00 so far -- confirms no new spend since Coast FIRE was paused ~2 weeks ago. Last payment Oct 1, EUR187.17 (cleared the Sept balance: Sept net cost EUR187.17 vs Sept payments EUR104.21). Same Visa ...1305 used for both Google Ads accounts (Authority Studio + VectorFI). History: Aug EUR304.21, Jul EUR160.61, Jun -EUR0.18, May -EUR0.93, Apr EUR132.66.
- **Resend (vectorfiapp@gmail.com workspace):** Transactional 3,000 emails/mo Free, Marketing 1,000 contacts Free. $0/mo confirmed directly on the billing page -- no payment method on file, no invoices.
- **Cloudflare (Vectorfiapp@gmail.com's Account):** No active subscriptions, no payment method on file -- $0/mo confirmed. Domains > Registrations shows "No domains registered with Cloudflare yet", meaning authoritystudio.app is DNS-only here (free); its actual registration (and renewal cost/date) is with a separate registrar, not identified this session. myvectorfi.com doesn't appear in this Cloudflare account at all -- may be under a different account or registrar entirely.
- **Lovable (Bruno's Lovable workspace):** Plano Free, 2 membros, 5 credits/day (resets daily at midnight UTC). "Upgrade to Pro" banner still showing -- not upgraded. $0/mo confirmed.
- **Claude/Cowork billing:** Plano Pro, Anual. Subscription shows "Assinatura feita via aplicativo iOS" -- billed through Apple's iOS App Store, not through Claude's own billing page directly. Exact price and renewal date aren't visible here; check Settings > Subscriptions on the iPhone for those.

**Still unresolved:**
- **Google Workspace admin (authoritystudio.app):** bcpina@gmail.com loops on the account chooser (same as before). vectorfiapp@gmail.com got further this time -- past the "administrator account" banner into an identity-verification step requiring a passkey ("Conclua o login usando sua chave de acesso"), which needs Bruno's own device/security key to complete. Genuinely inconclusive: could mean vectorfiapp@gmail.com does have Workspace admin rights, or could just be a standard verification step Google shows regardless. Needs Bruno to complete the passkey prompt directly to get a final yes/no -- not attempted further here per the 2FA-stop rule.

**Updated total known fixed monthly cost with ads off:** Supabase ~$35 + Gemini API ~$4 + Vercel (vectorfiapp) $20 + Resend/Cloudflare/Lovable/LemonSqueezy/GitHub/bcpina-Vercel $0 each = **~$59/month confirmed**, plus whatever Google Workspace turns out to cost (if it exists at all -- still unconfirmed) and whatever the domain registrar charges for authoritystudio.app + myvectorfi.com renewals (registrar not yet identified).

**Cancel/reduce candidates:** still none found. Every paid service checked is either necessary live infrastructure (Supabase, Gemini API, Vercel Pro for the real product) or already on a $0 free tier. Minh's Vercel seat -- the one real "waste" risk flagged in the first pass -- is confirmed already removed.


---

## Hibernation (Dec 2026)

Done 23 Dec 2026. Authority Studio and VectorFI were put into low-cost hibernation. Code, Supabase projects and Vercel projects are kept. Personal data was deleted after a backup. Bruno handles LemonSqueezy, the Gemini key and billing, the Vercel pause/downgrade and the Supabase downgrade himself.

### What was deleted (AI Portrait Generator App, Supabase ref xqfrfbfukebhutrdxglv)
- Storage bucket portrait-uploads emptied: 614 objects to 0
- generated_images: 134 rows
- generation_claims: 32 rows
- generation_jobs: 43 rows
- featured_applications: 2 rows
- reengagement_emails: 50 rows
- image_fetches: 3 rows
- welcome_emails: 35 rows
- presence_reports: 49 rows (1 kept, see below)
- public.users: 115 to 6 (109 deleted)
- auth.users: 83 to 6 (77 deleted)
- Resend (team vectorfiapp): 36 contacts deleted (now 0), 3 segments deleted (Never tried, Presence viewers, Portrait completers)

### What was kept
- Both Supabase projects: AI Portrait Generator App (xqfrfbfukebhutrdxglv) and VectorFI (pfylwkwldztmrzzqkcvg). The VectorFI database was NOT touched (feedback 4, user_profiles 2, auth.users 0).
- Both Vercel projects: authority-studio-launch and vectorfi (domains myvectorfi.com, www.myvectorfi.com)
- 6 user accounts in public.users and auth.users: Bruno's two accounts, Minh's three accounts, and f55c8819 (owner of the kept purchase)
- purchases: 1 row, with its payment fields
- Storage buckets and their policies; schema, RLS and constraints unchanged
- Resend domain authoritystudio.app (still verified)
- Edge functions, Gemini keys, all code on GitHub

Note: report 7213199b was kept, emptied, only to preserve the purchase record. The purchases table requires exactly one of job_id or report_id (constraint purchases_target_xor) and its foreign keys cascade, so deleting the report would have deleted the purchase. In that row input_data, report_output, error_detail and positioning_score were blanked. id, user_id, status, created_at and analyzed_at were kept. purchases also still holds client_ip and other payment fields, by Bruno's instruction.

### Env var NAMES only (never values)
Vercel, authority-studio-launch: REENGAGE_API_KEY, REENGAGE_CODE_COLD, REENGAGE_CODE_EXPIRY, REENGAGE_CODE_PRESENCE, REENGAGE_CODE_PORTRAIT, VITE_GUEST_FLOW, GUEST_FLOW, QUOTA_EXEMPT_EMAILS, SUPABASE_SERVICE_ROLE_KEY, VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY, CRON_SECRET, FEATURED_NOTIFY_TO, RESEND_API_KEY, ADMIN_EMAILS, LS_VARIANT_BUNDLE, LS_VARIANT_PRESENCE, LS_VARIANT_PREMIUM, LS_VARIANT_STARTER, LS_VARIANT_PROFESSIONAL, LS_STORE_ID, LS_API_KEY, LS_WEBHOOK_SECRET, APP_WEBHOOK_SECRET, LINKEDIN_API_KEY, LINKEDIN_API_URL, LINKEDIN_API_KEY_HEADER, GEMINI_API_KEY, DEPLOYMENT_URL, VERCEL_PROJECT_PRODUCTION_URL, VERCEL_AUTOMATION_BYPASS_SECRET (read from the Vercel dashboard on 23 Dec 2026; some exist in both Production and Preview).

Vercel, vectorfi: VITE_CORE_CHECKOUT_URL, VITE_SUPABASE_ANON_KEY, VITE_SUPABASE_URL, VITE_ENABLE_DEV_LICENSE_BYPASS, VITE_PRO_VARIANT_ID, VITE_CORE_VARIANT_ID, VITE_CORE_TO_PRO_LATE_CHECKOUT_URL, VITE_CORE_TO_PRO_CHECKOUT_URL, VITE_PRO_CHECKOUT_URL.

Supabase edge function secrets (VectorFI functions): HMAC_SECRET, PRO_VARIANT_ID, CORE_VARIANT_ID, ADMIN_PASSWORD, LEMONSQUEEZY_WEBHOOK_SECRET, GA4_API_SECRET, GA4_MEASUREMENT_ID, SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY.

### Backup and structure files
Location on Bruno's Mac: ~/Downloads/AS-portraits-backup/ (outside any code project; not in git).
- README.md
- portraits/: 43 files in 10 job folders (16 May to 28 Sep 2026), checked against the database by count and bytes
- presence_reports.json and presence_reports.csv: 18 rows (bcpina only)
- purchases.csv: 1 row, including the original report_id 7213199b-9b7a-4305-a014-7b3c29ae5882
- structure/ai-portrait-structure.json and .md, structure/vectorfi-structure.json and .md: tables, columns, constraints, indexes, RLS policies (including storage), public functions, triggers, enums, buckets, extensions, grants. No row data.
- structure/edge-functions/: ai-portrait/swift-service, and vectorfi/validate-license, submit-feedback, admin-feedback, sync-profile, lemonsqueezy-webhook

Not captured: secret values, Supabase-managed schemas, vault contents, other bucket files. Job 11f05aff (27 May) had 4 DB rows but its image files were already missing from storage.

### Vercel vs GitHub check (read-only, 23 Dec 2026)
- authority-studio-launch: live production is commit 43a809db (14 Sep 2026 17:56 UTC, "fix(pricing): the crawler HTML had its own copy of the old prices"). GitHub bcpina/authority-studio-launch main HEAD is also 43a809db. Identical. Nothing live is missing from GitHub.
- vectorfi: live production is commit dfc7af99 (17 Sep 2026 10:59 UTC, "fix(legal): refund policy said 7 days while everything else promised 30"). GitHub bcpina/VectorFI main HEAD is also dfc7af99. Identical. The 5 live VectorFI edge functions also match the repo source.
- Caveat: Vercel's deployment metadata names the repos under the GitHub account anhminh10a2hoa (Minh), not bcpina. The comparison was made against the bcpina repos, which carry the same commit SHAs. The anhminh10a2hoa repos were not directly readable, so confirm in Vercel (project Git settings) which repo is connected before reviving.
- Not compared: the AI Portrait edge function swift-service (only a "Hello name" template).

### Not checked in this pass
LinkdAPI (renidly.com) and Cloudflare (login needed). Check them for any ongoing cost.

### Costs and billing notes (at hibernation time)
Supabase Pro about $35/month (next invoice 1 Jan 2027, spend cap on). Vercel Pro (next billing 28 Dec 2026). Resend on the Free plan. Gemini API showed no traffic in the last 30 days (3 Google API keys, all restricted to the Gemini API only). Crons in authority-studio-launch vercel.json: weekly-report (Mon 07:00), sweep-stuck-jobs (06:30 daily), sweep-anonymous-users (04:00 daily).

### Revival checklist
- Supabase: undo the downgrade or un-pause both projects. The schema is still in place. If a project ever has to be rebuilt, use structure/*.json and *.md plus migrations 001-026 in the authority-studio-launch repo.
- Vercel: un-pause and upgrade if needed, then redeploy main (GitHub main equals live, see check above).
- Re-check the env var NAMES above in Vercel and the Supabase edge function secrets. Rotate any key you no longer trust.
- Restore LemonSqueezy webhooks and variant IDs (LS_* variables). Verify the webhook points to the right Supabase project.
- Gemini: check the 3 API keys and billing. Test one generation end to end.
- Resend: the domain authoritystudio.app is still verified. Contacts and segments were deleted, so re-create audiences only from users who opted in.
- Crons: confirm the 3 crons in vercel.json run after un-pausing.
- Re-check the git integration (repo owner anhminh10a2hoa vs bcpina), Google Ads campaigns, GA4 and Search Console before spending again.
- Smoke test: sign-up, portrait upload, checkout, webhook, report e-mail.


### Final billing changes (23 Dec 2026, supersedes "Costs and billing notes" above)
Vercel (team "Bruno's projects"):
- Both projects paused on 23 Dec 2026 (authority-studio-launch and vectorfi). authoritystudio.app and myvectorfi.com return 503 DEPLOYMENT_PAUSED.
- Git connections to the anhminh10a2hoa repos (anhminh10a2hoa/authority-studio-launch, anhminh10a2hoa/Vector-FI) were removed. Only the Vercel link was removed. No GitHub repo was touched.
- Pro was cancelled to Hobby on 23 Dec 2026, effective immediately. Prorated refund $3.33. No renewal on 28 Dec 2026. Both projects, domains and env var names were kept.

Supabase (org Vector Lab):
- anhminh10a2hoa@gmail.com (Administrator) was removed from the Vector Lab organization on 23 Dec 2026. Reason: Free plan allows 2 active free projects per member across all organizations, and his other organizations' projects counted against it. His other organizations and projects were not touched. His user accounts inside the app databases were not touched. bcpina@gmail.com is now the only member and Owner.
- Organization downgraded from Pro to Free on 23 Dec 2026, effective immediately. No add-ons were active on either project. The unused Pro time is refunded as account credit, and any unbilled usage is charged in one final invoice (no amount shown by the dashboard). No upcoming invoice is shown on the Free billing page.
- VectorFI restarted once because of the compute downgrade. Both projects are ACTIVE_HEALTHY. Row counts unchanged after the restart: AI Portrait purchases 1, presence_reports 1, public.users 6, auth.users 6. VectorFI feedback 4, user_profiles 2.
- The projects were NOT paused manually. Free projects pause by themselves after about a week of inactivity.
- Supabase restore window after pausing: docs say 90 days or 1 year. Check the project page once paused.

### Revival checklist additions
- Connect Vercel to bcpina/authority-studio-launch and bcpina/VectorFI before resuming.
- Rotate the Supabase keys and database password, and re-invite a developer if needed.
