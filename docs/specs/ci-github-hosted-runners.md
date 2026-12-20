# Spec: CI jobs move to GitHub-hosted ubuntu-24.04 (PR #58)

Status: draft, base `e73820fc` (main). Support pull request for workflow files.

## What changes and why

The 23 jobs in 11 workflows that named `blacksmith-4vcpu-ubuntu-2404` now name GitHub-hosted `ubuntu-24.04`. The
reusable `aegis-verify-attestation.yml` `runs-on` input default, its description and two lines in
`actions/verify-aegis-attestation/REUSABLE-WORKFLOW.md` change the same way. The Blacksmith runners were paused on
2026-12-18, so every job that asks for one gets no machine and its check never passes.

## What is NOT changed

No test logic, no assertion strength, no job added or removed, no job or check name, no permission widened, no secret
added, no trigger changed. External callers pin the reusable workflows by SHA and keep the old label until they move
their pin. `aegis-enforce.yml` has no `runs-on` input, so its callers then run on `ubuntu-24.04`; a caller of
`aegis-verify-attestation.yml` that sets its `runs-on` input sees no change. In-repo callers use `./` and move at once.
Comments that name Blacksmith stay: as history (`ai-second-review.yml` 677, `CHANGELOG.md` 211, a test docstring),
and `ai-second-review.yml` 524, now stale: it names Blacksmith as the GNU sed runner; the hosted image is GNU too.

## What is NOT proven

- That every job passes on the hosted image: no CI result exists for this change (commit `75f5c7e`
  carries `[skip ci]`; later commits were not pushed when this was written).
- Job durations against their `timeout-minutes` on hosted runners, including the cold liboqs CMake builds
  (`tests.yml` verifier kit, 25 min; `e2-action-selftest.yml`, 30 min) and whether the old liboqs cache is visible.
- Minutes cost on hosted runners, here and for private callers of the reusable workflows, who pay for their own runs.
- Anything a paused runner hid, and which checks the org rulesets require (not visible from the repository).
- `ai-second-review.yml` runs paid AI review jobs when it runs; this change does not alter when it runs.

## Acceptance criteria

1. `git diff --stat e73820fc..HEAD -- .github/ actions/` lists the 11 workflow files and `REUSABLE-WORKFLOW.md` only.
2. `git grep -n 'blacksmith-' HEAD -- .github/ actions/` prints nothing.
3. `cat .github/workflows/*.yml | grep -c 'runs-on: ubuntu-24.04'` prints `23`.
4. `git diff -U0 e73820fc..HEAD -- .github/ | grep '^[-+] ' | grep -vc 'runs-on: '` prints `4`: the old and new
   `description:` and `default:` lines (88, 91) of the `runs-on` input in `aegis-verify-attestation.yml`.
5. `git diff e73820fc..HEAD -- .github/ | grep '^[-+] *name:'` prints nothing.
6. `aegis-verify-attestation.yml` line 91 reads `default: "ubuntu-24.04"`.
7. Each changed workflow parses: `/usr/bin/ruby -ryaml -e 'YAML.load_file(ARGV[0])' <file>` exits 0.
