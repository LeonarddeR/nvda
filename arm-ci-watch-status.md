## 2026-12-11 13:50 (auto) -- windows-11-arm win11-vs2026-arm64/20261207.238

* Previously tested image: 20261127.230 (served all 11 arm jobs cleanly on 2026-12-05, run 47496595335; all FAILED focus-theft, except l10n cancelled)
* Release status at trigger time: prerelease=True, published 2026-12-08 12:56:55 UTC (3 days old at trigger) -- informational only, NOT a gate (per standing rule: prerelease flag has lagged real pool rollout repeatedly since 2026-09-09; not treated as a hard stop)
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, 14 commits / 15 files, incl. keyboardHandler.py, installer.py, config/__init__.py, oneCore.py changes and new unit tests)
*

*# 2026-12-05 08:xx (auto, corrected detection rule) -- windows-11-arm win11-vs2026-arm64/20261127.230

* Previously tested image: 20261123.225 (served all 11 arm jobs on 2026-11-27, run 46031241756; all FAILED focus-theft)
* Release <https://github.com/LeonarddeR/nvda/actions/runs/47496595335>01 18:21:01 UTC (3.57 days old at trigger) -- informational only, NOT a gate (detection rule changed today: the prerelease flag has lagged real pool rollout on every one of 5 prior checks since 2026-09-09, so we no longer wait for it to flip)
* Branch u<https://github.com/LeonarddeR/nvda/actions/runs/47496595335>the log again; restored clean version); merged origin/master (advanced, 113 files incl. locale updates, winVersion.py/kernel32.py changes, userGuide updates); also committed a one-off renormalize of user_docs/en/changes.md line endings that was blocking the merge
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/47496595335>
* Result: failure (10 of 11 windows-11-arm suites failed; l10n cancelled) -- NOTE: this run completed on 2026-12-05 but the previous automation session ended before Steps 3-6 ran; recorded retroactively by the 2026-12-11 follow-up run.

* Image served: win11-vs2026-arm64/20261127.230 for all 11 arm jobs (clean rollout, no mixed pool)

* Per-suite arm results: startupShutdown FAIL, chrome_list FAIL, chrome_annotations FAIL, installer FAIL, chrome_language FAIL, chrome_link FAIL, chrome_table FAIL, chrome_misc_aria FAIL, chrome_misc FAIL, chrome_roleDescription FAIL, l10n CANCELLED

*

* Assessment: #14069 and #14264 STILL APPLY -- both OPEN (confirmed via gh issue view on 2026-12-11); same focus-theft signature persists on image 20261127.230: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-12-05T08:16:40Z onward). No change.

*

*# 2026-11-27 17:09 (auto) -- windows-11-arm 20261123.225 (win11-vs2026-arm64 family) [RETEST after build-break fix; targeted 20261115.219, pool actually served newer 20261123.225]

* Previous<https://github.com/LeonarddeR/nvda/actions/runs/46031241756>0 arm jobs cleanly on 2026-11-17 run 44104308638). 20261115.219 was targeted on 2026-11-21 but never actually reached/served -- blocked by repo-wide build break nvaccess/nvda#21174. This run re-targeted 20261115.219 now that the break is fixed, but see NOTE below: the hosted pool had already moved past it.

* Release status at trigger time: 20261115.219 prerelease=False, published 2026-11-17 22:22:40 UTC (10.79 days old) -- long since rolled out (this was the targeted release). 20261123.225 published 2026-11-24 11:01:47 UTC, 3.21 days old, STILL flagged prerelease=True at trigger time -- normally gated/skipped, but turned out to already be fully live (see NOTE). This is now the 5th time this log has observed the prerelease flag lagging actual pool rollout (also 2026-09-09, 2026-09-17, 2026-10-09, 2026-10-24) -- continue treating it as a soft signal, not a hard gate, once a release clears ~3 days old.
* Build-br<https://github.com/LeonarddeR/nvda/actions/runs/46031241756>C 18.12 / VS toolset 18.12) is now CLOSED (closed 2026-11-24), fixed by #21179 "Fix espeak compile" (commit 24e664da29), confirmed present in branch history after the origin/master merge below. CONFIRMED FIXED: Build NVDA (x64, 3.13.17) completed successfully this run (previous run 2026-11-21 failed here every time) -- the repo-wide break no longer blocks reaching the arm system tests.
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, includes #21179 eSpeak fix plus unrelated changes: new winBindings/_utils.py, several new/removed unit tests, markdownTranslate test suite removed, az locale docs added)

* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/46031241756>

* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)
* NOTE: all 11 windows-11-arm jobs SERVED win11-vs2026-arm64/20261123.225 (clean rollout, no mixed pool) -- NOT the targeted 20261115.219. The hosted pool had already fully advanced to the next release (still prerelease=True, 3.21 days old at trigger) by the time this run executed. Since 20261123.225 postdates both 20261115.219 and the last confirmed-tested 20261112.217, this is still a valid, novel test -- it supersedes the originally targeted image. Treat 20261115.219 as permanently skipped/superseded; no need to retarget it specifically.

*

* Per-suite arm results (image served: win11-vs2026-arm64/20261123.225 for all 11 jobs): chrome_annotations FAIL, installer FAIL, chrome_table FAIL, startupShutdown FAIL, chrome_list FAIL, chrome_roleDescription FAIL, l10n CANCELLED, chrome_language FAIL, chrome_misc_aria FAIL, chrome_link FAIL, chrome_misc FAIL
* Assessme<https://github.com/LeonarddeR/nvda/actions/runs/44886098882>ia gh issue view at run time); same focus-theft signature persists on the new image 20261123.225: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-11-27T16:27:43Z onward). No change -- fixing the unrelated eSpeak/MSVC build break did not affect the underlying runner-image focus-theft problem, as expected (different root cause: #14069 is a Windows-11 privacy first-run-experience foreground-stealing issue, #14264 is a wsl.exe/Windows-Terminal update prompt foreground-stealing issue; neither relates to the compiler toolchain).
*

*# 2026-11-21 09:41 (auto) -- windows-11-arm 20261115.219 (win11-vs2026-arm64 family)
<https://github.com/LeonarddeR/nvda/actions/runs/42248974511>>

* Previous<https://github.com/LeonarddeR/nvda/actions/runs/44886098882>0 arm jobs cleanly on 2026-11-17 run 44104308638)
* Release status at trigger time: prerelease=False, published 2026-11-17 22:22:40 UTC (3.43 days old at detection) -- already flagged as rolled out; no override needed.

* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, large commit batch incl. UIAHandler/winword changes, speech.py change, settingsDialogs addition, locale updates)
*<https://github.com/LeonarddeR/nvda/actions/runs/42248974511>>886098882>
<https://github.com/LeonarddeR/nvda/actions/runs/42248974511>>

* Result: INCONCLUSIVE -- arm system tests never ran. Build NVDA (x64, 3.13.17) failed before any system-test job started, and the same failure reproduced identically after `gh run rerun --failed` on a fresh runner, so this is NOT an infra flake.
*
* Build fa<https://github.com/LeonarddeR/nvda/actions/runs/44104308638>std.h / compat\endian.h -- __has_include_next is not defined. This is a REPO-WIDE break, unrelated to the windows-11-arm image: tracked upstream as nvaccess/nvda#21174 (opened 2026-11-19, p1), caused by the standard windows-2025-vs2026 runner image moving from VS toolset 18.11 to 18.12 (MSVC 14.52), which eSpeak-ng's compat header does not support (espeak-ng/espeak-ng#2702). Confirmed this also broke nvaccess/nvda's own master branch CI starting with run 44661524916 (2026-11-20), after master runs on 2026-11-18/19 succeeded.
* Image 20261115.219 itself was never reached/served -- the x64 build job that failed runs on the standard (non-arm) windows runner, so this run yields NO new information about windows-11-arm 20261115.219 or the #14069/#14264 focus-theft issues. Treat this image as still UNTESTED.
* IMPORTANT FOR FUTURE RUNS: every try-testOnArm CI run will keep failing at the Build NVDA step (before reaching windows-11-arm system tests at all) until #21174 is fixed upstream and merged into this branch via the origin/master merge step. Check #21174's state first on the next run; do not re-diagnose this as an arm-image problem if the same Build NVDA / eSpeak error recurs.
*<https://github.com/LeonarddeR/nvda/actions/runs/42248974511>>
<https://github.com/LeonarddeR/nvda/actions/runs/42248974511>>

*# 2026-11<https://github.com/LeonarddeR/nvda/actions/runs/44104308638>12.217 (win11-vs2026-arm64 family)

* Previously tested image: 20261101.203 (confirmed prod, served all 10 arm jobs cleanly on 2026-11-06 run 42248974511)

