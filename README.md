# wazuh-detections

Detection as code for the Wazuh lab. Every rule, test, pipeline and agent setting lives
here and reaches Wazuh only through a pull request, the Jenkins checks and an approved
deployment. Step-by-step setup and the reasoning for each file are in the
"Laptop build runbook" tab of the lab implementation guide; design decisions are in its
"Decisions (ADRs)" tab.

## Layout

| Path | What it holds | Runbook phase |
| --- | --- | --- |
| `platform/` | Pinned copy of wazuh-docker `single-node`, plus `VERSION` | 4 |
| `rules/`, `decoders/` | Custom and converted Wazuh rules and decoders | 7, 10 |
| `tests/replay/` | One sample event per rule, with the rule ID that must fire | 7, 12 |
| `ledger/` | One YAML file per rule: test stages, owner, lifecycle state | 7, 12 |
| `agent-groups/windows-lab/agent.conf` | Logs the Windows lab agents collect | 11 |
| `endpoint/windows/telemetry.ps1` | Sysmon, audit policy and PowerShell logging for the test VM | 11 |
| `tools/check_rules.py` | Static checks: XML, unique IDs in range, parent condition | 6, 8 |
| `tools/replay.py`, `tools/ci_replay.sh` | Replay tests in a throwaway manager at the pinned version | 6, 8 |
| `tools/deploy.py` | Deploys rules, decoders and group config through the Wazuh API | 6, 9 |
| `tools/verify_merged.py` | Refuses deployment of commits not merged by you through a green PR | 9 |
| `tools/catalogue.py` | Generates CATALOGUE.md from rules and ledger | 6, 8 |
| `tools/make_replay.py` | Turns a captured archive event into a replay test | 12 |
| `tools/sigma_*.py`, `tools/sigma_convert.sh`, `tools/in_tools.sh` | Sigma intake: check, notify architect, fetch and convert | 10 |
| `tools/sigma/convert.py` | **Placeholder**: replace with your proof-of-concept converter | 10 |
| `sigma/` | Pinned SigmaHQ release, scope, per-rule pins, ID map | 10 |
| `ci/Jenkinsfile.validate`, `.deploy`, `.sigma` | The three pipelines | 8, 9, 10 |
| `ci/tools.Dockerfile` | Image with Python and Git for the Sigma scripts | 10 |
| `ci/verify-waivers.txt` | Audited exceptions for the origin check | 9 |

## Placeholders to replace before use

- `<your-user>`: your GitHub username, in `ci/Jenkinsfile.deploy` (twice) and `ci/Jenkinsfile.sigma` (twice).
- `sigma/VERSION` starts at `r2026-04-01`, so the first intake run offers `r2026-07-01` for review. Change it to the release your proof of concept used, if different.
- `platform/`: fill it as described in `platform/README.md`.
- `tools/sigma/convert.py` and `tools/sigma/requirements.txt`: your converter.

## Run the checks locally

    docker run --rm -v "$PWD":/repo -w /repo python:3.12.16-slim python3 tools/check_rules.py
    bash tools/ci_replay.sh                    # needs platform/VERSION
    KEEP=1 bash tools/ci_replay.sh             # leaves the test manager running for debugging
