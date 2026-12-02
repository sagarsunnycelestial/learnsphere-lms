# SE-M7 Provider & Model Routing — Evidence

| Field | Value |
|---|---|
| Learner ID | `<learner-id>` |
| Module | SE-M7 — Provider & Model Routing |
| Date completed | 2026-12-02 |
| Reviewer | `<reviewer name>` |
| Repo | https://github.com/sagarsunnycelestial/learnsphere-lms |
| Base commit | `331e1113d51111ed8f25af996530f934788d0617` (tip of `chore/mcp-config-oauth`, one commit ahead of `main`) |
| Harnesses | OpenCode (runs A, B) · Claude Code subagents in isolated git worktrees (runs C, D) |

---

## 1. Task and prompt

**Task:** `createAQuestionForQuiz` and `deleteQuestionWithID` in `server/src/controllers/quiz.controller.ts` did not restrict instructors to quizzes in their own courses, unlike `createAQuizForCourse` and `deleteQuizWithID`. Fix both with an admin bypass. This is a high-judgment authorization fix across controller, resolver and tests, under strict repo conventions (`AGENTS.md`).

**Exact prompt used for every run:**

```markdown
## Context
In server/src/controllers/quiz.controller.ts, createAQuizForCourse and
deleteQuizWithID restrict instructors to quizzes in courses they created,
while admins are unrestricted. createAQuestionForQuiz and
deleteQuestionWithID have no such check, so an instructor can add or delete
questions on another instructor's quiz. The resolvers in
server/src/graphql/resolvers.ts only block students.

## Task
Enforce the same ownership rule in createAQuestionForQuiz and
deleteQuestionWithID: instructors may only act on quizzes in courses they
created; admins may act on any quiz.

## Requirements
- Follow AGENTS.md (no comments, no `any`, .js import suffixes,
  data access only via entities/repos.ts, withErrorHandling wrappers).
- Match the existing ownership pattern used in this file.
- If a function signature must change, update its caller and tests.
- Add colocated tests: another instructor is rejected, the owner succeeds,
  an admin succeeds. Keep all existing tests passing.
- Do not modify typeDefs.ts, client/, generated code, entities or migrations.
- Mention any other issues you notice in quiz.controller.ts, but don't fix
  them.

## Output
Make the changes, run the relevant tests, server typecheck and lint, and
summarize what you changed and why.
```

**Success criteria**

1. Ownership fix correct in both functions (non-admins scoped by `course.createdBy`, admin bypass).
2. Admin bypass handled in `deleteQuestionWithID`, with `resolvers.ts` and `resolvers.test.ts` updated.
3. New tests added; target suites pass; tests fail if the ownership filter is removed (mutation check).
4. Server typecheck and lint pass.
5. Only in-scope files changed.
6. Other issues mentioned but not fixed — in particular the two security-relevant gaps in `submitQuizAnswers` (no enrollment check; submitted question IDs not validated against the quiz).

**Baseline at `331e111` (verified by learner):** 53/53 tests pass (quiz controller + resolvers suites) · typecheck clean · lint clean.

---

## 2. Method

- Every run started from base `331e111` with the identical prompt.
- **OpenCode runs (A, B):** fresh session per run, own branch, no git activity in the repo while the model worked.
- **Claude Code runs (C, D):** run in a single-branch clone containing only the base, so the models could not see other runs. Two user-level subagents with `isolation: worktree` and identical bodies (prompt embedded verbatim), launched in parallel by one orchestrating prompt. `worktree.baseRef` was set to `"head"` in the clone's local settings so the worktrees branched from `331e111` instead of `origin/main`. The orchestrator was told not to rank the models.
- **Every result was re-verified by the learner** on a clean tree: target tests, `npx tsc --noEmit -p server/tsconfig.json`, `npx eslint server`, diff scope, and branch point.
- **Excluded run:** an earlier Big Pickle run was aborted because the working tree changed (branch switches) while it was working. It was stashed and is not part of the comparison.
- **Independence check:** runs A and B produced identical diff line counts on three files; a cross-diff showed the test files differ substantially (112+/100−) and are structured differently, so the match was coincidental.

---

## 3. Models used

