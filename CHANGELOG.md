# Changelog

## 0.3.5, 2026-12-02

- The brief parser and the loop record's shared rules come from landing-engine (github.com/darrencard/landing-engine, 0.1.0 at 919e574), copied unchanged into `scripts/landing_engine/` by its `tools/sync.py` and pinned by sha256 in `VENDORED.json`. `scripts/vendor/landing_brief.py` and the record code in `loop.py` (schema, size limit, hash, figure, write) are deleted. `loop.py` keeps this skill's own parts: refusing a missing record or one with no brief, the printed status, and what it reads. Step 3 of the one-engine plan.
- The `postmortem` key is written by the engine's record writer, which also refuses a record whose `bet` does not match its file name. `--record` must be `landing/<bet>.json`, as documented; a record outside a `landing/` folder is refused (it already resolved its brief from the folder above `landing/`).
- What it reads now passes through the engine's read order as well as its own list. No output change: the committed Acme sample rebuilds with only the version stamp changed. Tests: the engine matches its pin, the old parser copy is gone, a record outside `landing/` is refused.

## 0.3.4, 2026-11-27

- 12px floor: every label on the page (the header, the next step, who decides and who owns it, status lines, section labels, the figures table, owner names and due dates) renders at 12px or more. The page raises any smaller size in the vendored template and svgkit to 12px as it inlines them (was 11px), 11.5px text included; the vendored files are unchanged. A test checks no font size under 12px in the page CSS.
- Dates never break: every ISO date in the page's text (headings, intro, figure lines) is held on one line with `white-space: nowrap`, so a narrow screen never splits one at a hyphen. A test checks every date on the sample.
- Plain words: the README defines a bet once, under its opening line ("A bet is a project you expect to move a number; its bar is the target its landing brief sets."), and SKILL.md tells Claude to use the user's word, project or bet, while the record key stays `bet`. A test checks no other README or SKILL.md prose says bet or bar.

## 0.3.3, 2026-11-27

