## 2026-11-27 17:09 (auto) -- windows-11-arm 20261115.219 (win11-vs2026-arm64 family) [RETEST after build-break fix]

* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, includes #21179 eSpeak fix plus unrelated changes: new winBindings/_utils.py, several new/removed unit tests, markdownTranslate test suite removed, az locale docs added)
*

*# 2026-11-21 09:41 (auto) -- windows-11-arm 20261115.219 (win11-vs2026-arm64 family)

* Previously tested image: 20261112.217 (confirmed prod, served all 10 arm jobs cleanly on 2026-11-17 run 44104308638)

* Image 20261115.219 itself was never reached/served -- the x64 build job that failed runs on the standard (non-arm) windows runner, so this run yields NO new information about windows-11-arm 20261115.219 or the #14069/#14264 focus-theft issues. Treat this image as still UNTESTED.

*

* IMPORTANT FOR FUTURE RUNS: every try-testOnArm CI run will keep failing at the Build NVDA step (before reaching windows-11-arm system tests at all) until #21174 is fixed upstream and merged into this branch via the origin/master merge step. Check #21174's state first on the next run; do not re-diagnose this as an arm-image problem if the same Build NVDA / eSpeak error recurs.

*

*# 2026-11<https://github.com/LeonarddeR/nvda/actions/runs/44104308638>12.217 (win11-vs2026-arm64 family)
* Release <https://github.com/LeonarddeR/nvda/actions/runs/44104308638>-13 10:47:10 UTC (3.86 days old at detection) -- already flagged as rolled out; no override needed. (On 2026-11-13 this release was only 1.88 hours old and still prerelease=True; the scheduled Friday check correctly skipped it then and it has since flipped to rolled-out.)
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, 29 commits)

* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/44104308638>

* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)
* Image served: win11-vs2026-arm64/20261112.217 for ALL 10 arm jobs (clean rollout, no mixed pool)

*

*

*# 2026-11-06 16:03 (auto) -- windows-11-arm 20261101.203 (win11-vs2026-arm64 family)

* Previous<https://github.com/LeonarddeR/nvda/actions/runs/42248974511>; served ALL 10 arm jobs cleanly, l10n cancelled, on 2026-10-30 run 41058653164 -- that run had targeted 20261026.197)
* Release status at trigger time: prerelease=False, published 2026-11-02 16:33:38 UTC (3.98 days old at detection) -- already flagged as rolled out, no override needed
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, 12 commits)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/42248974511>

* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)
*
*<https://github.com/LeonarddeR/nvda/actions/runs/38900233524>>IL, chrome_annotations FAIL, installer FAIL, chrome_table FAIL, chrome_misc_aria FAIL, startupShutdown FAIL, chrome_misc FAIL, chrome_roleDescription FAIL, chrome_link FAIL, l10n CANCELLED
* Assessment: #14069 and #14264 STILL APPLY -- both OPEN; same focus-theft signature persists on the new image 20261101.203: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-11-06T16:22:48Z onward). No change -- the VS2026 arm64 image line continues to carry the same underlying focus-theft problem across this newest release.
*

*# 2026-10<https://github.com/LeonarddeR/nvda/actions/runs/41058653164>26-arm64 family)
<https://github.com/LeonarddeR/nvda/actions/runs/38900233524>>
* Previously tested image: 20261021.192 / 20261022.194 (mixed pool, confirmed on 2026-10-24 run 40076803794: 8 of 10 suites + l10n served 20261021.192, 2 of 10 served 20261022.194; both now prerelease=False)
*<https://github.com/LeonarddeR/nvda/actions/runs/38900233524>> 2026-10-27 08:31:56 UTC (3.18 days old at detection) -- already flagged as rolled out, no override needed
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, 19 commits)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/41058653164>

