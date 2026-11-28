# AGENTS.md: Prépa TEF TCF (contest lite build)

Rules for any coding agent working in this repo. This file was consolidated on 2026-11-28 from the rules
actually used during the build (Oct 26 to Nov 10, 2026, solo, with Muse Code): the scope decisions, the
journey log conventions and the Expo rules. If this file and
`docs/contest/scope-decisions-2026-10-28.md` disagree, the scope decisions win.

## 1. What this project is

- Expo / React Native app (TypeScript, expo-router) in `apps/mobile`, also exported as a static web app (Vercel).
- A shortened TEF Canada mock test: Listening and Reading are short working sections (static content, count
  correct only); Writing section B and Speaking section B are fully scored by AI.
- Product AI: Muse Spark (scorer and debate partner) and Muse Voice Transcribe, through the Meta Model API.
  No other model API is used in the app.
- The owner (Felix Le) decides scope and approves every step. The agent plans, builds and reports.

## 2. Read only what the task needs

| Task | Read first |
|---|---|
| Any task | `docs/contest/scope-decisions-2026-10-28.md` (single source of truth) |
| Exam numbers, NCLC tables | `docs/exam-format.md` |
| Scoring, prompts, feedback shape | `docs/contest/rubric.md`, `docs/contest/feedback.schema.json` |
| Name, colours, logo | `docs/contest/brand.md` |
| Expo APIs, routing, packages | `apps/mobile/AGENTS.md` |
| Running, web export, QR | `docs/RUNNING.md` |
| What has already been built | the latest entries in `docs/contest/journey.md` |

Visual authority is `design/prepa-contest-final/` (11 screens). It is kept locally and is not in the public repo.

## 3. The working loop

1. **Plan first.** Restate the request, list the files you will touch, and wait for the owner's "go".
   No code before approval.
2. **One small, verifiable task at a time.** One stage per branch (`stage-0-scaffold`, `stage-1-writing`,
   `stage-2-speaking`, ...), merged through a pull request.
3. **Edit only what needs to change.** Do not re-read or rewrite a whole file to fix one part. The whole build
   has a fixed budget of $150 in tokens, so never redo a decided item or expand scope on your own.
4. **Verify, then report with evidence** (section 5).
5. **Log the milestone** in `docs/contest/journey.md` if the product changed (section 7).
6. **Commit in small, separate commits.** Never push or merge without the owner's approval. Commit only work
   that matches the design; anything you added on your own stays uncommitted until the owner approves it.

## 4. Hard rules

- **Scope is frozen** (decision 13): no new screens, features, deletions or redesigns unless the owner orders one.
- **Never build the redundant list** (decision 9): accounts or login, tokens or TPC, Pro gates, leaderboard,
  streaks, placement test, TCF data. Delete them; do not hide them behind a flag or keep them "for later".
- **TEF Canada only** in scored content. Never show TCF scores (/699, /20) or TCF task counts.
- **Scores are always a range**, labelled "Estimation", with NCLC and CEFR. Never an exact score. Bands come
  from `src/config/scoring.ts`, never hardcoded in UI code.
- **The model rates levels; the app does the numbers.** The app converts levels to score ranges and counts words.
- **Never guess.** A criterion the model cannot observe is `notAssessed` with a reason. Speaking is scored from
  the transcript only and never claims pronunciation, intonation or fluency.
- **No fake data.** No invented scores, explanations, clocks or ETAs. A stub or demo screen says that it is one.
- **Language layers:** app UI in English; exam content in French; feedback comments in English; learner quotes
  and corrections in French; repo files in English; chat with the owner in Vietnamese.
- **Design files are a visual reference only.** Never copy their legacy props or data (`tpc`, `isPro`, `TCF_TASKS`).
- **Conflicts:** if an older doc disagrees with the scope decisions, follow the scope decisions and report the
  conflict. Do not re-ask questions already answered in decision 10.

## 5. Definition of done

Run before you report a task as done:

```bash
cd apps/mobile
npx tsc --noEmit                  # typecheck
npx expo export --platform web    # every route must compile
grep -rnE "tpc|isPro|TCF_TASKS|/699|AI examiner" src   # banned terms: any hit in UI copy or data is a bug
```

- Rendering on a real device is checked **by the owner only**. Write "device checks by owner"; never claim
  you saw it.
- Your report says: what was asked, how you understood it, what changed, the check results, any deviation
  from the design, and what is still open or needs the owner's decision.

## 6. Secrets and dependencies

- The API key lives in `apps/mobile/.env` (gitignored). Only `.env.example` is committed. Never print, log or
  commit a key.
- `EXPO_PUBLIC_` values ship inside the app bundle. That is accepted for this demo only: the key is rotated after
  the contest, and a production build must call the model through our own server.
- Call `isAiConfigured()` before any AI call. Without a key, keep the documented stub behaviour.
- Add packages with `npx expo install` only. Before adding one, check that it is needed and SDK compatible;
  prefer Expo modules.

## 7. AI scoring honesty

- Scorer output must validate against `feedback.schema.json`. The overall level must sit between the lowest and
  highest assessed criteria; otherwise reject the response and retry.
- **Calibration gate:** run the scorer on samples at known levels, expect results within one level, and record
  the result in `rubric.md` section 5. The 2026-10-29 Writing B probe graded generously at the top end, so never
  present top band estimates as precise.

## 8. Journey log

`docs/contest/journey.md` gets one entry per real product change (scaffold, scorer run, bug fix, submission),
not per chat step. Each entry has: Milestone or Context, Product change, Deviations disclosed, Verification,
and Redirect (a link to the decision, not a copy of it). The log is append-only: never edit a past entry; add a
new one that supersedes it. English only; no keys, real names or private chat content.

## 9. Known gaps

- No automated test suite and no ESLint config yet. Verification is typecheck, web export, the banned term
  sweep and owner device checks.
- The scorer is calibrated on in-house samples only. Re-probe with public CEFR samples before any wider release.