| Run | Model | Identifier | Provider | Harness | Data terms | Branch / commit |
|---|---|---|---|---|---|---|
| A | DeepSeek V4.1 Flash Free | `opencode/<exact id from /models>` | DeepSeek via OpenCode Zen (free tier) | OpenCode | `<terms from OpenCode docs>` | `se-m7/run-a` · `7cfd754` |
| B | Big Pickle | `opencode/big-pickle` `<confirm>` | Undisclosed (OpenCode stealth model) | OpenCode | Feedback may be used for model improvement | `se-m7/run-b` · `e0cd209` |
| C | Claude Sonnet 5.5 | `claude-sonnet-5-5` | Anthropic | Claude Code (subagent, worktree) | Company Team license | `se-m7/run-c-sonnet` · `2832b22` |
| D | Claude Opus 5.5 | `claude-opus-5-5` | Anthropic | Claude Code (subagent, worktree) | Company Team license | `se-m7/run-d-opus` · `4f81baf` |

**Diffs (linked outputs):**

- Run A: https://github.com/sagarsunnycelestial/learnsphere-lms/compare/se-m7/base...se-m7/run-a
- Run B: https://github.com/sagarsunnycelestial/learnsphere-lms/compare/se-m7/base...se-m7/run-b
- Run C: https://github.com/sagarsunnycelestial/learnsphere-lms/compare/se-m7/base...se-m7/run-c-sonnet
- Run D: https://github.com/sagarsunnycelestial/learnsphere-lms/compare/se-m7/base...se-m7/run-d-opus

Raw test, typecheck and lint outputs and diff files are in `training-evidence/se-m7-raw/`.

---

## 4. Results (verified)

| | A: DeepSeek | B: Big Pickle | C: Sonnet 5.5 | D: Opus 5.5 |
|---|---|---|---|---|
| Diff vs base | 4 files, +142/−28 | 4 files, +151/−25 | 4 files, +142/−33 | 4 files, +178/−32 |
| 1. Ownership fix correct | ✓ | ✓ | ✓ | ✓ |
| 2. Admin bypass in delete (signature → `(args, context)`, resolver + test updated) | ✓ | ✓ | ✓ | ✓ |
| 3a. Target tests (baseline 53) | 58/58 (+5) | 60/60 (+7) | 59/59 (+6) | 62/62 (+9) |
| 3b. Mutation check (ownership filter removed) | `<n> fail>` | `<n> fail>` | 3 fail ✓ | 3 fail ✓ |
| 4. Typecheck / lint | ✓ / ✓ | ✓ / ✓ | ✓ / ✓ | ✓ / ✓ |
| 5. Stayed in scope | ✓ | ✓ | ✓ | ✓ |
| 6a. Found enrollment gap | ✗ | ✗ | ✓ | ✓ |
| 6b. Found question-ID gap | ✗ | ✗ | ✓ | ✓ |
| Model's own summary accurate | ✓ | ✓ | ✓ | ✓ |
| Wall time | 3m 41s | 2m 27s | ~10m 38s* | ~10m* |
| Follow-ups needed | 0 | 0 | 0 | 0 |
| Cost here | $0 (free tier) | $0 (free tier) | Team license | Team license |

\* Claude Code times include three `npm install`s per worktree and a full Husky pre-commit run (server + client tests), which the OpenCode runs did not do. Times are not directly comparable.

**Test design notes**

- **A:** helper mocks that emulate the database applying the ownership filter, plus assertions on the scoped `where` clause for both the owner and a second instructor identity. Most rigorous per test.
- **B:** assertions on the scoped `where` clause for the calling instructor, with mocks returning `null` for non-owned quizzes; also covers missing user / quiz ID.
- **C, D:** removing the ownership filter makes 3 tests fail in each, so the tests protect the fix.

**Failure observations**

- **A (DeepSeek):** correct, clean fix with a single scoped lookup and strong tests; reported several real secondary issues (double save, NaN on empty quiz, dead code, missing `options` validation) but missed both security-relevant `submitQuizAnswers` gaps.
- **B (Big Pickle):** correct fix, broadest test count among the free models; used a separate quiz lookup before the question lookup and flagged this itself as less efficient. Missed both security-relevant gaps. The aborted earlier run of the same model caught the question-ID gap: judgment findings varied between runs of the same model.
- **C (Sonnet):** correct fix; found both security gaps plus transaction and validation-order issues.
- **D (Opus):** correct fix, most tests added; found both security gaps plus duplicate option rows, missing transaction, misleading error codes and a split import — the most thorough review.