*
*<https://github.com/LeonarddeR/nvda/actions/runs/38900233524>>L 10 arm jobs (clean rollout, no mixed pool) -- NOT the targeted 20261026.197, and NOT 20261021.192/20261022.194 previously tested. ANOMALY: 20261025.196 has NO corresponding published GitHub release in actions/runner-images (gh api .../releases/tags/win11-vs2026-arm64%2F20261025.196 -> 404; absent from the full releases list even filtered on "20261025"). The hosted pool is running a build that was never published as a release -- the release list can no longer be treated as a complete/reliable map of what the pool is serving; a newer unreleased build can slot in ahead of a published one. Since 20261025.196 postdates the previously-tested 20261021.192/20261022.194, this is still a valid, novel test even though it wasn't the version targeted.
* Per-suite arm results (image served: win11-vs2026-arm64/20261025.196 for all 10 jobs): chrome_list FAIL, startupShutdown FAIL, chrome_annotations FAIL, installer FAIL, chrome_table FAIL, chrome_roleDescription FAIL, chrome_language FAIL, chrome_link FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, l10n CANCELLED
*<https://github.com/LeonarddeR/nvda/actions/runs/38900233524>>e focus-theft signature persists on the new (unreleased-but-served) image 20261025.196: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-10-30T13:12:38Z / 13:13:10Z). No change -- the VS2026 arm64 image line continues to carry the same underlying focus-theft problem.

*

*# 2026-10<https://github.com/LeonarddeR/nvda/actions/runs/40076803794>despite image still prerelease) -- windows-11-arm 20261022.194
*<https://github.com/LeonarddeR/nvda/actions/runs/38900233524>>2026-10-23 15:44:44 UTC (0.68 days old at detection) -- far below the ~3.3-day mark this log has used to justify overriding the prerelease flag before; normally this would gate (skip). OVERRIDDEN ANYWAY: user explicitly asked live in chat to run now rather than wait for rollout. Risk flagged: at well under a day old this image is very likely still deploying, so the hosted pool may still serve the old 20261013.183 image instead -- watch the served-image sample closely.
* Also noted: 20261021.192 (published 2026-10-22, ~1.9 days old) also still prerelease=True and skipped in favor of testing the newest release.

*<https://github.com/LeonarddeR/nvda/actions/runs/38900233524>>
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, incl. installer "ask to end running copies" changes, NVDAHelper UTF-8 compile flag, MathCAT speech fix, voice settings panel tests)

* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/40076803794> (first attempt 2026-10-24T08:07 failed at Build NVDA / Install Python step with an unrelated runner infra flake before any arm system tests ran -- re-ran failed jobs only via `gh run rerun --failed`, same run id, same commit; no new commit needed)

* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled) -- MIXED POOL: 2 of 10 ran suites served the brand-new 20261022.194 (0.68 days old at trigger, still prerelease=True), the other 8 (plus the cancelled l10n job) served 20261021.192 (1.9 days old at trigger, also still prerelease=True). CONFIRMS THE OVERRIDE WAS RIGHT (4th such confirmation, after 2026-09-09/09-17/10-09): both of the newest VS2026 arm64 releases were already live on the hosted pool well before their prerelease flag flipped to false -- 20261021.192 at under 2 days old, 20261022.194 at under 1 day old. The gap between "prerelease=True" and "actually serving" keeps shrinking; treat the flag as unreliable going forward rather than a hard gate, per user's live override this run.

* Per-suite arm results (image served noted per suite): installer FAIL (20261021.192), chrome_table FAIL (20261021.192), chrome_annotations FAIL (20261021.192), chrome_list FAIL (20261021.192), chrome_language FAIL (20261022.194), startupShutdown FAIL (20261021.192), chrome_roleDescription FAIL (20261021.192), chrome_link FAIL (20261022.194), chrome_misc_aria FAIL (20261021.192), chrome_misc FAIL (20261021.192), l10n CANCELLED (20261021.192)
* Assessment: #14069 and #14264 STILL APPLY -- both OPEN; same focus-theft signature persists on BOTH newly-served images (20261021.192 and 20261022.194): "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 20261021.192, 2026-10-24T08:26:41Z). No change -- the VS2026 arm64 image line continues to carry the same underlying focus-theft problem across the two newest releases.