* Release status at trigger time: prerelease=False, published 2026-11-13 10:47:10 UTC (3.86 days old at detection) -- already flagged as rolled out; no override needed. (On 2026-11-13 this release was only 1.88 hours old and still prerelease=True; the scheduled Friday check correctly skipped it then and it has since flipped to rolled-out.)

* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, 29 commits)
*<https://github.com/LeonarddeR/nvda/actions/runs/42248974511>>104308638>
*<https://github.com/LeonarddeR/nvda/actions/runs/42248974511>>

* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)
* Image served: win11-vs2026-arm64/20261112.217 for ALL 10 arm jobs (clean rollout, no mixed pool)
* Per-suite arm results: chrome_misc_aria FAIL, installer FAIL, chrome_list FAIL, chrome_table FAIL, chrome_misc FAIL, chrome_annotations FAIL, chrome_link FAIL, startupShutdown FAIL, chrome_roleDescription FAIL, chrome_language FAIL, l10n CANCELLED

* Assessment: #14069 and #14264 STILL APPLY -- both OPEN; same focus-theft signature persists on the new image 20261112.217: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-11-17T14:50:58Z onward). No change -- the VS2026 arm64 image line continues to carry the same underlying focus-theft problem.

*<https://github.com/LeonarddeR/nvda/actions/runs/42248974511>>

*# 2026-11-06 16:03 (auto) -- windows-11-arm 20261101.203 (win11-vs2026-arm64 family)

* Previously tested image: 20261025.196 (unreleased/unpublished build; served ALL 10 arm jobs cleanly, l10n cancelled, on 2026-10-30 run 41058653164 -- that run had targeted 20261026.197)
* Release status at trigger time: prerelease=False, published 2026-11-02 16:33:38 UTC (3.98 days old at detection) -- already flagged as rolled out, no override needed
* Branch u<https://github.com/LeonarddeR/nvda/actions/runs/41058653164>the log again; restored clean version); merged origin/master (advanced, 12 commits)

*

* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/42248974511>

* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)

* Image served: win11-vs2026-arm64/20261101.203 for ALL 10 arm jobs (clean rollout, no mixed pool, no anomaly -- matched the targeted release exactly)

* Per-suite arm results: chrome_list FAIL, chrome_language FAIL, chrome_annotations FAIL, installer FAIL, chrome_table FAIL, chrome_misc_aria FAIL, startupShutdown FAIL, chrome_misc FAIL, chrome_roleDescription FAIL, chrome_link FAIL, l10n CANCELLED
* Assessme<https://github.com/LeonarddeR/nvda/actions/runs/41058653164>theft signature persists on the new image 20261101.203: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-11-06T16:22:48Z onward). No change -- the VS2026 arm64 image line continues to carry the same underlying focus-theft problem across this newest release.
*

*# 2026-10-30 13:52 (auto) -- windows-11-arm 20261026.197 (win11-vs2026-arm64 family)

* Previously tested image: 20261021.192 / 20261022.194 (mixed pool, confirmed on 2026-10-24 run 40076803794: 8 of 10 suites + l10n served 20261021.192, 2 of 10 served 20261022.194; both now prerelease=False)

* Release <https://github.com/LeonarddeR/nvda/actions/runs/40076803794>-27 08:31:56 UTC (3.18 days old at detection) -- already flagged as rolled out, no override needed

*

* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, 19 commits)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/41058653164>

* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)
* NOTE: runners SERVED win11-vs2026-arm64/20261025.196 for ALL 10 arm jobs (clean rollout, no mixed pool) -- NOT the targeted 20261026.197, and NOT 20261021.192/20261022.194 previously tested. ANOMALY: 20261025.196 has NO corresponding published GitHub release in actions/runner-images (gh api .../releases/tags/win11-vs2026-arm64%2F20261025.196 -> 404; absent from the full releases list even filtered on "20261025"). The hosted pool is running a build that was never published as a release -- the release list can no longer be treated as a complete/reliable map of what the pool is serving; a newer unreleased build can slot in ahead of a published one. Since 20261025.196 postdates the previously-tested 20261021.192/20261022.194, this is still a valid, novel test even though it wasn't the version targeted.
* Per-suite arm results (image served: win11-vs2026-arm64/20261025.196 for all 10 jobs): chrome_list FAIL, startupShutdown FAIL, chrome_annotations FAIL, installer FAIL, chrome_table FAIL, chrome_roleDescription FAIL, chrome_language FAIL, chrome_link FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, l10n CANCELLED
* Assessme<https://github.com/LeonarddeR/nvda/actions/runs/40076803794>theft signature persists on the new (unreleased-but-served) image 20261025.196: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-10-30T13:12:38Z / 13:13:10Z). No change -- the VS2026 arm64 image line continues to carry the same underlying focus-theft problem.
*