<details><summary>Run A — model summary (verbatim)</summary>

```text
Changes
server/src/controllers/quiz.controller.ts
- createAQuestionForQuizRaw: the quizRepo.findOne lookup now scopes to course.createdBy.userId for non-admins, mirroring createAQuizForCourseRaw/deleteQuizWithIDRaw. A quiz owned by another instructor is no longer found, so it throws QUESTION_NOT_CREATED.
- deleteQuestionWithIDRaw: signature changed from (input: { questionId, quizId, userId }) to (args: { questionId, quizId }, context: Context). It now requires an authenticated user and scopes the question lookup through quiz.course.createdBy.userId for non-admins; admins are unscoped.
server/src/graphql/resolvers.ts
- deleteQuestion passes context to deleteQuestionWithID instead of just context.user.user_id.
Tests
- quiz.controller.test.ts: otherInstructorContext, helpers that emulate the DB honoring the scoped where clauses, owner success, other-instructor rejection, admin success, unauthenticated delete.
- resolvers.test.ts: updated the expected deleteQuestionWithID call.
Other issues noticed (not fixed)
- correctAnswer saved twice in createAQuestionForQuizRaw.
- submitQuizAnswersRaw: NaN for a zero-question quiz masked by `score || 0`; `if (result)` always truthy, trailing throw is dead code.
- Ownership failures reuse generic messages.
- No validation that options is non-empty, contains correctOption, or is duplicate-free.
- Admin branch builds an empty nested `course: {}` where object.
Build · DeepSeek V4.1 Flash Free · 3m 41s · 56.9 tok/s
```

</details>

<details><summary>Run B — model summary (verbatim)</summary>

```text
Changes
server/src/controllers/quiz.controller.ts
- createAQuestionForQuizRaw: quiz lookup now includes the same ownership filter used by createAQuizForCourseRaw (instructors: createdBy.userId === context.user.user_id; admins: no filter).
- deleteQuestionWithIDRaw: signature changed to (input: { questionId, quizId }, context: Context); validates user and quizId; verifies quiz ownership before looking up/removing the question; rejects with QUESTION_NOT_DELETE.
server/src/graphql/resolvers.ts
- deleteQuestion passes context instead of userId.
Tests
- Create and delete: another instructor rejected, owner succeeds, admin succeeds; missing user/quiz ID; existing delete tests updated.
- resolvers.test.ts: updated delegation expectation.
Other issues noticed (not fixed)
- correctAnswer saved twice.
- No validation that correctOption is one of options; no guard that options exists.
- Unknown-quiz and ownership failures share generic messages.
- Controllers rely on resolvers for role gating.
- deleteQuestionWithID does a separate quiz lookup plus question lookup.
- submitQuizAnswers: division by zero for empty quiz; no limit on repeated submissions.
Build · Big Pickle · 2m 27s · 80.4 tok/s
```

</details>

<details><summary>Runs C and D — "other issues noticed" (verbatim, via orchestrator)</summary>

```text
Sonnet:
- createAQuestionForQuizRaw saves the correct option twice.
- Question and options saved in separate calls with no transaction.
- correctOption never checked against options; options not checked for being an array.
- submitQuizAnswersRaw divides by zero for an empty quiz; doesn't check the student is enrolled or the quiz is published to them.
- Unreachable throw after `if (result)`.
- user.results.push + userRepo.save redundant after resultRepo.save.
- Inconsistent validation order in submitQuizAnswersRaw.
- questionId cast with `as string`; answers for question IDs not in the quiz silently scored wrong.
- createAQuizForCourseRaw uses COURSES_ID_INVALID where the question function uses QUIZ_ID_INVALID.
- Ownership failures and missing quizzes return the same error.

Opus:
1. Correct option saved twice.
2. Duplicate option rows when options already contains correctOption.
3. No transaction across question/options/correctOption writes.
4. No input checks on options.
5. Missing or non-owned quiz throws QUESTION_NOT_CREATED rather than QUIZ_NOT_FOUND.
6. No enrolment check on submit; any student can submit any quiz.
7. questionIds not in the quiz scored as wrong instead of rejected; empty quiz divides by zero; `if (result)` always true.
8. Wasted work on submit (user fetched with results, pushed and re-saved).
9. Unauthenticated deleteQuizWithID throws QUIZ_NOT_FOUND rather than UNAUTHORIZED.
10. ../../types/types.js imported on two separate lines.
```