*<https://github.com/LeonarddeR/nvda/actions/runs/38900233524>>
*# 2026-10-16 (auto) -- windows-11-arm 20261013.183 (win11-vs2026-arm64 family)
* Previously tested image: 20261004.176 (confirmed prod, served all 11 jobs cleanly on 2026-10-09 run 37959306044)
* Release <https://github.com/LeonarddeR/nvda/actions/runs/37959306044>-14 10:24:42 UTC (2.08 days old at detection) -- flag already flipped to rolled-out; no override needed. Flipped faster than the previously observed 3.3-5 day range (worth noting, not blocking, since a False flag has never been observed to lag rollout -- only True has lagged).
*

* Also noted: win11-arm64 (plain, pre-swap family) latest is 20261006.188, also prerelease=False, published same day (2026-10-14) -- not the family windows-11-arm has actually served since the 2026-09-25 VS2026 swap, so not targeted here.
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, incl. UIAHandler/comInterfaces TOM2 change, braille display gesture priority fix, winBindings icu test)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/38900233524>

* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)
* Per-suite arm results (image served: win11-vs2026-arm64/20261013.183 for all 11 jobs, clean rollout, no mixed pool): installer FAIL, chrome_list FAIL, chrome_table FAIL, chrome_misc FAIL, startupShutdown FAIL, chrome_annotations FAIL, chrome_language FAIL, chrome_roleDescription FAIL, chrome_link FAIL, chrome_misc_aria FAIL, l10n CANCELLED
* Assessme<https://github.com/LeonarddeR/nvda/actions/runs/37959306044>theft signature persists on the new image 20261013.183: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-10-16T12:41:53Z). No change -- the VS2026 arm64 image line continues to carry the same underlying focus-theft problem across releases.
*

*# 2026-10<https://github.com/LeonarddeR/nvda/actions/runs/37052401873>lags rollout) -- windows-11-arm 20261004.176

* Previously tested image: 20260924.168 (confirmed prod, served all 11 jobs cleanly on 2026-10-02 run 37052401873)
* Release status at trigger time: prerelease=True, published 2026-10-05 16:18:37 UTC (3.81 days old at detection) -- normally gates per the age/prerelease heuristic, but OVERRIDDEN: this log has now recorded the prerelease flag lagging actual hosted-pool rollout on at least two prior occasions (2026-09-09: new image already serving 7/10 suites while still prerelease=True; 2026-09-17: new image already serving 3/10 suites at only 1.75 days old, still prerelease=True) against a fastest-observed full rollout of 3.3 days. At 3.81 days old, 20261004.176 is already past that fastest-case mark, so waiting on the flag risked sitting on stale data another week. User confirmed this override live in chat on 2026-10-09.

* Also noted: win11-arm64/20261004.186 (plain arm64 family) published same day, also still prerelease=True -- not the family the windows-11-arm label has actually been serving since the 2026-09-25 VS2026 swap, so not targeted here.

* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, 19 commits incl. brlapi bindings update, CLI loglevel fix)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/37959306044>
* Result: failure (9 of 10 windows-11-arm suites failed; chrome_annotations and l10n cancelled)
* CONFIRMS<https://github.com/LeonarddeR/nvda/actions/runs/36131144605>3>20261004.176 cleanly (no mixed pool) despite the release still being flagged prerelease=True (3.85 days old at trigger, age climbed to ~4.2 days by run completion) in the GitHub API at trigger time -- the hosted pool had already fully rolled out. This is now the THIRD time the prerelease flag has lagged real rollout (also 2026-09-09, 2026-09-17); it should no longer be treated as a hard gate once an image clears ~3.3 days old -- check empirically instead of waiting for the flag to flip.
* Per-suite arm results (image served: win11-vs2026-arm64/20261004.176 for all 11 jobs): installer FAIL, chrome_link FAIL, startupShutdown FAIL, chrome_misc_aria FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_table FAIL, chrome_language FAIL, chrome_roleDescription FAIL, chrome_annotations CANCELLED, l10n CANCELLED
* Assessment: #14069 and #14264 STILL APPLY -- both OPEN; same focus-theft signature on the new image: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-10-09T16:49:48Z). No change -- the VS2026 arm64 image line continues to carry the same underlying focus-theft problem across releases.
*
*