*# 2026-10<https://github.com/LeonarddeR/nvda/actions/runs/38900233524>despite image still prerelease) -- windows-11-arm 20261022.194

* Previously tested image: 20261013.183 (confirmed prod, served all 11 jobs cleanly on 2026-10-16 run 38900233524)

*
* Release status at trigger time: prerelease=True, published 2026-10-23 15:44:44 UTC (0.68 days old at detection) -- far below the ~3.3-day mark this log has used to justify overriding the prerelease flag before; normally this would gate (skip). OVERRIDDEN ANYWAY: user explicitly asked live in chat to run now rather than wait for rollout. Risk flagged: at well under a day old this image is very likely still deploying, so the hosted pool may still serve the old 20261013.183 image instead -- watch the served-image sample closely.

* Also noted: 20261021.192 (published 2026-10-22, ~1.9 days old) also still prerelease=True and skipped in favor of testing the newest release.
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, incl. installer "ask to end running copies" changes, NVDAHelper UTF-8 compile flag, MathCAT speech fix, voice settings panel tests)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/40076803794> (first attempt 2026-10-24T08:07 failed at Build NVDA / Install Python step with an unrelated runner infra flake before any arm system tests ran -- re-ran failed jobs only via `gh run rerun --failed`, same run id, same commit; no new commit needed)
* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled) -- MIXED POOL: 2 of 10 ran suites served the brand-new 20261022.194 (0.68 days old at trigger, still prerelease=True), the other 8 (plus the cancelled l10n job) served 20261021.192 (1.9 days old at trigger, also still prerelease=True). CONFIRMS THE OVERRIDE WAS RIGHT (4th such confirmation, after 2026-09-09/09-17/10-09): both of the newest VS2026 arm64 releases were already live on the hosted pool well before their prerelease flag flipped to false -- 20261021.192 at under 2 days old, 20261022.194 at under 1 day old. The gap between "prerelease=True" and "actually serving" keeps shrinking; treat the flag as unreliable going forward rather than a hard gate, per user's live override this run.

* Per-suit<https://github.com/LeonarddeR/nvda/actions/runs/38900233524>L (20261021.192), chrome_table FAIL (20261021.192), chrome_annotations FAIL (20261021.192), chrome_list FAIL (20261021.192), chrome_language FAIL (20261022.194), startupShutdown FAIL (20261021.192), chrome_roleDescription FAIL (20261021.192), chrome_link FAIL (20261022.194), chrome_misc_aria FAIL (20261021.192), chrome_misc FAIL (20261021.192), l10n CANCELLED (20261021.192)

* Assessme<https://github.com/LeonarddeR/nvda/actions/runs/37959306044>theft signature persists on BOTH newly-served images (20261021.192 and 20261022.194): "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 20261021.192, 2026-10-24T08:26:41Z). No change -- the VS2026 arm64 image line continues to carry the same underlying focus-theft problem across the two newest releases.
*

*# 2026-10-16 (auto) -- windows-11-arm 20261013.183 (win11-vs2026-arm64 family)

*

* Previously tested image: 20261004.176 (confirmed prod, served all 11 jobs cleanly on 2026-10-09 run 37959306044)

* Release status at trigger time: prerelease=False, published 2026-10-14 10:24:42 UTC (2.08 days old at detection) -- flag already flipped to rolled-out; no override needed. Flipped faster than the previously observed 3.3-5 day range (worth noting, not blocking, since a False flag has never been observed to lag rollout -- only True has lagged).
* Also noted: win11-arm64 (plain, pre-swap family) latest is 20261006.188, also prerelease=False, published same day (2026-10-14) -- not the family windows-11-arm has actually served since the 2026-09-25 VS2026 swap, so not targeted here.
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, incl. UIAHandler/comInterfaces TOM2 change, braille display gesture priority fix, winBindings icu test)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/38900233524>
* Result: <https://github.com/LeonarddeR/nvda/actions/runs/37052401873>4>led)

* Per-suite arm results (image served: win11-vs2026-arm64/20261013.183 for all 11 jobs, clean rollout, no mixed pool): installer FAIL, chrome_list FAIL, chrome_table FAIL, chrome_misc FAIL, startupShutdown FAIL, chrome_annotations FAIL, chrome_language FAIL, chrome_roleDescription FAIL, chrome_link FAIL, chrome_misc_aria FAIL, l10n CANCELLED