- Full column: the heading, the intro, the next step, section text and captions run the full width of the content column, the same width as the scorecard frame (the site's rule since 2026-11-25). The page's own CSS drops its caps on text (the heading's 22ch, the summary's 76ch and the folds' 80ch) and overrides the vendored template's 62ch intro and svgkit's 76ch caption after their rules, so neither hash-pinned file changes. The heading balances its lines; text breaks with `text-wrap: pretty`. A test checks the page CSS caps no text and the sample carries the override.

## 0.3.2, 2026-11-27

- Scorecard fix round: severity prints in plain words, major (P1, P2) or minor (P3 and up), or the source's own severity name; the source's code (P2, P3) prints only in the engineers' fold, on the page and in the Markdown twin. Every fix owner is in Quoting squad, so the team prints once in the frame head and each row prints the role only ("Lead", "Tech lead"), with no wrap. A fix row has no picture, so its name takes the picture column too. The figure column prints in one case, numerals and capitals ("72 MINUTES"), as /update. Tests for each.
- The picture is scorecard rows in the grammar of the outcome scorecard on dacard.ai/update (svgkit 1.2.0, landing-loop 78784ef): one row per incident, named by what happened, with one ink bar for its time to fix scaled to the longest in the frame (no plan bar and no hatching, as there is no plan for time to fix), the time and the severity; then one row per fix with its due date and its one owner in brass. Geist Mono 12px for labels and figures, Geist 14px for names, no text inside a picture, no box inside the frame. The timeline, its panel and the boxed chips are gone; words print as text.
- Cited check words in their skill's words, the engineers' fold included: eval-kit's "not confirmed: too close to call", did-it-land's "inside normal ups and downs".
- README and SKILL.md in plain words: project, target, the project file, the landing brief defined as a one-page plan. Keys, file names and flags are unchanged. SKILL.md uses the user's own word if they say bet.
- Tests from the rollout recipe: no text inside an SVG, no scaled SVG, labels 12px and names 14px, no box inside the frame, no legacy svgkit primitive (rendered with DeprecationWarning as an error), one frame with one row per incident and fix, the aria-label is the verdict, and the cited check words.

## 0.3.1, 2026-11-27

- The HTML page follows the Landing Loop sample anatomy: the shared header (mark, DACARD, skill, date, version, blue Illustrative tag), the verdict as the heading ("Quote drafting had two incidents since 2026-09-07. All four fixes have one owner and a due date."), the project's status from did-it-land, the signature picture, one next step (the fix review) with the brief's decider in brass and its date, then what changed and who fixes it in two columns, and the incidents, what went well and the earlier steps in two more. Evidence with its sources, the written parts as written, the check line and the record key fold under "For your engineers".
- The signature picture: one timeline from the window opening through each incident (with its time to fix) and the review to each fix's due date, each fix's owner in a brass chip and the fix review as a brass person mark. A 640 wide variant for desktop and a 340 wide one for phones; the aria-label states the answer. Drawn with svgkit, vendored byte-identical from landing-loop and pinned in `VENDORED.json` under `landing-loop`.
- Public copy in plain words, on the page and in the Markdown twin, which `render_html.markdown` now writes: after-action review, project, target, landing brief (defined at first use), time to fix, AI usage per task, the large model, quality test. The record keeps the written parts as written.
- The Illustrative tag is the family's blue, not the template's grey.
- Design fix round 2: no text below 11px at any width (the page raises the vendored template's and svgkit's smaller sizes as it inlines them; the files on disk are unchanged); the header prints the plain name, Postmortem, and the code name moves to the engineers' fold; public copy drops record, bet, the bar, PRD, ARR and tokens; each incident is labelled by what happened (`incident_labels` in review.json: "Drafts timed out", "Price sync lagged"), its number in the fold. Incident labels are placed so they never cross another label, a stem or the review line; on a phone the review and fix review labels sit under the axis.
- Tests: the picture draws only printed figures, green appears only beside the word landed, the aria-label states the answer, public copy uses the plain words, and the vendored svgkit matches its pin.
- On phones up to 440px the picture's panel gives it its full 340px, so its 11px labels render at 11px at 390 and 375 wide.

## 0.3.0, 2026-11-26

- Step 04 of the Landing Loop. `scripts/review.py` reads a bet's landing brief, its incidents and its `landing/<bet>.json` record up to `landed` (portfolio, spec, cost, evals, landed), and writes only the `postmortem` key. Every other key is kept byte for byte.
- Check words: what changed, each with the figure or incident it rests on, and who owns each fix, with one owner and a due date. The bet's status is printed from `landed.status` and never computed; a status word in the prose is refused.
- Works for a landed bet (learning review), a stalled one (stall review), one on watch, and one did-it-land has not read yet.
- Live data first: the Leader Report's PagerDuty and incident.io collectors, vendored unchanged at a pinned commit (`VENDORED.json`). CSV is the fallback, checked by the Leader Report's own `collect.py`.
- The brief is parsed by `landing_brief.py`, vendored byte-identical, and its own completeness check refuses an incomplete brief.
- One self-contained HTML page in the Leader Report style, with a Markdown twin and the fixes as CSV.
- Sample: `examples/acme/postmortem.html` for Acme's quote drafting, rebuilt byte for byte by `python3 examples/acme/sample.py`.
- Version 0.3.0 matches the other Landing Loop skills; there was no 0.2.0.
- Every entry script stops on Python older than 3.11 before it reads or writes anything. The sample builds in a scratch folder and moves its outputs into place only on success, and `review.py` renders every output before it writes the record, so a failed run never strips the `postmortem` key.
- Acme people in both samples are the Quoting squad's org-chart roles only; no on-call or other-squad owner.
- Text selection and keyboard focus print in ink, not the template's green, which is kept for landed.

## 0.1.0, 2026-11-26

- First version: a blameless incident postmortem from PagerDuty or incident.io, Slack, the deploy log and Sentry, with every time computed in code and one owner per action item.
