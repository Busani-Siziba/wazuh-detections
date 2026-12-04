# Pinned versions

Every component is pinned to an exact version, chosen as the newest release that was at least
14 days old on 2026-12-04. Change a version only through a reviewed pull request that updates
this table and the file named in the last column, and test it in the lab first.

| Component | Pinned version | Released | Set in |
| --- | --- | --- | --- |
| Wazuh manager, indexer, dashboard | 4.14.11 | 2026-11-18 | `platform/VERSION`, `platform/docker-compose.yml` |
| Wazuh Windows agent | 4.14.11-1 | 2026-11-18 | Must equal the manager version |
| Jenkins controller (LTS) | 2.580.2, Java 21 image | 2026-10-28 | `/srv/lab/jenkins/docker-compose.yml` on lab-core |
| Jenkins inbound agent | 3395.v6e5377b_0fb_3c-5, Java 21 image | 2026-11-11 | `/srv/lab/jenkins/agent/Dockerfile` on lab-core |
| Docker CLI in the agent | 29.10.0 | 2026-11-13 | `/srv/lab/jenkins/agent/Dockerfile` on lab-core |
| Python image for CI tools | python:3.12.16-slim | 2026-10-25 | `ci/Jenkinsfile.validate`, `ci/Jenkinsfile.deploy`, `ci/tools.Dockerfile`, `tools/ci_replay.sh` |
| requests (Python) | 2.34.2 | 2026-05-14 | `ci/Jenkinsfile.deploy`, `ci/tools.Dockerfile`, `tools/ci_replay.sh` |
| PyYAML (Python) | 6.0.3 | 2025-09-25 | `ci/Jenkinsfile.validate`, `ci/tools.Dockerfile` |
| SigmaHQ starting release | r2026-04-01 | 2026-04 | `sigma/VERSION` (the intake pipeline moves it forward) |
| sysmon-modular configuration | release configs-a45dedb13a43 | 2026-10-14 | `endpoint/windows/sysmonconfig.xml` (SHA-256 `64bec37ba849c5f2934a55d2a29e7ddfae46a30d56f7f2908d1f8a454898797e`) |
| Sysmon | Sysinternals does not version its download URL: record the installed version and SHA-256 | | `evidence/phase-11/` |
| Invoke-AtomicRedTeam | v2.3.0 | 2025-02-28 | Windows test VM |
| powershell-yaml (PowerShell) | 0.4.12 | 2025-01-23 | Windows test VM |
| Atomic Red Team tests | commit a0e3f9bc69fed2fd711bd1f1aa87a40c33482fe6 | 2026-11-06 | Windows test VM |
| Docker Engine on lab-core | The installed version, held with `apt-mark hold` | | lab-core |
| Jenkins plugins | Recorded in `ci/jenkins-plugins.txt` after setup | | `ci/jenkins-plugins.txt` |

Not chosen: Jenkins 2.580.3 (released 2026-11-25), inbound agent 3396.ve02b_5cde31b_2 builds
(2026-11-19 onwards), Docker CLI 29.10.1 (2026-11-24) and PyYAML 6.0.4 (2026-11-20) were all
less than 14 days old on 2026-12-04. Jenkins 2.580.x images ship with Java 21 or 25 only, so
the Java 17 images used by older Jenkins releases do not exist for this version.