* Previously tested image: 20260920.164 (win11-vs2026-arm64; confirmed prod, served all 10 arm suites in the 2026-09-25 run)
* Release status at trigger time: prerelease=False, published 2026-09-29 10:20:37 UTC (3.37 days old at detection)
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, large commit batch incl. word comment reporting fix)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/35206978828>5>3>
* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)
* Per-suite arm results (image served: win11-vs2026-arm64/20260924.168 for all 11 jobs, clean rollout, no mixed pool): installer FAIL, chrome_annotations FAIL, startupShutdown FAIL, chrome_list FAIL, chrome_roleDescription FAIL, chrome_misc FAIL, chrome_language FAIL, chrome_misc_aria FAIL, chrome_link FAIL, chrome_table FAIL, l10n CANCELLED
* Assessment: #14069 and #14264 STILL APPLY -- both OPEN; same focus-theft signature persists on the new VS2026 arm64 image 20260924.168: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-10-02T19:32:39Z). No change from the 2026-09-25 run on 20260920.164/174 -- the VS2026 arm64 label swap has not affected the underlying focus-theft problem.
*
*

* Release status at trigger time: prerelease=False, published 2026-09-21 12:51:45 UTC (3.95 days old at detection)
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, security.md change)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/34375777935>8>5>
* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)
* Per-suite arm results (image served: win11-vs2026-arm64/20260920.164 for all): installer FAIL, chrome_annotations FAIL, startupShutdown FAIL, chrome_list FAIL, chrome_misc_aria FAIL, chrome_link FAIL, chrome_language FAIL, chrome_misc FAIL, chrome_table FAIL, chrome_roleDescription FAIL, l10n CANCELLED
* Assessment: #14069 and #14264 STILL APPLY -- both OPEN; same focus-theft signature persists even on the new VS2026 arm64 image: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-09-25T12:15:28Z). The image family swap did not fix the underlying focus-theft problem.
* NOTE: this run falls inside the announced windows-11-arm -> VS2026 arm64 label swap window (2026-09-21 to 2026-09-30, actions/runner-images #14602). Watch the served image string closely -- it may report a win11-vs2026-arm64 release instead of win11-arm64 if the swap has already landed.
*


*# 2026-09-17 11:46 -- windows-11-arm 20260914.169 (manual override -- prerelease flag known to lag rollout)

* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)
* CONFIRMS THE OVERRIDE WAS RIGHT: pool was already MIXED at 1.75-2 days old and still prerelease=True -- 3 of 10 suites served the new 20260914.169, 7 of 10 still served 20260906.161. This is the second consecutive week the prerelease flag has visibly lagged actual pool rollout (also seen 2026-09-09). Treat prerelease as a soft signal only -- worth checking a fresh release even while still marked prerelease=True, not waiting for the flag to flip.

* Per-suite arm results (image served): chrome_annotations FAIL(20260906.161), startupShutdown FAIL(20260906.161), chrome_table FAIL(20260914.169), chrome_misc_aria FAIL(20260914.169), chrome_roleDescription FAIL(20260906.161), installer FAIL(20260914.169), chrome_list FAIL(20260906.161), chrome_language FAIL(20260906.161), chrome_link FAIL(20260906.161), chrome_misc FAIL(20260906.161), l10n CANCELLED

* Assessment: #14069 and #14264 STILL APPLY -- both OPEN; same focus-theft signature on BOTH served images: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 20260906.161, 2026-09-17T10:03:45Z) and "Specific speech did not occur before timeout: NVDA Launcher" (installer job, 20260914.169, 2026-09-17T10:04:12Z)
* UPCOMING: GitHub is switching the windows-11-arm label to the VS2026 arm64 image between 2026-09-21 and 2026-09-30 (actions/runner-images issue #14602) -- that swap is the next likely point for behaviour to change; it is close now, watch for it next run.

*


*
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/34375777935>
* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)

* NOTE: MIXED POOL despite the rollout gate — 7 of 10 suites actually served 20260906.161 (the release still flagged prerelease=True at trigger time and remained prerelease=True after the run), only 3 served the targeted 20260830.155. This is the first time the prerelease flag has visibly LAGGED actual pool rollout rather than leading it; treat prerelease=False as sufficient-but-not-necessary evidence of rollout going forward, not a strict gate — a still-prerelease image can already be partially live.

