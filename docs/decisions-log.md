# Decisions log

Why things in homelab-ares are the way they are: each entry gives the decision, the reason, what was
considered and not done, and review findings that were declined, with why. Newest first. What shipped when
is in the [pass map](pass-map.md).

## 2026-12-16: Renovate gets all of Monday, and app majors wait

Job `renovate-all-monday`.

**Decision.** Renovate's `schedule` covers the whole of Monday instead of before 06:00
America/Chicago. New major versions of the Compose images are no longer merged by Renovate
(`automerge` is false for them); their pull requests wait for the maintainer. This replaces the
earlier decision to merge majors automatically.

**Why.** A schedule only says when Renovate may open pull requests; the hosted app decides when it
runs, every few hours for an active repository and about once a day for one where no Renovate pull
request has merged yet. A window of a few hours was missed, in some weeks or every week, and the
updates stayed on the Dependency Dashboard as "Awaiting Schedule". With the window fixed, the
waiting majors would otherwise have merged unattended, and a major can migrate data one way.

**Turned down.** No schedule at all: updates would arrive, and deploy, on any day instead of once a
week.

## 2026-11-20: Renovate merges its own pull requests

Job `renovate-automerge` (#91).

**Decision.** Renovate merges its pull requests itself once every check passes,
majors included; new versions wait 3 days, security fixes and image rebuilds
don't, on the model homelab-atlas already uses. Kept manual: Portainer stays
manual (its own pull request, with its agents). `platformAutomerge` is true.

**Why.** The owner asked for every repo with Renovate to merge its updates
automatically (2026-11-20) and chose this model, majors included, over keeping
majors manual.

**Not done.** Repository settings and branch rules (owner only) and workflows
are unchanged. A group merges automatically only when every update in it may, so
each manual exception gets its own pull request.

**Review findings.** Fixed: stale docs that still promised a manual review or
named Dependabot, and (where it applied) exceptions that sat inside the update
group. None declined. The upgrading guide no longer promises a manual review
before every merge.

## 2026-11-20: actionlint accepts the Ubuntu 26.04 arm runner through its config file

Job `actionlint-ubuntu-26`.

**Decision.** `.github/actionlint.yaml` lists `ubuntu-26.04-arm` under `self-hosted-runner.labels`, the
way actionlint documents for a runner name it doesn't know. Only that one name; no rule is turned off.

**Why.** Renovate's #89 moves the stack smoke test to `ubuntu-26.04-arm`. The smoke test passes there, but
actionlint 1.7.12 (newest release, March 2026) rejects the name, so "Checks + tests" failed. Both CI and
the GitLab copy run actionlint from the repository root and read the file.

**Not done.** Holding the runner at 24.04 with a Renovate rule (the newer runner works today); waiting for
a new actionlint release (none is out); editing the workflow (the owner's).

**Review findings.** None from the security review or the code audit. Both checked with the same
actionlint image CI uses: #89's workflows pass with the file and fail without it, and a misspelled name is
still reported.

## 2026-12-21: hand grep its input directly instead of through a pipe

Job `shellcheck-grep-pipes` ([#104](https://github.com/HoneyBearTech/homelab-ares/pull/104)).

**Decision.** In `scripts/restore.sh` and `scripts/smoke-test.sh`, every `command | grep -q ...` that shellcheck 0.12 flags
(SC2337) becomes `grep -q ... < <(command)`, or `grep -q ... <<< "$variable"` for text already in a variable. Each check
keeps its flags, pattern and logic.

**Why.** Renovate's #103 moves shellcheck from 0.11 to 0.12, which flags these 8 lines, so CI failed. The warning is a real,
if rare, bug: `grep -q` stops reading at its first match, the command before it can then fail, and under `set -o pipefail`
the whole check reads as "not found". Side-by-side tests show the old and new forms agree for a match, no match, empty
output and a failing command, and differ only when the command prints a match and then fails, or prints a lot after it,
where the new form gives the right answer.

**Not done.** Switching SC2337 off (it flags a real bug); holding shellcheck at 0.11 (blocks the rest of #103).
