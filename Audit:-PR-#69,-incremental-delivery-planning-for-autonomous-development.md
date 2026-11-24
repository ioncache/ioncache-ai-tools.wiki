Pull request: [#69](https://github.com/ioncache/ioncache-ai-tools/pull/69) · Issue: [#61](https://github.com/ioncache/ioncache-ai-tools/issues/61) · Published 2026-11-24 as a historical archive

## Outcome

Implements issue #61: autonomous-development Prepare gains an incremental delivery planning guide (PR slicing, feature-flag decision, issue structure) behind the default-enabled autonomous-development-incremental-planning opt-out, read through an isolated read-only lookup, and obsolete live-trial approval wording is replaced with concrete preflight obligations. The run implemented, reviewed and committed the change; draft PR #69 was then pushed and opened by hand after the host permission classifier denied the draft worker. The run was stopped before its initial and final audit and readiness steps, so this record is a manually published historical archive rather than an in-run audit publication.

| Result | Findings | Meaning |
| --- | ---: | --- |
| Fixed | 5 | Real problems corrected in this PR and verified by a follow-up review |
| Real, not fixed here | 6 | Real problems that predate this PR; tracked separately |
| Accurate, no change needed | 22 | True observations judged not worth changing (style, negligible cost, already covered) |
| Rejected | 37 | Not a defect: claims that were wrong, duplicates, or reviewers' own "checked, fine" notes |
| **Total** | **70** | |

### How to read each finding

- **Confirmed / Rejected:** whether the adjudicator found the claim to be true.
- **Fixed / outside this PR / no change needed / not a defect:** what was done about it.
- **Impact:** low, medium or high consequence if left as is. Every unfixed finding here is low impact.
- **Category:** which review specialist raised it. **Found in:** the first review, the check of the fixes, or the second review.

## How it was reviewed

| Pass | What ran | Result |
| --- | --- | --- |
| First review | 12 category reviewers on the full change, then one adjudicator | 31 findings assessed: 5 to fix, 26 no action |
| Fix cycle | One fixer applied the 5 corrections | All 5 applied, checks passed |
| Check of the fixes | 12 category reviewers on the fixer's changes only, then one adjudicator | 19 findings assessed: none to fix |
| Second review | 12 category reviewers on the full change again, then one adjudicator | 20 findings assessed: none to fix |

**Review categories (12):** security, code complexity, comments, unit tests, documentation, design coherence, correctness, integration, privacy, performance, test coverage, and the project's autonomous-continuation rule.

**Models requested per role:**

| Stage | Roles | Model | Effort |
| --- | --- | --- | --- |
| Planning and design | Prepare phase in the launching session, before the run; plan approved by a human | claude-opus-5-5 (the session's model) | session default |
| Implementation and fixes | Implementer, fixer | claude-opus-5-5 | high |
| Review and judgment | Category reviewers, adjudicator | claude-opus-5-5 | high |
| Review coordination | Review owner (plans each review pass and records results) | claude-sonnet-5-5 | high |
| Setup and delivery | Host checks (preflight), worktree and branch setup (prepare), commit, draft PR | claude-sonnet-5-5 | medium |

- Setup and delivery roles do mechanical checks and git or GitHub operations; they make no design decisions.
- These are the models requested. Most workers could not observe which model actually ran, so actual identities are not inferred from the request.

## What was verified

| Check | Result |
| --- | --- |
| Fixes from the first review | 5 of 5 confirmed fixed by the check of the fixes |
| Plugin configuration self-check | Passed (implementer and fixer) |
| Development run and workflow self-checks | Passed (implementer) |
| Mutation tests on the new settings lookup | Removing path resolution, argument quoting or isolated mode each makes a test fail |
| Em-dash scan and release check | Passed |
| Full pytest suite after the final rebase | 731 tests passed (run by hand after the run stopped) |
| Workflow self-check and release check after the final rebase | Passed (run by hand after the run stopped) |

- Not verified by the run: the text merged while resolving conflicts in the rebase onto #70 (see Known gaps).

## Known gaps

- The run was stopped before audit-initial, audit-final and ready, so no in-run audit was published; this archive was exported with the audit helper's archive command and published by hand.
- The draft step's first attempt was denied by the host permission classifier; the branch was pushed and draft PR #69 opened by the human. The retry found the PR but exhausted its report-validation allowance on formatting errors, so its report was never accepted.
- After review, the branch was rebased onto main twice. The first rebase left the PR's own patch identical, and the recorded review base was repointed by an authorized manual edit of the private run state. The second rebase, onto #70, required resolving conflicts in README.md, docs/configuration.md, skills/autonomous-development/CONTRACT.md and RECOVERY.md; those merged texts were not reviewed by the run.
- Real pre-existing defects found during review were not fixed in this change and are tracked separately as issues #71, #72 and #73.
- Worker identities and most actual model identities were not observable; token usage, cost and durations are not captured.

## Fixed (5)

Real problems found and corrected in this PR.

#### Finding 5: Capability docs overstate cancellation and resume establishment

**Confirmed, fixed** · medium impact · Correctness, Documentation, Integration · found in: First review

**What was reported:** The new coverage wording says preflight, the handoff helper and review acceptance establish every listed native capability during execution, including cancellation (and, in docs/workflows.md, resume). Nothing in the controller or helper establishes those two.

**Why it mattered:** The three observations share trigger (reading the new coverage-limit text), incorrect behavior (attributing establishment of cancellation, and in docs/workflows.md resume and worker identities, to preflight/the handoff helper/review acceptance) and consequence (an operator or agent treats cancellation/resume as established when they may remain deferred).

**How it was fixed:** At the after snapshot, README.md:199-208, docs/workflows.md:89-99, SKILL.md:189-198 and RECOVERY.md:112-121 attribute artifact access and native permissions to preflight, fresh launch and result delivery to the handoff helper ('records'), independent review to review acceptance ('checks'), and cancellation to the launcher, which 'may remain deferred'; docs/workflows.md states no execution step establishes resume and drops worker identities; each says capabilities not yet established are reported as deferred.

**Where:** `README.md:199-205`; `docs/workflows.md:89-94`; `skills/autonomous-development/SKILL.md:190-195`; `skills/autonomous-development/RECOVERY.md:113-118`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, to be fixed. The three observations share trigger (reading the new coverage-limit text), incorrect behavior (attributing establishment of cancellation, and in docs/workflows.md resume and worker identities, to preflight/the handoff helper/review acceptance) and consequence (an operator or agent treats cancellation/resume as established when they may remain deferred). Genuine duplicate; merge kept. Verified against source: development_jobs.CAPABILITIES has no resume capability; WORKERS.md says the helper records only fresh_workers and result_delivery, review acceptance covers independent_review, and 'cancellation is the launcher's control; record its availability or defer it'; SKILL.md:174-177 (unchanged) says 'the launcher holds cancellation', which the new SKILL.md:192-195 paragraph contradicts. Issue #61 requires a precise statement of what is and is not established and forbids fabricated capability evidence, so the overclaim is a requirement nonconformance in user- and agent-facing operational text. Bounded: no enforcement change, and WORKERS.md still requires naming deferred capabilities. Correctness rated Medium, documentation and integration Low; Medium is retained because the inaccuracy defeats the specific purpose of this replacement text in four places, not because of category.

- Then: Confirmed, fixed. At the after snapshot, README.md:199-208, docs/workflows.md:89-99, SKILL.md:189-198 and RECOVERY.md:112-121 attribute artifact access and native permissions to preflight, fresh launch and result delivery to the handoff helper ('records'), independent review to review acceptance ('checks'), and cancellation to the launcher, which 'may remain deferred'; docs/workflows.md states no execution step establishes resume and drops worker identities; each says capabilities not yet established are reported as deferred. None claims that preflight, the helper or review acceptance establish cancellation or resume. This matches WORKERS.md:87-92, SKILL.md:171-175 ('the launcher holds cancellation') and the runtime: development_jobs.CAPABILITIES has no resume, observed_launch upgrades only fresh_workers and result_delivery. The integration observation of this phase verifies the correction and raises no distinct remaining issue; residual observations (F040 duplication, F041 record stays deferred, F043 resume wording) were assessed as no action. No unrelated change in the hunks.

</details>

---

#### Finding 8: Authorization reuse scope wording diverges in workflows doc

**Confirmed, fixed** · low impact · Design coherence · found in: First review

**What was reported:** The shared authorization-reuse rule is restated in five places, and docs/workflows.md states a narrower scope ('authorization covering the plan') than its owner (plan, models, bounded execution and publication).

**Why it mattered:** docs/workflows.md:92-94 says 'An explicit authorization covering the plan needs no separate trial approval or trial budget', while SKILL.md step 6 and Execute, README.md:204-205 and the issue scope reusable authorization to the plan, models, bounded execution and publication, and SKILL.md keeps 'Do not infer publication or model budgets'.

**How it was fixed:** docs/workflows.md:96-99 now reads 'Explicit authorization already given for the plan, its models, bounded execution and publication needs no separate trial approval or trial budget; see step 6 of the skill', the same scope as SKILL.md:48-50 (step 6) and equivalent to README.md:207-208 ('plan, models, limits and publication').

**Where:** `docs/workflows.md:89-94`; `skills/autonomous-development/SKILL.md:48-52`; `skills/autonomous-development/SKILL.md:196-199`; `README.md:203-205` and more

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, to be fixed. docs/workflows.md:92-94 says 'An explicit authorization covering the plan needs no separate trial approval or trial budget', while SKILL.md step 6 and Execute, README.md:204-205 and the issue scope reusable authorization to the plan, models, bounded execution and publication, and SKILL.md keeps 'Do not infer publication or model budgets'. The narrower restatement can be read as plan approval alone sufficing for launch. Impact is low because SKILL.md governs agent behavior and the controller still requires the exact identity and explicit manifest permissions, but it is a user-facing statement of the rule this change introduces and it diverges from the owner.

- Then: Confirmed, fixed. docs/workflows.md:96-99 now reads 'Explicit authorization already given for the plan, its models, bounded execution and publication needs no separate trial approval or trial budget; see step 6 of the skill', the same scope as SKILL.md:48-50 (step 6) and equivalent to README.md:207-208 ('plan, models, limits and publication'). The relative link ../skills/autonomous-development/SKILL.md resolves from docs/. Step 6 still routes choices outside the authorization to actual resolution, so no permission is broadened.

</details>

---

#### Finding 21: Planning lookup working directory module shadowing

**Confirmed, fixed** · low impact · Security · found in: First review

**What was reported:** The new incremental-planning lookup runs `python3 -B -c` without isolation, so Python modules in the working directory (normally the consuming project root during Prepare) and PYTHONPATH shadow stdlib imports of plugin_config and run as code.

**Why it mattered:** Reproduced independently: from a temp project containing tomllib.py, the verbatim documented lookup ran the planted module (printed its marker, exit 7); the same command with python3 -I -B printed 'true' and exit 0, and the explicit sys.path.insert kept the plugin import working.

**How it was fixed:** SKILL.md:84 now runs 'python3 -I -B -c'; no other copy of the lookup exists.

**Where:** `skills/autonomous-development/SKILL.md:84`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, to be fixed. Reproduced independently: from a temp project containing tomllib.py, the verbatim documented lookup ran the planted module (printed its marker, exit 7); the same command with python3 -I -B printed 'true' and exit 0, and the explicit sys.path.insert kept the plugin import working. In -c mode sys.path[0] is the cwd, unlike existing plugin entry points that run as script files. Consequences: accidental shadowing (e.g. a project's own json.py or types.py) makes the lookup fail and silently drops to baseline planning; deliberate shadowing executes repository code inside the plugin's read-only settings lookup before implementation. Severity Low because the agent later runs the consuming project's commands anyway and the lookup grants no permission, but the trigger is credible and the fix is trivial.

- Then: Confirmed, fixed. SKILL.md:84 now runs 'python3 -I -B -c'; no other copy of the lookup exists. The self-check passes (executed here: 3 lookup tests OK; reviewers report the full 37-test module OK). test_incremental_planning_lookup_quotes_spaced_paths_and_ignores_cwd_modules plants tomllib.py in the lookup's cwd and asserts exit 0 and 'true'; security, documentation, correctness and project reviewers each executed a discriminating check showing the planted module runs under the pre-fix '-B -c' form and not under '-I -B -c', and unit-tests/test-coverage mutation of the SKILL.md block confirms the test fails without -I. -I does not drop any needed import or the HOME-based host paths; the unavailable-then-baseline recovery is unchanged.

</details>

---

#### Finding 28: Planning lookup embedded project and path normalization untested

**Confirmed, fixed** · low impact · Unit tests · found in: First review

**What was reported:** The new lookup test never exercises a global embedded projects[<project>] override or a non-canonical project argument, so the lookup's documented embedded-project behavior and its Path(...).resolve() normalization are unprotected.

**Why it mattered:** SKILL.md documents that the lookup reads embedded-project settings, and the new snippet normalizes the project argument with Path(...).resolve() because synchronize matches global_config['projects'][str(project)] by exact string.

**How it was fixed:** test_incremental_planning_lookup_matches_embedded_project_through_a_symlink (lines 429-439) writes a global Claude settings file with projects keyed by the resolved project path, runs the documented lookup through a symlink and asserts (0, 'false'), then flips the override and asserts 'true'.

**Where:** `hooks/scripts/plugin_config_self_check.py:428`; `skills/autonomous-development/SKILL.md:90`; `skills/autonomous-development/SKILL.md:97`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, to be fixed. SKILL.md documents that the lookup reads embedded-project settings, and the new snippet normalizes the project argument with Path(...).resolve() because synchronize matches global_config['projects'][str(project)] by exact string. The new test never writes a projects mapping and always passes an already-resolved path, so dropping .resolve() or losing embedded-project handling would pass while a user's embedded opt-out is silently ignored. Under the test-gap policy, uncovered branches of new code are actionable by default; this is distinct from the integration candidate about hook-vs-lookup keying (that one concerns divergence between consumers, this one protection of the snippet's own documented behavior). Not a production bug today.

- Then: Confirmed, fixed. test_incremental_planning_lookup_matches_embedded_project_through_a_symlink (lines 429-439) writes a global Claude settings file with projects keyed by the resolved project path, runs the documented lookup through a symlink and asserts (0, 'false'), then flips the override and asserts 'true'. Without .resolve() the key misses and the first assertion gets 'true'; if embedded overrides stopped applying, the same assertion fails. unit-tests and test-coverage reviewers (and the fixer) observed the .resolve() mutation failing. Embedded coverage exercises the Claude global file only; other hosts share the same synchronize code path (fixer-disclosed limitation, not a gap in the done_when).

</details>

---

#### Finding 29: Planning lookup install path with spaces untested

**Confirmed, fixed** · low impact · Unit tests · found in: First review

**What was reported:** planning_lookup substitutes only space-free paths, so the documented command's argument quoting is not exercised for installed plugin or project paths containing spaces.

**Why it mattered:** planning_lookup substitutes space-free paths, so the documented command's argument quoting is not exercised.

**How it was fixed:** The spaced-path test (lines 441-452) runs the documented lookup through a symlinked 'plugin with spaces' root and a 'project with spaces' directory, asserting (0, 'false') with a project opt-out and (0, 'true') after removing it.

**Where:** `hooks/scripts/plugin_config_self_check.py:418`; `skills/autonomous-development/SKILL.md:94`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, to be fixed. planning_lookup substitutes space-free paths, so the documented command's argument quoting is not exercised. A future unquoting would pass the test but make the lookup fail or read the wrong path for spaced install/project paths, silently dropping the guide to baseline. The repository already uses a 'plugin with spaces' pattern for documented commands (codex_adapter_self_check), so the protection is established practice and distinct from existing assertions.

- Then: Confirmed, fixed. The spaced-path test (lines 441-452) runs the documented lookup through a symlinked 'plugin with spaces' root and a 'project with spaces' directory, asserting (0, 'false') with a project opt-out and (0, 'true') after removing it. Unquoting the plugin argument breaks the import (nonzero exit); unquoting the project argument reads the unconfigured sibling 'project' and prints 'true'. Both mutations were observed failing by unit-tests and test-coverage reviewers. planning_lookup's new defaulted parameters keep the existing callers unchanged; no check was weakened.

</details>

## Real problems not fixed in this PR (6)

These predate this change. They are listed here so they are not lost.

#### Finding 20: Residual review orchestration trial gate wording

**Confirmed, outside this PR** · low impact · Autonomous continuation · found in: First review
· not filed: accurate status note for review-orchestration trials, tracked by [issue #40](https://github.com/ioncache/ioncache-ai-tools/issues/40)

**What was reported:** docs/workflows.md still says 'Supervised launch-to-handback trials remain pending' and links review-orchestration-plan.md 'for the trial gate', and that plan says trials need separate approval.

**Why:** docs/workflows.md:270-272 and README.md:353 are unchanged status statements about review-code orchestration acceptance verification, and review-orchestration-plan.md's 'Trials need separate approval' concerns supervised orchestration trials.

**Where:** `docs/workflows.md:270`; `README.md:353`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, outside this PR. docs/workflows.md:270-272 and README.md:353 are unchanged status statements about review-code orchestration acceptance verification, and review-orchestration-plan.md's 'Trials need separate approval' concerns supervised orchestration trials. No skill, script, workflow or hook references review-orchestration-plan.md (grep), and the autonomous-development section now says no trial approval is needed. Not directly dependent autonomous-development execution guidance, so outside issue #61's correction scope.

</details>

---

#### Finding 52: Planning lookup embedded key resolution versus hook working directory

**Confirmed, outside this PR** · low impact · Correctness · found in: Second review
· tracked in [issue #71](https://github.com/ioncache/ioncache-ai-tools/issues/71)

**What was reported:** Rejected: the lookup resolves the project path before matching embedded `projects` overrides, while hook runtime feature_settings passes the unresolved hook cwd, so the two could differ for a symlinked project with an unresolved embedded key.

**Why:** Genuine duplicate of settled F013 (lookup-embedded-project-key-resolution): same trigger (resolved lookup argument vs hook-time feature_settings using data['cwd'] unresolved), same behavior and consequence.

**Where:** `skills/autonomous-development/SKILL.md:82-94`; `hooks/scripts/plugin_config.py:158-192`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, outside this PR. Genuine duplicate of settled F013 (lookup-embedded-project-key-resolution): same trigger (resolved lookup argument vs hook-time feature_settings using data['cwd'] unresolved), same behavior and consequence. The reviewer supplies no new evidence; plugin_config.main and review_options already resolve. Merged into F013's out_of_scope disposition.

</details>

---

#### Finding 53: Mixed version writer drops new planning opt out

**Confirmed, outside this PR** · low impact · Correctness · found in: Second review
· tracked in [issue #72](https://github.com/ioncache/ioncache-ai-tools/issues/72)

**What was reported:** Rejected: an older cached plugin copy syncing the global settings file would drop the unknown `autonomous-development-incremental-planning: false` key, silently restoring the default.

**Why:** The behavior is real: plugin_config.settings() keeps only names in the running copy's catalog and reconcile() rebuilds features from it, so an older writer drops the new key and a newer copy restores default true.

**Where:** `config/defaults.json:7`; `hooks/scripts/plugin_config.py:47-78`; `docs/configuration.md:141-145`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, outside this PR. The behavior is real: plugin_config.settings() keeps only names in the running copy's catalog and reconcile() rebuilds features from it, so an older writer drops the new key and a newer copy restores default true. It is a pre-existing, documented limitation of catalog reconciliation ('Mixed-version preservation of new settings is not supported', docs/configuration.md:145) that applies equally to keys added in #55 and #63; this change adds no new mechanism. Consequence is bounded to re-enabled planning guidance (no gate, no permission change) and is recoverable by refreshing host copies and resetting the value. Related documentation scoping is assessed separately as F056.

</details>

---

#### Finding 56: Doc mixed version writer caveat scoped to review controls

**Confirmed, no change needed** · low impact · Documentation · found in: Second review
· tracked in [issue #72](https://github.com/ioncache/ioncache-ai-tools/issues/72)

**What was reported:** The mixed-version catalog-writer warning is scoped to 'the new review controls', but the new autonomous-development-incremental-planning key has the same exposure.

**Why:** The first sentence ('Do not mix old and new catalog writers while using the new review controls') is narrower than the exposure, which covers every newly added key including this one.

**Where:** `docs/configuration.md:141-145`; `hooks/scripts/plugin_config.py:58-65`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. The first sentence ('Do not mix old and new catalog writers while using the new review controls') is narrower than the exposure, which covers every newly added key including this one. However the same paragraph states the mechanism generically ('An older cached plugin removes keys it does not recognize ... Mixed-version preservation of new settings is not supported'), so the operational instruction is not concretely misleading. The sentence is unchanged from #54 and was equally narrow for the keys added in #55 and #63. The consequence of a misread is re-enabled advisory guidance, recoverable by refreshing copies. Low materiality under the documentation policy; not a required correction for this change.

</details>

---

#### Finding 13: Lookup embedded project key resolution

**Confirmed, outside this PR** · low impact · Integration · found in: First review
· tracked in [issue #71](https://github.com/ioncache/ioncache-ai-tools/issues/71)

**What was reported:** The documented lookup keys embedded global 'projects' overrides by the resolved project path, while hook-time feature_settings uses the host-supplied cwd string unchanged.

**Why:** The lookup keys embedded overrides by the resolved project path while hook-time feature_settings uses the host cwd unchanged; this cross-consumer difference pre-exists (plugin_config main and review_options use resolved paths too) and the new lookup follows the established explicit-command precedent.

**Where:** `skills/autonomous-development/SKILL.md:83-95`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, outside this PR. The lookup keys embedded overrides by the resolved project path while hook-time feature_settings uses the host cwd unchanged; this cross-consumer difference pre-exists (plugin_config main and review_options use resolved paths too) and the new lookup follows the established explicit-command precedent. Trigger requires unusual configuration with no evidence hosts supply unresolved cwds for symlinked projects. Not introduced by this change and low value.

</details>

---

#### Finding 67: Contract cross PR edge rule documented without message assertion

**Confirmed, outside this PR** · low impact · Test coverage · found in: Second review
· tracked in [issue #73](https://github.com/ioncache/ioncache-ai-tools/issues/73)

**What was reported:** The new CONTRACT.md planning-records table restates the existing rule that cross-PR task edges need a PR edge; a grep found no self-check asserting that validation message.

**Why:** Verified more strongly than the reviewer: the only occurrence of 'Cross-PR task dependencies also require an explicit PR dependency' is scripts/development_manifest.py:221, and test_invalid_graph_scope_and_limits_are_rejected (development_run_self_check.py:4072-4085) covers limit, cycle, scope, worktree and branch mutations but no cross-PR task edge without a PR edge.

**Where:** `skills/autonomous-development/CONTRACT.md:103`; `scripts/development_manifest.py:221`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, outside this PR. Verified more strongly than the reviewer: the only occurrence of 'Cross-PR task dependencies also require an explicit PR dependency' is scripts/development_manifest.py:221, and test_invalid_graph_scope_and_limits_are_rejected (development_run_self_check.py:4072-4085) covers limit, cycle, scope, worktree and branch mutations but no cross-PR task edge without a PR edge. So the rule is untested. But the rule and its documentation pre-date this change (base CONTRACT.md:82 already stated it); the new table only restates it, and issue #61 excludes controller/schema changes and asks for existing checks only. A pre-existing gap outside this change's behavior; a real follow-up candidate, not a correction here.

</details>

## Accurate observations, no change needed (22)

True statements the adjudicator judged not worth changing, with the reason.

#### Finding 1: Incremental planning test sequential staged scenarios

**Confirmed, no change needed** · low impact · Code complexity · found in: First review

**What was reported:** One test runs about eight scenarios in sequence over shared temp settings files: default value, unrelated opt-outs, a sparse project opt-out with a read-only check, independence from other safeguards, cross-host global disable versus project override, legacy Codex TOML, an unreadable file and repair. The file-snapshot comprehension is repeated inline. At about 60 lines, the test is roughly twice the length of any existing test in the file.

**Why:** Observation is accurate (one ~60-line staged test, snapshot comprehension repeated), but all stages test one cohesive contract (effective lookup of one setting), each stage is labelled, and staging shows precedence transitions directly.

**Where:** `hooks/scripts/plugin_config_self_check.py:428-487 (ConfigurationTests.test_incremental_planning_lookup_is_effective_read_only_and_independent)`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Observation is accurate (one ~60-line staged test, snapshot comprehension repeated), but all stages test one cohesive contract (effective lookup of one setting), each stage is labelled, and staging shows precedence transitions directly. A metric/length deviation alone is not a substantive issue; no incorrect behavior or concrete maintenance failure established.

</details>

---

#### Finding 51: Planning self check repeated literals

**Confirmed, no change needed** · low impact · Code complexity · found in: Second review

**What was reported:** Each of the three new tests redeclares the setting-name literal, and the read-bytes snapshot comprehension repeats within the staged test.

**Why:** Accurate but style-only: each of the three new tests assigns name = 'autonomous-development-incremental-planning' and the staged test repeats the read-bytes snapshot comprehension, which is an existing file convention.

**Where:** `hooks/scripts/plugin_config_self_check.py:430-518`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Accurate but style-only: each of the three new tests assigns name = 'autonomous-development-incremental-planning' and the staged test repeats the read-bytes snapshot comprehension, which is an existing file convention. No incorrect behavior, contract or concrete maintenance consequence beyond a trivial rename edit. The snapshot-comprehension part is the same observation settled as F001; the literal repetition adds nothing substantive.

</details>

---

#### Finding 6: Planning cross PR evidence attributed to prepare section

**Confirmed, no change needed** · low impact · Correctness · found in: First review

**What was reported:** PLANNING.md says a merged cross-PR prerequisite is verified 'as Prepare already verifies'. In this skill 'Prepare' is the planning section, but the merged-prerequisite check is the controller's per-PR preparation (development_run.py requires merged_dependencies to equal the PR's dependencies).

**Why:** Wording is slightly ambiguous ('as Prepare already verifies' vs the controller's per-PR preparation that checks merged dependencies), but it mirrors the issue's 'existing prepare contract', CONTRACT.md:74 states the precise owner, and controller enforcement is unchanged.

**Where:** `skills/autonomous-development/PLANNING.md:144`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Wording is slightly ambiguous ('as Prepare already verifies' vs the controller's per-PR preparation that checks merged dependencies), but it mirrors the issue's 'existing prepare contract', CONTRACT.md:74 states the precise owner, and controller enforcement is unchanged. No concrete mistaken action follows, so None under documentation materiality.

</details>

---

#### Finding 43: Workflows resume implied deferred record

**Confirmed, no change needed** · low impact · Correctness · found in: Check of the fixes

**What was reported:** docs/workflows.md says no execution step establishes resume and then that capabilities not yet established are reported as deferred, implying a deferred resume record that preflight never produces.

**Why:** The two sentences at docs/workflows.md:94-96 can be read as implying a deferred resume record, while development_jobs.CAPABILITIES has no resume capability.

**Where:** `docs/workflows.md:94`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. The two sentences at docs/workflows.md:94-96 can be read as implying a deferred resume record, while development_jobs.CAPABILITIES has no resume capability. The sentence also reads naturally as scoped to the recorded capabilities, and the preceding clause states precisely that no execution step establishes resume, which is the accurate coverage limit the issue requires. User-facing doc, not agent-loaded; no mistaken action follows (a reader who finds no resume record already knows resume is unestablished). Not material under the documentation policy.

</details>

---

#### Finding 54: Capability step mapping restated across user docs

**Confirmed, no change needed** · low impact · Design coherence · found in: Second review

**What was reported:** The per-capability attribution (preflight -> artifact access and native permissions; handoff helper -> fresh launch and result delivery; review acceptance -> independent review; launcher -> cancellation, may stay deferred) owned by the WORKERS.md preflight table is newly restated in README, docs/workflows.md and RECOVERY.md, in addition to the two SKILL.md copies.

**Why:** Accurate: the preflight / handoff helper / review acceptance / launcher attribution now appears in README.md, docs/workflows.md, RECOVERY.md and two SKILL.md paragraphs, with WORKERS.md as owner.

**Where:** `README.md:199-208`; `docs/workflows.md:89-99`; `skills/autonomous-development/RECOVERY.md:112-121`; `skills/autonomous-development/SKILL.md:189-198` and more

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Accurate: the preflight / handoff helper / review acceptance / launcher attribution now appears in README.md, docs/workflows.md, RECOVERY.md and two SKILL.md paragraphs, with WORKERS.md as owner. All copies currently agree with each other and with development_run.observed_launch (verified for F005 and F040; README and workflows hunks re-read here). These user-doc restatements are the fix cycle 1 correction of F005, which replaced the obsolete live-host disclaimer in exactly these documents as issue #61 requires ('Update directly dependent skill, contract and user documentation'). The cost is a hypothetical future coordinated edit with no current inconsistency; same pattern and rationale as settled F040, extended to the documents F005 corrected. No current defect or concrete mistaken action.

</details>

---

#### Finding 9: Authorization record location unspecified

**Confirmed, no change needed** · low impact · Design coherence, Documentation · found in: First review

**What was reported:** The guidance says to 'record' prior authorization against the identity, but names no record owner other than passing the identity to init, whose state stores only the identity.

**Why:** The two observations share trigger and text (SKILL.md step 6 / CONTRACT.md 'record it against the identity' without naming a separate record) and are a genuine duplicate; they differ only in assessment.

**Where:** `skills/autonomous-development/SKILL.md:48-52`; `skills/autonomous-development/CONTRACT.md:7-9`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. The two observations share trigger and text (SKILL.md step 6 / CONTRACT.md 'record it against the identity' without naming a separate record) and are a genuine duplicate; they differ only in assessment. The text is accurate: passing the identity to init --approved is the record the controller keeps (state['approval']), and the wording follows the issue verbatim. The design-coherence consequence (an agent edits approved snapshots and loops on revalidation) is an unestablished chain: CONTRACT.md says content outside the authorization needs new approval and init enforces the exact identity. No concrete mistaken action is established, so None under documentation materiality; an optional clarification (e.g. 'the init --approved identity is the record; disclose the reused authorization in the launch update') would be harmless but is not required.

</details>

---

#### Finding 40: Skill execute duplicated capability ownership mapping

**Confirmed, no change needed** · low impact · Design coherence, Documentation · found in: Check of the fixes

**What was reported:** The corrected SKILL.md Execute paragraph restates the per-step capability attribution already given in the unchanged paragraph at lines 171-175.

**Why:** Verified duplication: SKILL.md:171-175 (unchanged base) and the corrected 189-198 both state the preflight/handoff helper/review acceptance/launcher mapping; both agree with each other, WORKERS.md:87-92 and development_run.observed_launch today, so no reader is misled.

**Where:** `skills/autonomous-development/SKILL.md:171`; `skills/autonomous-development/SKILL.md:192`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Verified duplication: SKILL.md:171-175 (unchanged base) and the corrected 189-198 both state the preflight/handoff helper/review acceptance/launcher mapping; both agree with each other, WORKERS.md:87-92 and development_run.observed_launch today, so no reader is misled. The second paragraph is the issue-required replacement for the qualification disclaimer, which must name concrete obligations and the coverage limit (issue #61 Additional scope), so some restatement is justified; the earlier pointer form it replaced was the F005 overclaim. Merged documentation and design-coherence observations share trigger, behavior and consequence. The design-coherence reviewer's Act/P3 is a reviewer claim; under the documentation-materiality policy a currently accurate restatement with speculative drift risk is not an actionable correction in this change.

</details>

---

#### Finding 57: Readme execution capability paragraph detail

**Confirmed, no change needed** · low impact · Documentation · found in: Second review

**What was reported:** The README paragraph replacing the 'not yet live-host qualified' disclaimer names internal components (preflight, handoff helper, review acceptance) and has one unwrapped long line.

**Why:** Accurate presentation observation: the README paragraph names internal components and has one unwrapped long line (README.md:207).

**Where:** `README.md:199-208`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Accurate presentation observation: the README paragraph names internal components and has one unwrapped long line (README.md:207). The statements are correct against WORKERS.md and development_run.py, and they are the required replacement for the obsolete 'not yet live-host qualified' disclaimer. Line wrapping and component naming are style; no mistaken action follows. The duplication aspect is covered by F054.

</details>

---

#### Finding 14: Planning guide context cost

**Confirmed, no change needed** · low impact · Performance · found in: First review

**What was reported:** PLANNING.md adds roughly 3.2k words of guidance read during Prepare when the setting is enabled.

**Why:** PLANNING.md (~3.2k words) is read once per plan by the orchestrator, is not embedded in worker packets (no script references it), and is the required deliverable of the issue; the opt-out removes the cost.

**Where:** `skills/autonomous-development/PLANNING.md:1`; `skills/autonomous-development/SKILL.md:35`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. PLANNING.md (~3.2k words) is read once per plan by the orchestrator, is not embedded in worker packets (no script references it), and is the required deliverable of the issue; the opt-out removes the cost. Unavoidable contract cost, not a defect.

</details>

---

#### Finding 45: Planning lookup tests subprocess cost

**Confirmed, no change needed** · low impact · Performance · found in: Check of the fixes

**What was reported:** The two new self-check tests add five Python subprocess launches of the documented lookup.

**Why:** Accurate: five added subprocess launches; measured 0.6-0.9s for all three lookup tests.

**Where:** `hooks/scripts/plugin_config_self_check.py:418-457`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Accurate: five added subprocess launches; measured 0.6-0.9s for all three lookup tests. The subprocess is the point of the tests (exercise the documented shell command's quoting, normalization and isolation end to end), bounded and constant. No worthwhile correction.

</details>

---

#### Finding 47: Capability attribution prose size

**Confirmed, no change needed** · low impact · Performance · found in: Check of the fixes

**What was reported:** The capability-attribution rewording slightly lengthens skill text loaded into context.

**Why:** Accurate but immaterial: a few added lines in a user-invoked skill and recovery guide; not embedded in reviewer or validator packets, so no multiplication.

**Where:** `skills/autonomous-development/SKILL.md:189-198`; `skills/autonomous-development/RECOVERY.md:112-121`; `README.md:199-208`; `docs/workflows.md:225-235`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Accurate but immaterial: a few added lines in a user-invoked skill and recovery guide; not embedded in reviewer or validator packets, so no multiplication. No consequence.

</details>

---

#### Finding 25: Incremental planning lookup bytecode flag unasserted

**Confirmed, no change needed** · low impact · Test coverage · found in: First review

**What was reported:** The lookup's -B (no bytecode) flag is not discriminated by the test, because the patched environment already sets PYTHONDONTWRITEBYTECODE=1 for the subprocess and the test only inspects the temporary root, not the plugin root.

**Why:** The gap is real (setUp sets PYTHONDONTWRITEBYTECODE=1 and assertions scan only the temp root), but the read-only contract in the issue and docs concerns settings files; bytecode caches in the plugin's own hooks/scripts are outside it and the hooks already import those modules.

**Where:** `hooks/scripts/plugin_config_self_check.py:418-427`; `skills/autonomous-development/SKILL.md:83-94`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. The gap is real (setUp sets PYTHONDONTWRITEBYTECODE=1 and assertions scan only the temp root), but the read-only contract in the issue and docs concerns settings files; bytecode caches in the plugin's own hooks/scripts are outside it and the hooks already import those modules. No contract regression an assertion would protect.

</details>

---

#### Finding 26: Trial approval wording regression guard

**Confirmed, no change needed** · low impact · Test coverage · found in: First review

**What was reported:** No self-check guards against reintroducing obsolete live-trial approval or live-host qualification wording.

**Why:** No guard exists, but the corrected material is prose with no executable behavior; the issue says deterministic checks cannot prove live judgment and to extend adapter checks only if hook/adapter behavior changes (none did).

**Where:** `skills/autonomous-development/SKILL.md:189-205`; `README.md:199-205`; `docs/workflows.md:89-94`; `skills/autonomous-development/RECOVERY.md:105-118` and more

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. No guard exists, but the corrected material is prose with no executable behavior; the issue says deterministic checks cannot prove live judgment and to extend adapter checks only if hook/adapter behavior changes (none did). A keyword assertion over prose would protect presentation, not behavior.

</details>

---

#### Finding 27: Incremental planning opt out hook assertions nondiscriminating

**Confirmed, no change needed** · low impact · Test coverage · found in: First review

**What was reported:** The pkill-deny and review-code-allowed assertions in the new test do not depend on the incremental-planning setting, since no hook reads it.

**Why:** Accurate: the pkill-deny and review-code assertions do not depend on the setting because nothing reads it; the discriminating assertions are the synchronize membership checks.

**Where:** `hooks/scripts/plugin_config_self_check.py:448-457`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Accurate: the pkill-deny and review-code assertions do not depend on the setting because nothing reads it; the discriminating assertions are the synchronize membership checks. Redundancy only, no missed regression.

</details>

---

#### Finding 48: Doc capability attribution wording no assertion

**Confirmed, no change needed** · low impact · Test coverage · found in: Check of the fixes

**What was reported:** The capability-attribution and authorization-reuse wording corrections have no self-check assertion.

**Why:** Accurate that no self-check asserts the corrected prose.

**Where:** `README.md:199-208`; `docs/workflows.md:89-99`; `skills/autonomous-development/RECOVERY.md:112-118`; `skills/autonomous-development/SKILL.md:189-198`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Accurate that no self-check asserts the corrected prose. The exception rests on the approved contract: issue #61 Acceptance and verification directs reviewing guidance as planning outcomes, not keyword-presence assertions, and states deterministic checks cannot prove live model judgment. The changed prose has no executable behavior; the executable part of the delta (the SKILL.md lookup) is covered by mutation-discriminating tests. Not a production bug masquerading as a test gap.

</details>

---

#### Finding 66: Lookup missing catalog entry branch untested

**Confirmed, no change needed** · low impact · Test coverage · found in: Second review

**What was reported:** The lookup's `name in catalog` false branch has no assertion.

**Why:** Genuine duplicate of settled F031 (planning-lookup-catalog-missing-name-branch): same unasserted false branch, same unreachable trigger under supported installs, same safe-direction consequence.

**Where:** `skills/autonomous-development/SKILL.md:93`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Genuine duplicate of settled F031 (planning-lookup-catalog-missing-name-branch): same unasserted false branch, same unreachable trigger under supported installs, same safe-direction consequence. Merged into F031.

</details>

---

#### Finding 30: Planning opt out independence assertions indirect

**Confirmed, no change needed** · low impact · Unit tests · found in: First review

**What was reported:** The 'opt-out leaves the skill ... enabled' step checks the disabled set and a review-code Skill call rather than an autonomous-development Skill call, and cannot check audits because the test itself disabled autonomous-development-audit earlier.

**Why:** Accurate that the independence step uses the disabled set as a proxy and cannot check audit (disabled earlier in the test), but no code reads the setting and the skill guard derives denials from the disabled set, so the proxy detects the plausible regressions.

**Where:** `hooks/scripts/plugin_config_self_check.py:448`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Accurate that the independence step uses the disabled set as a proxy and cannot check audit (disabled earlier in the test), but no code reads the setting and the skill guard derives denials from the disabled set, so the proxy detects the plausible regressions. Strengthening is optional style.

</details>

---

#### Finding 31: Planning lookup catalog missing name branch

**Confirmed, no change needed** · low impact · Unit tests · found in: First review

**What was reported:** The 'name in catalog' false branch of the lookup is untested.

**Why:** The false branch is unreachable under supported installs because the catalog ships with the same plugin root as SKILL.md, and the test asserts the catalog entry exists.

**Where:** `skills/autonomous-development/SKILL.md:93`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. The false branch is unreachable under supported installs because the catalog ships with the same plugin root as SKILL.md, and the test asserts the catalog entry exists. Extreme-edge-case exclusion with recorded rationale.

</details>

---

#### Finding 38: Planning lookup working directory module check depends on eager tomllib import

**Confirmed, no change needed** · low impact · Unit tests · found in: Check of the fixes

**What was reported:** The cwd-module isolation assertion only discriminates because plugin_config imports tomllib at module level.

**Why:** Observation is accurate: plugin_config.py imports tomllib at line 11 and the planted-module assertion fails without -I only because of that eager import (reviewers' mutation runs and independent discriminating checks confirm it currently detects removal of -I).

**Where:** `hooks/scripts/plugin_config_self_check.py:455`; `hooks/scripts/plugin_config.py:11`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Observation is accurate: plugin_config.py imports tomllib at line 11 and the planted-module assertion fails without -I only because of that eager import (reviewers' mutation runs and independent discriminating checks confirm it currently detects removal of -I). The loss of protection requires a hypothetical refactor; no current gap, and the next_action already describes how to adapt the test if imports change. Low-value now.

</details>

---

#### Finding 39: Symlink test true case not discriminating

**Confirmed, no change needed** · low impact · Unit tests · found in: Check of the fixes

**What was reported:** The symlink test's re-enable assertion checks only stdout and would also pass without path normalization.

**Why:** Accurate: the second assertion at line 439 checks stdout only and would also pass without .resolve().

**Where:** `hooks/scripts/plugin_config_self_check.py:439`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Accurate: the second assertion at line 439 checks stdout only and would also pass without .resolve(). The first assertion (line 437, 'false' through the symlink with returncode) already detects loss of normalization (mutation-confirmed by unit-tests and test-coverage); the second guards against a stuck-false value, and a nonzero exit still fails it via empty stdout. No distinct regression is missed.

</details>

---

#### Finding 68: Lookup bytecode write unprotected

**Confirmed, no change needed** · low impact · Unit tests · found in: Second review

**What was reported:** No test detects loss of the lookup's -B flag, and because -I makes the child ignore the patched PYTHONDONTWRITEBYTECODE, such a regression would write __pycache__ into the plugin root, which the self-check points at the repository tree.

**Why:** Mutation observation reproduced: in a /tmp copy, changing 'python3 -I -B -c' to 'python3 -I -c' left the three incremental_planning tests passing and created hooks/scripts/__pycache__ in the copied plugin root; the unmutated copy created none.

**Where:** `hooks/scripts/plugin_config_self_check.py:418-516`; `skills/autonomous-development/SKILL.md:84`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Mutation observation reproduced: in a /tmp copy, changing 'python3 -I -B -c' to 'python3 -I -c' left the three incremental_planning tests passing and created hooks/scripts/__pycache__ in the copied plugin root; the unmutated copy created none. The cause is real new detail since F025 (-I implies -E, so the inherited PYTHONDONTWRITEBYTECODE no longer suppresses writes). It does not contradict F025's premise, though: the read-only contract in SKILL.md ('reads ... settings without writing them') and docs/configuration.md ('no settings file is written') concerns settings files, and the bytecode a -B regression would write is the same plugin_config .pyc already written into the plugin's hooks/scripts by every hook (hooks.json runs python3 guidance.py without -B and guidance.py imports plugin_config) and by CI's self-check run (validate.yml sets no PYTHONDONTWRITEBYTECODE). The path is gitignored and the worktree already contains hooks/scripts/__pycache__/plugin_config.cpython-315.pyc. An assertion would protect no observable contract, so the reviewer's Act is not adopted. Merged into settled F025.

</details>

---

#### Finding 70: Prose guidance keyword tests

**Confirmed, no change needed** · low impact · Unit tests · found in: Second review

**What was reported:** The trial-approval wording correction, PLANNING.md guidance and docs/configuration.md table entry have no assertions.

**Why:** Genuine duplicate of settled F026 and F048 (no assertions over corrected prose; issue #61 line 257 directs planning-outcome review over keyword-presence assertions and states deterministic checks cannot prove live judgment).

**Where:** `skills/autonomous-development/SKILL.md:186-207`; `skills/autonomous-development/PLANNING.md`; `docs/configuration.md:45`

<details><summary>Full decision history</summary>

- Initial decision: Confirmed, no change needed. Genuine duplicate of settled F026 and F048 (no assertions over corrected prose; issue #61 line 257 directs planning-outcome review over keyword-presence assertions and states deterministic checks cannot prove live judgment). The added docs-table parity point is a pre-existing absence at base, not a regression of this change. Merged into F048.

</details>

## Rejected (37)

Claims that were wrong, duplicates of other findings, or reviewers recording something they checked and found fine.

<details><summary>Show all rejected findings</summary>

#### Finding 19: Planning lookup repair rerun wording

**Rejected, not a defect** · low impact · Autonomous continuation · found in: First review

**What was reported:** The sentence 'After the settings are repaired, rerun the lookup before finalizing the plan' could be misread as making plan finalization wait for a settings repair.

**Why:** SKILL.md says to report unavailability, continue with the baseline step 4, and that this grants or denies no permission; 'rerun after repair' is conditional on a repair happening. docs/configuration.md also says Prepare continues with the baseline.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. SKILL.md says to report unavailability, continue with the baseline step 4, and that this grants or denies no permission; 'rerun after repair' is conditional on a repair happening. docs/configuration.md also says Prepare continues with the baseline. No stop is created; nothing enforces the rerun.

</details>

---

#### Finding 49: Planning lookup isolation flag blocks lookup

**Rejected, not a defect** · low impact · Autonomous continuation · found in: Check of the fixes

**What was reported:** Considered whether adding -I to the incremental-planning lookup could make the lookup fail on hosts and leave Prepare without a path forward. Rejected.

**Why:** Rejected: -I cannot remove a dependency the lookup needs (stdlib-only imports, explicit path insert), and any nonzero exit still takes the documented unavailable-then-baseline path (SKILL.md:102-105) that grants or denies nothing, so no unrecoverable state.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Rejected: -I cannot remove a dependency the lookup needs (stdlib-only imports, explicit path insert), and any nonzero exit still takes the documented unavailable-then-baseline path (SKILL.md:102-105) that grants or denies nothing, so no unrecoverable state. The flag removes a cwd-shadowing failure mode. Python < 3.11 lacks tomllib with or without -I (pre-existing).

</details>

---

#### Finding 50: Capability attribution creates unmet obligation

**Rejected, not a defect** · low impact · Autonomous continuation · found in: Check of the fixes

**What was reported:** Considered whether the corrected capability attribution (notably cancellation 'may remain deferred' and 'no execution step establishes resume') could be read as an obligation that no step satisfies, stalling a worker. Rejected.

**Why:** Rejected: WORKERS.md defines deferred as non-blocking and only an observed absence (missing) blocks preflight (WORKERS.md table.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Rejected: WORKERS.md defines deferred as non-blocking and only an observed absence (missing) blocks preflight (WORKERS.md table; SKILL.md:175; RECOVERY.md row 'Required capability or evidence absent'). The corrected text is reporting guidance, not a gate; it removes the earlier implication that the handoff helper and review acceptance complete every deferred obligation. The authorization-reuse sentence removes the trial-approval stop and still routes out-of-scope choices to step 6.

</details>

---

#### Finding 60: Planning ask could stall prepare

**Rejected, not a defect** · low impact · Autonomous continuation · found in: Second review

**What was reported:** Considered whether 'Ask only when missing information materially changes the choice' makes PLANNING.md a question gate that stops an unattended worker. Rejected.

**Why:** Rejected, confirmed: PLANNING.md:18-20 states the questions are to investigate and answer, 'not mandatory prompts to the human', asking only when missing information materially changes the choice, matching issue #61 line 142.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Rejected, confirmed: PLANNING.md:18-20 states the questions are to investigate and answer, 'not mandatory prompts to the human', asking only when missing information materially changes the choice, matching issue #61 line 142. The unresolved-decision row (PLANNING.md:323) says to record provisional assumptions and continue authorized design. Prepare is the direct-user, pre-approval phase, and genuine user input must remain reachable. No stop is created.

</details>

---

#### Finding 61: Lookup unrunnable host

**Rejected, not a defect** · low impact · Autonomous continuation · found in: Second review

**What was reported:** Considered whether a host that cannot run the Python lookup at all (no nonzero exit to observe) leaves Prepare without a defined path. Rejected.

**Why:** Rejected, confirmed: Prepare already requires running python3 development_run.py validate (SKILL.md:73), so a host unable to run Python cannot complete Prepare for unrelated reasons; the documented unavailable-then-baseline path (SKILL.md:101-104) covers an unobtainable result and grants or denies nothing.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Rejected, confirmed: Prepare already requires running python3 development_run.py validate (SKILL.md:73), so a host unable to run Python cannot complete Prepare for unrelated reasons; the documented unavailable-then-baseline path (SKILL.md:101-104) covers an unobtainable result and grants or denies nothing.

</details>

---

#### Finding 62: Authorization reuse and trial removal continuation

**Rejected, not a defect** · low impact · Autonomous continuation · found in: Second review

**What was reported:** Confirmed the corrected execution wording removes the obsolete live-trial approval stop without weakening real authorization: existing explicit authorization is recorded against the identity by the agent, missing capabilities and host denials are reported with evidence and recovery options, and only uncovered choices are asked.

**Why:** Confirmation, not a defect.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Confirmation, not a defect. A grep of the candidate docs finds 'trial' only in the corrected 'no separate trial approval' sentences (README.md:208, docs/workflows.md:97-98, SKILL.md:201, RECOVERY.md:117, PLANNING.md:325, copilot-instructions.md:146) and the unchanged review-orchestration status lines already settled out of scope as F020.

</details>

---

#### Finding 2: Planning lookup embedded command structure

**Rejected, not a defect** · low impact · Code complexity · found in: First review

**What was reported:** The embedded lookup is a flat, linear 9-line script that takes two positional inputs, has no nesting and reads no global state beyond the plugin's own config API. The planning_lookup helper is a single-purpose 8-line extractor. No complexity issue was found.

**Why:** Reviewer itself reports no complexity issue: the embedded lookup is a flat 9-line script and planning_lookup is a single-purpose extractor.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Reviewer itself reports no complexity issue: the embedded lookup is a flat 9-line script and planning_lookup is a single-purpose extractor. Confirmed by reading SKILL.md:83-95 and the helper.

</details>

---

#### Finding 33: Self check planning lookup test structure

**Rejected, not a defect** · low impact · Code complexity · found in: Check of the fixes

**What was reported:** Rejected: the correction's helper and test structure has no substantive complexity issue. planning_lookup gained two defaulted parameters (plugin, project) that express meaningful inputs; the two new tests are short (about 11 and 17 lines), flat (no nesting), and each repeats the feature-name literal locally as the existing sibling test does. The second test covers two invocation-hardening behaviors (quoted spaced paths and -I cwd isolation), which its name states explicitly.

**Why:** Reviewer itself rejects the candidate.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Reviewer itself rejects the candidate. Verified: planning_lookup gained two defaulted parameters (plugin=ROOT, project=None) whose defaults keep all 11 existing no-argument call sites unchanged; the two new tests (lines 429-457) are short and flat. No behavior, contract or concrete maintenance consequence; any split or constant extraction would be style only.

</details>

---

#### Finding 3: Scenario label comments

**Rejected, not a defect** · low impact · Comments · found in: First review

**What was reported:** The new inline comments in test_incremental_planning_lookup_is_effective_read_only_and_independent label each scenario by the property it asserts rather than explaining a non-obvious decision.

**Why:** The inline comments state the contract each staged block proves (independence, read-only, cross-host precedence, checker unavailability); claims match plugin_config.synchronize semantics (per-host merge, union of disables, strict re-raise).

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. The inline comments state the contract each staged block proves (independence, read-only, cross-host precedence, checker unavailability); claims match plugin_config.synchronize semantics (per-host merge, union of disables, strict re-raise). Accurate present-tense rationale, no defect.

</details>

---

#### Finding 4: Planning lookup docstring exactly

**Rejected, not a defect** · low impact · Comments · found in: First review

**What was reported:** The planning_lookup docstring says it runs the documented lookup 'exactly as Prepare does', while the helper substitutes the /absolute/plugin and /absolute/project placeholders and runs the block under /bin/sh with cwd set to the temporary root.

**Why:** 'Exactly as Prepare does' is materially accurate: the helper runs the single documented block after substituting the same placeholders SKILL.md tells Prepare to fill. cwd differs (temp root), which does not change what the docstring claims about the command.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. 'Exactly as Prepare does' is materially accurate: the helper runs the single documented block after substituting the same placeholders SKILL.md tells Prepare to fill. cwd differs (temp root), which does not change what the docstring claims about the command. No consequential inaccuracy.

</details>

---

#### Finding 34: Self check embedded override keying comment

**Rejected, not a defect** · low impact · Comments · found in: Check of the fixes

**What was reported:** Comment 'Embedded overrides are keyed by the resolved root, so the lookup must normalize its argument.' was checked for accuracy and WHY-only form.

**Why:** Comment at plugin_config_self_check.py:434 is an accurate WHY comment: synchronize looks up projects[str(project)] without resolving (plugin_config.py:176), plugin_config.main resolves before calling it (line 215), and the documented lookup resolves sys.argv[2] (SKILL.md:90), so normalization is what lets a symlinked argument match.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Comment at plugin_config_self_check.py:434 is an accurate WHY comment: synchronize looks up projects[str(project)] without resolving (plugin_config.py:176), plugin_config.main resolves before calling it (line 215), and the documented lookup resolves sys.argv[2] (SKILL.md:90), so normalization is what lets a symlinked argument match. Hook-time feature_settings keys by the host cwd string, a previously adjudicated out-of-scope divergence that this comment does not contradict for the lookup it describes.

</details>

---

#### Finding 35: Self check unquoted argument comment

**Rejected, not a defect** · low impact · Comments · found in: Check of the fixes

**What was reported:** Comment 'An unquoted project argument would read the unconfigured sibling `project` and print true.' was checked for accuracy.

**Why:** Comment at line 447 is accurate: setUp creates an unconfigured self.root/'project' (line 33), so word-splitting '<root>/project with spaces' would pass '<root>/project' as argv[2] and print true instead of false.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Comment at line 447 is accurate: setUp creates an unconfigured self.root/'project' (line 33), so word-splitting '<root>/project with spaces' would pass '<root>/project' as argv[2] and print true instead of false. Reviewers' mutation runs (unit-tests, test-coverage) confirm that unquoting only the project argument fails with 'true'.

</details>

---

#### Finding 36: Self check planted stdlib module comment

**Rejected, not a defect** · low impact · Comments · found in: Check of the fixes

**What was reported:** Comment 'A consuming project's stdlib-named module in the working directory never runs.' was checked for accuracy and necessity.

**Why:** Comment at line 454 accurately states the property the planted tomllib.py exercises; plugin_config imports tomllib at module level (plugin_config.py:11) and the lookup runs with cwd=self.root.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Comment at line 454 accurately states the property the planted tomllib.py exercises; plugin_config imports tomllib at module level (plugin_config.py:11) and the lookup runs with cwd=self.root. Phrasing as a property statement rather than explicit rationale is style only.

</details>

---

#### Finding 37: Planning lookup docstring after signature change

**Rejected, not a defect** · low impact · Comments · found in: Check of the fixes

**What was reported:** Existing docstring 'Runs the documented incremental-planning lookup exactly as Prepare does.' kept after planning_lookup gained plugin and project parameters.

**Why:** The docstring 'Runs the documented incremental-planning lookup exactly as Prepare does' remains true: the helper still extracts the single documented sh block and substitutes the two placeholders Prepare fills; the new parameters only choose those values.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. The docstring 'Runs the documented incremental-planning lookup exactly as Prepare does' remains true: the helper still extracts the single documented sh block and substitutes the two placeholders Prepare fills; the new parameters only choose those values.

</details>

---

#### Finding 7: Incremental planning lookup diverges from runtime settings

**Rejected, not a defect** · low impact · Correctness · found in: First review

**What was reported:** Rejected candidate: the documented lookup might compute a different effective value than the hook runtime, write settings, or report enabled on unreadable configuration.

**Why:** Reviewer's own rejected candidate.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Reviewer's own rejected candidate. Confirmed: the lookup calls synchronize(persist=False, strict=True), which reads per-host global/embedded/project settings, unions disables, never calls sync_file, and re-raises on unreadable settings. The new test (run by several reviewers) asserts these properties.

</details>

---

#### Finding 10: Inline settings lookup versus script helper

**Rejected, not a defect** · low impact · Design coherence · found in: First review

**What was reported:** Rejected: the effective-setting lookup is an inline python -c snippet in SKILL.md rather than a script subcommand.

**Why:** Rejected by the reviewer and confirmed: the inline lookup follows the scripts/review_options.py read-only synchronize pattern, the issue asks for a documented lookup and no new CLI surface, and the self-check executes the documented block so doc/test drift is caught.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Rejected by the reviewer and confirmed: the inline lookup follows the scripts/review_options.py read-only synchronize pattern, the issue asks for a documented lookup and no new CLI surface, and the self-check executes the documented block so doc/test drift is caught.

</details>

---

#### Finding 11: Execution examples in planning guide

**Rejected, not a defect** · low impact · Design coherence · found in: First review

**What was reported:** Rejected: PLANNING.md's examples table includes execution-authorization and capability-failure rows that belong to the independent trial-approval correction.

**Why:** The PLANNING.md rows for already-authorized execution and capability failure defer to SKILL.md Execute and state they apply whether or not the guide is enabled; the normative text lives in SKILL.md, which is read regardless of the opt-out.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. The PLANNING.md rows for already-authorized execution and capability failure defer to SKILL.md Execute and state they apply whether or not the guide is enabled; the normative text lives in SKILL.md, which is read regardless of the opt-out. They mirror issue #61's acceptance table. No ownership drift.

</details>

---

#### Finding 12: Optout convention conformance

**Rejected, not a defect** · low impact · Design coherence · found in: First review

**What was reported:** Rejected: the new capability conforms to the project opt-out convention.

**Why:** Conformance confirmation, not a defect: key shipped true in config/defaults.json, documented in docs/configuration.md and README, covered by the executed test that also checks unrelated features stay enabled.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Conformance confirmation, not a defect: key shipped true in config/defaults.json, documented in docs/configuration.md and README, covered by the executed test that also checks unrelated features stay enabled.

</details>

---

#### Finding 42: Workflows offline limit list drops worker identities

**Rejected, not a defect** · low impact · Design coherence · found in: Check of the fixes

**What was reported:** Considered: the correction replaced 'worker identities' with 'worker launch' in the list of capabilities that offline checks do not establish.

**Why:** Replacing 'worker identities' with 'worker launch' aligns the list with the issue's enumerated obligations (fresh workers) and the other three corrected documents, as F005's next_step asked.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Replacing 'worker identities' with 'worker launch' aligns the list with the issue's enumerated obligations (fresh workers) and the other three corrected documents, as F005's next_step asked. The identity visibility limitation is still disclosed at docs/workflows.md:64 ('Reported null identities remain visibility limitations'). No lost information.

</details>

---

#### Finding 55: Contract planning records not gated by opt out

**Rejected, not a defect** · low impact · Design coherence · found in: Second review

**What was reported:** Considered and rejected: CONTRACT.md's new 'Planning records' section is read in step 5 regardless of the incremental-planning opt-out.

**Why:** Rejected, confirmed: CONTRACT.md 'Planning records' maps PLANNING.md records onto existing schema-1 fields and restates rules that already held at base (cross-PR task edges need the PR edge was at base CONTRACT.md:82; approved manifests are never rewritten; schema 1 has no optional tasks).

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Rejected, confirmed: CONTRACT.md 'Planning records' maps PLANNING.md records onto existing schema-1 fields and restates rules that already held at base (cross-PR task edges need the PR edge was at base CONTRACT.md:82; approved manifests are never rewritten; schema 1 has no optional tasks). The mapping is inert when no planning records exist, and the issue places this mapping in CONTRACT.md (proposed change 2). Disabling the guide still restores baseline step 4 without new obligations.

</details>

---

#### Finding 41: Independent review record stays deferred after acceptance

**Rejected, not a defect** · low impact · Design coherence, Documentation · found in: Check of the fixes

**What was reported:** Corrected docs say review acceptance 'checks' independent review, while the stored capabilities record for independent_review is never upgraded from deferred.

**Why:** Both reviewers considered and rejected it.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Both reviewers considered and rejected it. Verified: observed_launch upgrades only fresh_workers and result_delivery (development_run.py:611-626) and development_run_self_check asserts independent_review stays 'deferred'; the corrected text consistently says review acceptance 'checks' independent review and reserves 'records' for preflight and the handoff helper, matching WORKERS.md:90-91 ('Defer independent_review to review acceptance, where category coverage is checked'). Reporting the stored status as deferred is conservative and accurate; category coverage acceptance is reported separately. No overstatement or blocking results. Record behavior is pre-existing design, not introduced by the correction.

</details>

---

#### Finding 44: Planning lookup isolation flag and new tests

**Rejected, not a defect** · low impact · Integration · found in: Check of the fixes

**What was reported:** Rejected regression candidate: adding -I to the documented lookup does not break its contract with plugin_config, and the two new tests exercise the documented command rather than a copy.

**Why:** Rejected regression hypothesis, verified: -I removes the cwd entry, user site and PYTHON* variables, but plugin_config imports only stdlib (plugin_config.py:1-11), the lookup inserts hooks/scripts explicitly (SKILL.md:87), and HOME/CODEX_HOME/COPILOT_HOME are read via os.environ, unaffected by -I.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Rejected regression hypothesis, verified: -I removes the cwd entry, user site and PYTHON* variables, but plugin_config imports only stdlib (plugin_config.py:1-11), the lookup inserts hooks/scripts explicitly (SKILL.md:87), and HOME/CODEX_HOME/COPILOT_HOME are read via os.environ, unaffected by -I. The tests extract and execute the single documented block. Executed: 3 lookup tests pass; several reviewers report the full 37-test module passing.

</details>

---

#### Finding 15: Incremental planning lookup cost

**Rejected, not a defect** · low impact · Performance · found in: First review

**What was reported:** The effective-setting lookup and its self-check have negligible, bounded cost.

**Why:** One python3 process reading a fixed set of settings files per Prepare; the new test ran in ~0.46s.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. One python3 process reading a fixed set of settings files per Prepare; the new test ran in ~0.46s. No material cost.

</details>

---

#### Finding 46: Planning lookup isolated mode flag

**Rejected, not a defect** · low impact · Performance · found in: Check of the fixes

**What was reported:** Adding -I to the Prepare lookup introduces no performance regression.

**Why:** No regression: -I adds no I/O or work and skips user-site processing; one lookup per planning pass.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. No regression: -I adds no I/O or work and skips user-site processing; one lookup per planning pass.

</details>

---

#### Finding 58: Defaults catalog key per hook parse

**Rejected, not a defect** · low impact · Performance · found in: Second review

**What was reported:** The new catalog key is parsed by plugin_config.defaults() on every hook invocation and synchronized into complete global settings files.

**Why:** No material cost: one boolean key added to an existing catalog parsed by defaults(); no new file read, loop or subprocess on the hook path.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. No material cost: one boolean key added to an existing catalog parsed by defaults(); no new file read, loop or subprocess on the hook path. The reviewer reports it as negligible itself.

</details>

---

#### Finding 59: Settled guidance and lookup costs unchanged

**Rejected, not a defect** · low impact · Performance · found in: Second review

**What was reported:** Rechecked the settled cost decisions (F014 PLANNING.md size, F015 lookup cost, F045 test subprocesses, F046 -I flag, F047 rewording length) against the final snapshot; no new contradictory evidence.

**Why:** Not a new finding: a reconfirmation of settled F014, F015, F045, F046 and F047 with no contradicting evidence.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Not a new finding: a reconfirmation of settled F014, F015, F045, F046 and F047 with no contradicting evidence. The snapshot is the same post-fix tree those decisions assessed.

</details>

---

#### Finding 16: Planning lookup error paths

**Rejected, not a defect** · low impact · Privacy · found in: First review

**What was reported:** The new lookup tells the agent to report a nonzero exit 'and its error'; strict synchronize errors can include local settings file paths (home directory).

**Why:** Errors carry local paths and parse positions, not settings contents, shown to the same local user; no new recipient or durable publication.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Errors carry local paths and parse positions, not settings contents, shown to the same local user; no new recipient or durable publication.

</details>

---

#### Finding 17: Child issue context copying

**Rejected, not a defect** · low impact · Privacy · found in: First review

**What was reported:** Requiring a child issue to be assignable 'without relying on chat history' could encourage copying private context into published issues.

**Why:** PLANNING.md pairs the child-issue self-sufficiency rule with publication only when authorized, within selected repository/destination/visibility, and never copying private reference material into public issues, as the issue requires.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. PLANNING.md pairs the child-issue self-sufficiency rule with publication only when authorized, within selected repository/destination/visibility, and never copying private reference material into public issues, as the issue requires.

</details>

---

#### Finding 18: Authorization recording

**Rejected, not a defect** · low impact · Privacy · found in: First review

**What was reported:** Recording a human's existing authorization against the artifact identity adds no new personal-data field or recipient.

**Why:** Wording-only change; the identity passed to init is the existing private approval record.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Wording-only change; the identity passed to init is the existing private approval record. No new personal-data field or recipient.

</details>

---

#### Finding 22: Authorization reuse without repeated hash

**Rejected, not a defect** · low impact · Security · found in: First review

**What was reported:** The agent now records an existing human authorization against the manifest identity and passes it to init itself, rather than having the human repeat consent or transcribe the hash. Rejected as a security defect.

**Why:** This is the behavior issue #61 explicitly requires; the text limits reuse to explicit authorization for this content, requires new approval for content outside it, keeps approval distinct from native permission, and init still enforces the exact identity.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. This is the behavior issue #61 explicitly requires; the text limits reuse to explicit authorization for this content, requires new approval for content outside it, keeps approval distinct from native permission, and init still enforces the exact identity.

</details>

---

#### Finding 23: Self check executes doc extracted shell

**Rejected, not a defect** · low impact · Security · found in: First review

**What was reported:** planning_lookup pulls a shell block from SKILL.md and runs it with /bin/sh -c. Rejected: the input is repository-owned test data at the same trust level as the test, and it runs in a temporary root.

**Why:** The extracted block comes from repository-owned SKILL.md at the same trust level as the test itself and runs against a temp root; no trust boundary is crossed.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. The extracted block comes from repository-owned SKILL.md at the same trust level as the test itself and runs against a temp root; no trust boundary is crossed.

</details>

---

#### Finding 24: Lookup failure fallback fails closed

**Rejected, not a defect** · low impact · Security · found in: First review

**What was reported:** On unreadable settings, the lookup exits nonzero and Prepare continues with baseline planning. Rejected as a defect: the failed checker grants no permission and writes no settings.

**Why:** On unreadable settings the lookup exits nonzero with empty stdout and writes nothing; documented response is baseline planning with no permission change.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. On unreadable settings the lookup exits nonzero with empty stdout and writes nothing; documented response is baseline planning with no permission change. Test asserts this. No defect.

</details>

---

#### Finding 32: Planning lookup double quoted path shell expansion

**Rejected, not a defect** · low impact · Security · found in: Check of the fixes

**What was reported:** The lookup template passes the plugin and project roots inside shell double quotes, so a substituted path containing $, backtick or " would be expanded by the shell.

**Why:** The correction delta changes only the interpreter flags (-B to -I -B) at SKILL.md:84; the double-quoted placeholders at SKILL.md:94 are unchanged base convention also used by the other documented commands (SKILL.md:73,119,129,220).

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. The correction delta changes only the interpreter flags (-B to -I -B) at SKILL.md:84; the double-quoted placeholders at SKILL.md:94 are unchanged base convention also used by the other documented commands (SKILL.md:73,119,129,220). The trigger needs contrived directory names chosen by the operator who already controls the shell, so it is an extreme edge case without a credible attacker-controlled path or meaningful impact beyond the agent's own privileges. Not introduced by the correction and outside this focused phase.

</details>

---

#### Finding 63: Lookup follows project controlled settings symlinks

**Rejected, not a defect** · low impact · Security · found in: Second review

**What was reported:** The lookup resolves and reads consuming-project settings files, which could be symlinks to arbitrary local files.

**Why:** Rejected, confirmed: read_settings only parses the target; settings() accepts only catalog-named booleans; the lookup prints a single true/false that selects guidance; persist=False performs no write.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Rejected, confirmed: read_settings only parses the target; settings() accepts only catalog-named booleans; the lookup prints a single true/false that selects guidance; persist=False performs no write. Hooks already read the same project settings paths. No consequence crosses a trust boundary.

</details>

---

#### Finding 64: Lookup failure traceback discloses paths

**Rejected, not a defect** · low impact · Security · found in: Second review

**What was reported:** On unreadable settings the lookup exits with an uncaught Python traceback on stderr.

**Why:** Duplicate of settled F016 (error paths shown to the same local user) and F024 (fail-closed nonzero exit): same trigger and consequence.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Duplicate of settled F016 (error paths shown to the same local user) and F024 (fail-closed nonzero exit): same trigger and consequence. The traceback reaches only the local agent that ran the command; no new recipient.

</details>

---

#### Finding 65: Incremental planning lookup coverage discriminating

**Rejected, not a defect** · low impact · Test coverage · found in: Second review

**What was reported:** Rejected gap: the new lookup and default are covered by assertions that detect each consequential regression tried.

**Why:** Confirmation that the lookup tests kill the resolve/strict/persist/-I/quoting mutants; not a gap.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Confirmation that the lookup tests kill the resolve/strict/persist/-I/quoting mutants; not a gap. Consistent with settled F028, F029, F038, F039 and with the unit-tests report's settled_reconciliation. The one undetected mutant (-B) is assessed as F068.

</details>

---

#### Finding 69: Lookup equivalent mutants

**Rejected, not a defect** · low impact · Unit tests · found in: Second review

**What was reported:** Dropping catalog=catalog or passing harness 'claude' to synchronize is not detected by the tests.

**Why:** Rejected, confirmed equivalent: synchronize defaults catalog to defaults() when omitted, and with persist=False a harness only forces read_settings, which for a missing file reconciles an empty document to the full catalog, identical to the {'features': catalog} branch.

<details><summary>Full decision history</summary>

- Initial decision: Rejected, not a defect. Rejected, confirmed equivalent: synchronize defaults catalog to defaults() when omitted, and with persist=False a harness only forces read_settings, which for a missing file reconciles an empty document to the full catalog, identical to the {'features': catalog} branch. No distinct regression to catch.

</details>

</details>

## Process record

| Step | Role | Attempt | Result |
| --- | --- | ---: | --- |
| A0001 | preflight | 1 | complete |
| A0002 | prepare | 1 | complete |
| A0003 | implement | 1 | complete |
| A0004 | review | 1 | blocked |
| A0005 | review | 2 | complete |
| A0006 | commit | 1 | complete |
| A0007 | draft | 1 | blocked |
| A0008 | draft | 2 | reserved |

## Identifiers

For tooling and cross-checking; not needed to read this report.

- Development run: `e5d63bc7bf6045d5b5c9a59d978e3e3f`
- Review ledger: `5811b9c73c134791a63b936cbfb67800` (finding numbers above are this review's F001 to F070)
- Reviewed commit: `ca360be346139543abede2da57f5346afad5282f`; PR head at publication: `0da8f2df4cd6cdd2c5bd7c386e68b428d9a2c5bb` (see Known gaps)
- Exported evidence bundle: `acf46f0f28c792c13ff55f8418518a1417fd2b5558e0013e5ee3e52286334172`