* Per-suite arm results (image served): installer FAIL(20260906.161), startupShutdown FAIL(20260830.155), chrome_annotations FAIL(20260906.161), chrome_table FAIL(20260906.161), chrome_misc FAIL(20260830.155), chrome_misc_aria FAIL(20260830.155), chrome_roleDescription FAIL(20260906.161), chrome_list FAIL(20260906.161), chrome_language FAIL(20260906.161), chrome_link FAIL(20260906.161)
*

* Assessme<https://github.com/LeonarddeR/nvda/actions/runs/31363577205>heft signature on BOTH served images: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 20260830.155, 2026-09-09T16:35:24Z) and "Specific speech did not occur before timeout: NVDA Launcher" (installer job, 20260906.161, 2026-09-09T16:37:05Z)

*

<https://github.com/LeonarddeR/nvda/actions/runs/29764022234>>

* Branch update: merged leonard/try-testOnArm (prek auto-fix, kept clean log); merged origin/master (advanced, 32 commits; brought in a new 11th arm suite: l10n)

* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/33167538282>
* Result: <https://github.com/LeonarddeR/nvda/actions/runs/31085283637>10n suite added by the origin/master merge passed)
* NOTE: all 11 windows-11-arm jobs SERVED image 20260823.149 (clean rollout, no mixed pool) — confirms the prerelease flag flipped to false around 2026-08-27/28, roughly 3.9 days after publication (2026-08-24), consistent with the 3.3-5 day rollout window observed previously.
*


* Assessment: #14069 and #14264 STILL APPLY — both OPEN; same focus-theft signature on the new image: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (e.g. startupShutdown job, 2026-08-28T11:53:05Z)

*

*# 2026-08<https://github.com/LeonarddeR/nvda/actions/runs/31363577205> rollout age guard)

* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/31881422116>

*

*<https://github.com/LeonarddeR/nvda/actions/runs/29764022234>>

* NOTE: all 10 runners SERVED image 20260809.134 — rollout completed in ~3.3 days, faster than the assumed 4-5 days. The 4-day age guard was too conservative here; this was a real test on the new image.
* NOTE: the 2026-08-10 run (31363577205) ran on a MIXED pool (7 suites on 20260727.122, 3 on 20260804.129). Sampling a single arm job to determine "last tested image" is unreliable during rollout — sample all arm jobs.
* Per-suit<https://github.com/LeonarddeR/nvda/actions/runs/31085283637>_annotations FAIL, chrome_language FAIL, chrome_link FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, chrome_roleDescription FAIL, chrome_table FAIL
* Assessme<https://github.com/LeonarddeR/nvda/actions/runs/30566465513>heft signature on the new image: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA"
*

*# 2026-08-10 08:51 — windows-11-arm 20260804.129

*

* Branch update: merged origin/master (advanced); merged leonard/try-testOnArm (prek auto-fix, kept clean log)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/31363577205>
* Result: failure (all 10 windows-11-arm suites failed)
* NOTE: ru<https://github.com/LeonarddeR/nvda/actions/runs/30517046822>8>led out (previous 2026-08-06 run still got 20260727.122). This is the first real test on 20260804.129.
* Assessment: #14069 and #14264 STILL APPLY — both OPEN; same focus-theft signature on the new image: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA"
*


*# 2026-08-06 10:31 — windows-11-arm 20260804.129

<https://github.com/LeonarddeR/nvda/actions/runs/29764022234>>

* Previously tested image: 20260727.122

* Branch update: merged origin/master (advanced); merged leonard/try-testOnArm (prek auto-fix, kept clean log)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/30084982840>7>
* Result: <https://github.com/LeonarddeR/nvda/actions/runs/30566465513>
* NOTE: runners STILL served image 20260727.122 — release 20260804.129 (published 2026-08-04) had not rolled out to the hosted win11-arm64 pool as of 2026-08-06. Effectively another re-test on the previous image.

*
*
*# 2026-07-31 18:37 — windows-11-arm 20260727.122 (retry 2 — rollout lag)