* Assessment: #14069 and #14264 STILL APPLY -- both OPEN; same focus-theft signature persists on the new image 20261013.183: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-10-16T12:41:53Z). No change -- the VS2026 arm64 image line continues to carry the same underlying focus-theft problem across releases.
*<https://github.com/LeonarddeR/nvda/actions/runs/31881422116>>

*# 2026-10-09 (auto, manual override -- prerelease flag historically lags rollout) -- windows-11-arm 20261004.176

*

* Previously tested image: 20260924.168 (confirmed prod, served all 11 jobs cleanly on 2026-10-02 run 37052401873)
* Release status at trigger time: prerelease=True, published 2026-10-05 16:18:37 UTC (3.81 days old at detection) -- normally gates per the age/prerelease heuristic, but OVERRIDDEN: this log has now recorded the prerelease flag lagging actual hosted-pool rollout on at least two prior occasions (2026-09-09: new image already serving 7/10 suites while still prerelease=True; 2026-09-17: new image already serving 3/10 suites at only 1.75 days old, still prerelease=True) against a fastest-observed full rollout of 3.3 days. At 3.81 days old, 20261004.176 is already past that fastest-case mark, so waiting on the flag risked sitting on stale data another week. User confirmed this override live in chat on 2026-10-09.
* Also not<https://github.com/LeonarddeR/nvda/actions/runs/36131144605> same day, also still prerelease=True -- not the family the windows-11-arm label has actually been serving since the 2026-09-25 VS2026 swap, so not targeted here.
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, 19 commits incl. brlapi bindings update, CLI loglevel fix)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/37052401873>4>
* Result: failure (9 of 10 windows-11-arm suites failed; chrome_annotations and l10n cancelled)
* CONFIRMS THE OVERRIDE WAS RIGHT: all 11 windows-11-arm jobs served 20261004.176 cleanly (no mixed pool) despite the release still being flagged prerelease=True (3.85 days old at trigger, age climbed to ~4.2 days by run completion) in the GitHub API at trigger time -- the hosted pool had already fully rolled out. This is now the THIRD time the prerelease flag has lagged real rollout (also 2026-09-09, 2026-09-17); it should no longer be treated as a hard gate once an image clears ~3.3 days old -- check empirically instead of waiting for the flag to flip.

* Per-suite arm results (image served: win11-vs2026-arm64/20261004.176 for all 11 jobs): installer FAIL, chrome_link FAIL, startupShutdown FAIL, chrome_misc_aria FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_table FAIL, chrome_language FAIL, chrome_roleDescription FAIL, chrome_annotations CANCELLED, l10n CANCELLED
<https://github.com/LeonarddeR/nvda/actions/runs/31881422116>>
*

*<https://github.com/LeonarddeR/nvda/actions/runs/31881422116>>e focus-theft signature on the new image: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-10-09T16:49:48Z). No change -- the VS2026 arm64 image line continues to carry the same underlying focus-theft problem across releases.
*

*# 2026-10<https://github.com/LeonarddeR/nvda/actions/runs/35206978828>26-arm64 family, post label-swap)

* Previously tested image: 20260920.164 (win11-vs2026-arm64; confirmed prod, served all 10 arm suites in the 2026-09-25 run)
* Release <https://github.com/LeonarddeR/nvda/actions/runs/36131144605>-29 10:20:37 UTC (3.37 days old at detection)
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, large commit batch incl. word comment reporting fix)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/37052401873>

* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)

* Per-suite arm results (image served: win11-vs2026-arm64/20260924.168 for all 11 jobs, clean rollout, no mixed pool): installer FAIL, chrome_annotations FAIL, startupShutdown FAIL, chrome_list FAIL, chrome_roleDescription FAIL, chrome_misc FAIL, chrome_language FAIL, chrome_misc_aria FAIL, chrome_link FAIL, chrome_table FAIL, l10n CANCELLED
*
*

*# 2026-09<https://github.com/LeonarddeR/nvda/actions/runs/34375777935>
<https://github.com/LeonarddeR/nvda/actions/runs/31881422116>>

* Previously tested image: 20260906.161 (confirmed prod, majority of last run); 20260914.169 partially served (3/10) under manual override, not yet confirmed as prod on its own
*<https://github.com/LeonarddeR/nvda/actions/runs/31881422116>>206978828>-21 12:51:45 UTC (3.95 days old at detection)
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, security.md change)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/36131144605>
* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)