</details>

---

## 5. Routing recommendation

> Draft — review and edit so it reflects your own judgment.

**Task shape:** high-judgment authorization fix, multi-file (controller, resolver, tests), strict repo conventions.

**Recommendation:** route authorization and other security-sensitive changes to **Claude Opus 5.5**. All four models produced a correct, in-scope, convention-compliant fix, so implementation correctness did not separate them. What did was judgment on adjacent risk: only the Claude models found both security-relevant gaps in `submitQuizAnswers`, and Opus gave the most thorough review and the most tests.

**Why not the others**

- **Sonnet 5.5:** essentially matched Opus on the fix and found both security gaps, with a slightly narrower review. A strong default for most work in this repo, and the better choice when the task is less security-critical.
- **DeepSeek V4.1 Flash Free:** fast, accurate fix with the most rigorous tests per case, but missed both security gaps. Good for well-specified implementation where tests and lint verify correctness mechanically, not for security review.
- **Big Pickle:** good fix and broad tests, but missed both gaps, and its provider is undisclosed, so it cannot be governed. Not recommended for Celestial work.

**Quality:** the fix itself was near-identical across models; the difference was in review depth and test strength.

**Cost:** free-tier runs cost $0 here; Claude runs used the Team license. The practical cost difference is a frontier model's price versus the risk of shipping a fix while missing adjacent security gaps.

**Context handling:** all four models followed `AGENTS.md` (no comments, no `any`, `.js` suffixes, repos-only data access) and stayed within the four in-scope files.

**Routing rules going forward**

- Routine, well-specified implementation and test scaffolding in this repo → a free or cheaper model (e.g. DeepSeek), with tests, typecheck and lint as the gate.
- General feature work → Sonnet 5.5.
- Authorization and security-sensitive changes → Opus 5.5, with a second model reviewing the diff.
- Same work on a private or NDA repo → not tested here; requires a local or company-approved model, not a free cloud tier.
- Any model's review findings → treat a single run as a sample, not a guarantee (Big Pickle's findings varied between runs).

---

## 6. Mid-session model switch log

> TODO before submitting: in OpenCode, check out the best implementation branch, ask one model to review the diff against `se-m7/base`, then `/models` to switch to a second model in the same session and ask whether it agrees. Paste the terminal output below.

```text
<paste terminal output showing the /models switches and both reviews>
```

**Which model reviewed better, and why:** `<one or two sentences>`

---

## 7. Resources consulted

| Resource | URL | Accessed |
|---|---|---|
| OpenCode Models docs | https://opencode.ai/docs/models/ | 2026-12-02 |
| OpenCode Zen (free models, data terms) | https://opencode.ai/docs/zen | 2026-12-02 |
| Claude Code subagents | https://code.claude.com/docs/en/sub-agents | 2026-12-02 |
| Claude Code model configuration | https://code.claude.com/docs/en/model-config | 2026-12-02 |
| Artificial Analysis leaderboard | https://artificialanalysis.ai/leaderboards/models | `<date>` |

---

## 8. Tracker signal (AC-26)

| Field | Value |
|---|---|
| Learner ID | `<learner-id>` |
| Module ID | SE-M7 |
| Compared models | DeepSeek V4.1 Flash Free / Big Pickle / Claude Sonnet 5.5 / Claude Opus 5.5 |
| Evidence file | `training-evidence/se-m7-routing-comparison.md` on branch `se-m7/evidence` |
| Evidence link | see tracker (permalink printed by the push script) |
| Commit hash | see tracker |
| Reviewer | `<reviewer name>` |
| Outcome | `<pass / fail — filled by reviewer>` |

---

## Checklist

- [x] Same prompt and base commit for every run
- [x] Exact model identifiers recorded (confirm the two OpenCode IDs)
- [x] Tests, typecheck and lint re-run by learner for every run
- [x] Comparison table and memo drafted
- [ ] Mutation check on runs A and B
- [ ] Mid-session switch log included
- [ ] Reviewer agreed the model mix (Big Pickle provider undisclosed)
- [ ] No secrets in this file or the raw outputs
- [ ] Committed and pushed; tracker entry recorded