* Previous<https://github.com/LeonarddeR/nvda/actions/runs/29953208083>60727.122 still got the old image; retrying again)
* Branch update: merged origin/master (advanced); merged leonard/try-testOnArm (prek auto-fix, kept clean log)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/30517046822>8>
* Result: failure (all 10 windows-11-arm suites failed)
* NOTE: runners served image 20260727.122 — the new image HAS rolled out; this is the first real test on it (both 2026-07-30 runs got 20260719.114 due to rollout lag).

* Assessment: #14069 and #14264 STILL APPLY — both OPEN; same focus-theft signature on the new image: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA"


*

*<https://github.com/LeonarddeR/nvda/actions/runs/29764022234>>
*# 2026-07-30 19:32 — windows-11-arm 20260727.122 (retry — rollout lag)

* Previously tested image: 20260719.114 (runs on 2026-07-30 morning for 20260727.122 still got the old image; retrying now that rollout may have completed)
* Branch u<https://github.com/LeonarddeR/nvda/actions/runs/30084982840>m (prek auto-fix), kept full log
* Result: failure (all 10 windows-11-arm suites failed)

* NOTE: runners STILL served image 20260719.114 — release 20260727.122 (published 2026-07-27) had not rolled out to the hosted win11-arm64 pool as of 2026-07-30 evening. Effectively another re-test on the previous image.
* Per-suite arm results: startupShutdown FAIL, installer FAIL, chrome_annotations FAIL, chrome_language FAIL, chrome_link FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, chrome_roleDescription FAIL, chrome_table FAIL

* Previous<https://github.com/LeonarddeR/nvda/actions/runs/29953208083>

* Branch update: merged leonard/try-testOnArm (prek auto-fix, kept full log) and origin/master (advanced)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/30517046822>
* Result: failure (all 10 windows-11-arm suites failed)
* NOTE: runners served image 20260719.114 — release 20260727.122 (published 2026-07-27) had NOT rolled out to the hosted win11-arm64 pool at run time. Effectively a re-test on the previous image.

* Per-suite arm results: startupShutdown FAIL, installer FAIL, chrome_annotations FAIL, chrome_language FAIL, chrome_link FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, chrome_roleDescription FAIL, chrome_table FAIL

*# 2026-07<https://github.com/LeonarddeR/nvda/actions/runs/29764022234>


* Previously tested image: 20260714.109
* Branch update: merged origin/master (advanced)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/30084982840>
* Result: failure (all 10 windows-11-arm suites failed)
* NOTE: runners served image 20260719.114 — the new image HAS rolled out; this is the first real test on it (previous two runs got 20260714.109 due to rollout lag).
* Per-suite arm results: startupShutdown FAIL, installer FAIL, chrome_annotations FAIL, chrome_language FAIL, chrome_link FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, chrome_roleDescription FAIL, chrome_table FAIL
* Assessment: #14069 and #14264 STILL APPLY — both OPEN; same focus-theft signature on the new image: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA"

## 2026-07-22 21:58 — windows-11-arm 20260719.114 (retry — rollout lag)

* Previously tested image: 20260714.109 (run on 2026-07-20 for 20260719.114 still got the old image; retrying now that rollout may have completed)
* Branch update: merged leonard/try-testOnArm (prek auto-fix) and origin/master (advanced)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/29953208083>
* Per-suite arm results: startupShutdown FAIL, installer FAIL, chrome_link FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_misc_aria FAIL; chrome_annotations/chrome_language/chrome_roleDescription/chrome_table CANCELLED
* Assessment: #14069 and #14264 STILL APPLY — both OPEN; same focus-theft signature: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA"
## 2026-07-20 19:58 — windows-11-arm 20260719.114

* Previously tested image: 20260714.109
* Branch update: merged origin/master (advanced)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/29764022234>
* Result: failure (all 10 windows-11-arm suites failed)
* NOTE: runners still served image 20260714.109 — release 20260719.114 exists in actions/runner-images but had not rolled out to the hosted pool at run time. Effectively a re-test on the old image.
* Per-suite arm results: startupShutdown FAIL, installer FAIL, chrome_annotations FAIL, chrome_language FAIL, chrome_link FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, chrome_roleDescription FAIL, chrome_table FAIL
* Assessment: #14069 and #14264 STILL APPLY — both OPEN; failures show the known focus-theft signature: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA"