* Per-suite arm results (image served: win11-vs2026-arm64/20260920.164 for all): installer FAIL, chrome_annotations FAIL, startupShutdown FAIL, chrome_list FAIL, chrome_misc_aria FAIL, chrome_link FAIL, chrome_language FAIL, chrome_misc FAIL, chrome_table FAIL, chrome_roleDescription FAIL, l10n CANCELLED
* Assessment: #14069 and #14264 STILL APPLY -- both OPEN; same focus-theft signature persists even on the new VS2026 arm64 image: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 2026-09-25T12:15:28Z). The image family swap did not fix the underlying focus-theft problem.
*
* NOTE: this run falls inside the announced windows-11-arm -> VS2026 arm64 label swap window (2026-09-21 to 2026-09-30, actions/runner-images #14602). Watch the served image string closely -- it may report a win11-vs2026-arm64 release instead of win11-arm64 if the swap has already landed.

*<https://github.com/LeonarddeR/nvda/actions/runs/33167538282>

*# 2026-09-17 11:46 -- windows-11-arm 20260914.169 (manual override -- prerelease flag known to lag rollout)

*<https://github.com/LeonarddeR/nvda/actions/runs/30084982840>> this run; served 7/10 arm suites on 2026-09-09 while still flagged prerelease=True)

* Release <https://github.com/LeonarddeR/nvda/actions/runs/34375777935>15 15:22 UTC (1.75 days old at detection) -- normally gates, but OVERRIDDEN per user direction: last week proved the prerelease flag can lag actual hosted-pool rollout (20260906.161 was already serving 7/10 suites while still flagged prerelease=True)

* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/35206978828>
* Result: failure (10 of 10 windows-11-arm suites failed; l10n cancelled)
*<https://github.com/LeonarddeR/nvda/actions/runs/31881422116>>1.75-2 days old and still prerelease=True -- 3 of 10 suites served the new 20260914.169, 7 of 10 still served 20260906.161. This is the second consecutive week the prerelease flag has visibly lagged actual pool rollout (also seen 2026-09-09). Treat prerelease as a soft signal only -- worth checking a fresh release even while still marked prerelease=True, not waiting for the flag to flip.
* Per-suite arm results (image served): chrome_annotations FAIL(20260906.161), startupShutdown FAIL(20260906.161), chrome_table FAIL(20260914.169), chrome_misc_aria FAIL(20260914.169), chrome_roleDescription FAIL(20260906.161), installer FAIL(20260914.169), chrome_list FAIL(20260906.161), chrome_language FAIL(20260906.161), chrome_link FAIL(20260906.161), chrome_misc FAIL(20260906.161), l10n CANCELLED
*<https://github.com/LeonarddeR/nvda/actions/runs/31881422116>>
* Assessment: #14069 and #14264 STILL APPLY -- both OPEN; same focus-theft signature on BOTH served images: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 20260906.161, 2026-09-17T10:03:45Z) and "Specific speech did not occur before timeout: NVDA Launcher" (installer job, 20260914.169, 2026-09-17T10:04:12Z)
*<https://github.com/LeonarddeR/nvda/actions/runs/29953208083>>he VS2026 arm64 image between 2026-09-21 and 2026-09-30 (actions/runner-images issue #14602) -- that swap is the next likely point for behaviour to change; it is close now, watch for it next run.
*

*# 2026-09-09 18:16 — windows-11-arm 20260830.155

* Previous<https://github.com/LeonarddeR/nvda/actions/runs/33167538282>

* Release status at trigger time: prerelease=False, published 2026-09-01 12:13:50 UTC (rolled out; a newer release 20260906.161 also existed, still marked prerelease=True, 1.3 days old, published 2026-09-08 - skipped per rollout gate)
* Branch update: merged leonard/try-testOnArm (prek auto-fix mangled the log again; restored clean version); merged origin/master (advanced, 28 commits)

* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/34375777935>

* Result: <https://github.com/LeonarddeR/nvda/actions/runs/31363577205>led)

*<https://github.com/LeonarddeR/nvda/actions/runs/30084982840>>

* NOTE: MIXED POOL despite the rollout gate — 7 of 10 suites actually served 20260906.161 (the release still flagged prerelease=True at trigger time and remained prerelease=True after the run), only 3 served the targeted 20260830.155. This is the first time the prerelease flag has visibly LAGGED actual pool rollout rather than leading it; treat prerelease=False as sufficient-but-not-necessary evidence of rollout going forward, not a strict gate — a still-prerelease image can already be partially live.

* Assessment: #14069 and #14264 STILL APPLY — both OPEN; same focus-theft signature on BOTH served images: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (startupShutdown job, 20260830.155, 2026-09-09T16:35:24Z) and "Specific speech did not occur before timeout: NVDA Launcher" (installer job, 20260906.161, 2026-09-09T16:37:05Z)

* UPCOMING: GitHub is switching the windows-11-arm label to the VS2026 arm64 image between 2026-09-21 and 2026-09-30 (actions/runner-images issue #14602) — that swap is the next likely point for behaviour to change.
*<https://github.com/LeonarddeR/nvda/actions/runs/31881422116>>
*<https://github.com/LeonarddeR/nvda/actions/runs/29953208083>>
* Previous<https://github.com/LeonarddeR/nvda/actions/runs/31085283637>
* Release status at trigger time: prerelease=False, published 2026-08-24 14:10:51 UTC (3.89 days old at detection)
*<https://github.com/LeonarddeR/nvda/actions/runs/29953208083>> kept clean log); merged origin/master (advanced, 32 commits; brought in a new 11th arm suite: l10n)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/33167538282>
*

* Result: failure (10 of 10 known windows-11-arm suites failed; new l10n suite added by the origin/master merge passed)

* NOTE: all 11 windows-11-arm jobs SERVED image 20260823.149 (clean rollout, no mixed pool) — confirms the prerelease flag flipped to false around 2026-08-27/28, roughly 3.9 days after publication (2026-08-24), consistent with the 3.3-5 day rollout window observed previously.
* Per-suite arm results: startupShutdown FAIL, installer FAIL, chrome_annotations FAIL, chrome_language FAIL, chrome_link FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, chrome_roleDescription FAIL, chrome_table FAIL, l10n PASS
* Assessme<https://github.com/LeonarddeR/nvda/actions/runs/30647864308>5>heft signature on the new image: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA" (e.g. startupShutdown job, 2026-08-28T11:53:05Z)
*

*# 2026-08-15 13:11 — windows-11-arm 20260809.134 (manual override of rollout age guard)

* Previously tested image: 20260727.122 / 20260804.129 (2026-08-10 pool was MIXED: 7 suites on 20260727.122, 3 on 20260804.129)

*<https://github.com/LeonarddeR/nvda/actions/runs/30084982840>>8 UTC (3.3 days) — below the 4-day guard; run requested explicitly by the user

* Branch update: merged leonard/try-testOnArm (prek auto-fix, kept clean log); merged origin/master (advanced)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/31881422116>
* Result: <https://github.com/LeonarddeR/nvda/actions/runs/30566465513>
* NOTE: al<https://github.com/LeonarddeR/nvda/actions/runs/31085283637>in ~3.3 days, faster than the assumed 4-5 days. The 4-day age guard was too conservative here; this was a real test on the new image.

*<https://github.com/LeonarddeR/nvda/actions/runs/29953208083>>(7 suites on 20260727.122, 3 on 20260804.129). Sampling a single arm job to determine "last tested image" is unreliable during rollout — sample all arm jobs.

* Per-suite arm results: startupShutdown FAIL, installer FAIL, chrome_annotations FAIL, chrome_language FAIL, chrome_link FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, chrome_roleDescription FAIL, chrome_table FAIL
* Assessment: #14069 and #14264 STILL APPLY — both OPEN; same focus-theft signature on the new image: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA"
<https://github.com/LeonarddeR/nvda/actions/runs/29953208083>>
*
*

*# 2026-08-10 08:51 — windows-11-arm 20260804.129

* Previous<https://github.com/LeonarddeR/nvda/actions/runs/30517046822>

* Branch update: merged origin/master (advanced); merged leonard/try-testOnArm (prek auto-fix, kept clean log)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/30647864308>5>
* Result: failure (all 10 windows-11-arm suites failed)
* NOTE: runners SERVED image 20260804.129 — the new image HAS now rolled out (previous 2026-08-06 run still got 20260727.122). This is the first real test on 20260804.129.

* Per-suite arm results: startupShutdown FAIL, installer FAIL, chrome_annotations FAIL, chrome_language FAIL, chrome_link FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, chrome_roleDescription FAIL, chrome_table FAIL
* Assessment: #14069 and #14264 STILL APPLY — both OPEN; same focus-theft signature on the new image: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA"

*

*<https://github.com/LeonarddeR/nvda/actions/runs/30084982840>>
*# 2026-08-06 10:31 — windows-11-arm 20260804.129

* Previously tested image: 20260727.122
* Branch u<https://github.com/LeonarddeR/nvda/actions/runs/30566465513>testOnArm (prek auto-fix, kept clean log)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/31085283637>

*<https://github.com/LeonarddeR/nvda/actions/runs/29953208083>>

* NOTE: runners STILL served image 20260727.122 — release 20260804.129 (published 2026-08-04) had not rolled out to the hosted win11-arm64 pool as of 2026-08-06. Effectively another re-test on the previous image.
* Per-suite arm results: startupShutdown FAIL, installer FAIL, chrome_annotations FAIL, chrome_language FAIL, chrome_link FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, chrome_roleDescription FAIL, chrome_table FAIL
*<https://github.com/LeonarddeR/nvda/actions/runs/29953208083>>
* Assessment: #14069 and #14264 STILL APPLY — both OPEN; same focus-theft signature: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA"
*

*# 2026-07-31 18:37 — windows-11-arm 20260727.122 (retry 2 — rollout lag)

* Previous<https://github.com/LeonarddeR/nvda/actions/runs/30517046822>60727.122 still got the old image; retrying again)

* Branch update: merged origin/master (advanced); merged leonard/try-testOnArm (prek auto-fix, kept clean log)

* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/30647864308>
* Result: failure (all 10 windows-11-arm suites failed)
* NOTE: ru<https://github.com/LeonarddeR/nvda/actions/runs/29764022234>out; this is the first real test on it (both 2026-07-30 runs got 20260719.114 due to rollout lag).
*
* Per-suite arm results: startupShutdown FAIL, installer FAIL, chrome_annotations FAIL, chrome_language FAIL, chrome_link FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, chrome_roleDescription FAIL, chrome_table FAIL
* Assessment: #14069 and #14264 STILL APPLY — both OPEN; same focus-theft signature on the new image: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA"
*

*# 2026-07<https://github.com/LeonarddeR/nvda/actions/runs/30084982840>g)

* Previously tested image: 20260719.114 (runs on 2026-07-30 morning for 20260727.122 still got the old image; retrying now that rollout may have completed)
* Branch update: no origin/master change; merged leonard/try-testOnArm (prek auto-fix), kept full log
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/30566465513>
* Result: failure (all 10 windows-11-arm suites failed)

* NOTE: runners STILL served image 20260719.114 — release 20260727.122 (published 2026-07-27) had not rolled out to the hosted win11-arm64 pool as of 2026-07-30 evening. Effectively another re-test on the previous image.
* Per-suite arm results: startupShutdown FAIL, installer FAIL, chrome_annotations FAIL, chrome_language FAIL, chrome_link FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, chrome_roleDescription FAIL, chrome_table FAIL
* Assessment: #14069 and #14264 STILL APPLY — both OPEN; same focus-theft signature: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA"

*<https://github.com/LeonarddeR/nvda/actions/runs/29953208083>>
*# 2026-07-30 07:35 — windows-11-arm 20260727.122

* Previously tested image: 20260719.114
* Branch update: merged leonard/try-testOnArm (prek auto-fix, kept full log) and origin/master (advanced)
* CI run: <https://github.com/LeonarddeR/nvda/actions/runs/30517046822>

* Result: failure (all 10 windows-11-arm suites failed)
* NOTE: runners served image 20260719.114 — release 20260727.122 (published 2026-07-27) had NOT rolled out to the hosted win11-arm64 pool at run time. Effectively a re-test on the previous image.
* Per-suite arm results: startupShutdown FAIL, installer FAIL, chrome_annotations FAIL, chrome_language FAIL, chrome_link FAIL, chrome_list FAIL, chrome_misc FAIL, chrome_misc_aria FAIL, chrome_roleDescription FAIL, chrome_table FAIL
* Assessme<https://github.com/LeonarddeR/nvda/actions/runs/29764022234>heft signature: "Timed out waiting Welcome to NVDA to focus" / "Specific speech did not occur before timeout: Welcome to NVDA"
*

*# 2026-07-24 12:05 — windows-11-arm 20260719.114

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
* Result: failure (6 arm suites failed, 4 cancelled by fail-fast)
* NOTE: runners AGAIN served image 20260714.109 — release 20260719.114 (published 2026-07-19) still not rolled out to the hosted win11-arm64 pool as of 2026-07-22.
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
