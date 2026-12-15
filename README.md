# upstream-fetch

Snapshot and mirror of upstream issues and pull requests for the [13Z0](https://13z0.com) project, and host tests and port builds of its firmware, run on the GitHub-hosted runners of this public repository.

- [`upstream-fetch.yml`](.github/workflows/upstream-fetch.yml) — by hand: the snapshot and the mirror, the mirror in parts side by side, one commit to the data at the end, then the Ledger (input `ledger`, ticked by default).
- [`ledger.yml`](.github/workflows/ledger.yml) — started by the fetch at its end, and by hand: the tests of the review's ledger on x64 and arm64, then the ledger of verdicts over the mirror and its SQLite bases as release assets of the data repository.
- [`probe.yml`](.github/workflows/probe.yml) — by hand: does a job start here, how big is the runner, what API limits the job token gets.
- [`fw-tests.yml`](.github/workflows/fw-tests.yml) — by hand: host tests of the firmware (`tools/test_all.py` of 13Z0/13Z0, the names asked for) on x64 and arm64; the two machines must give the same lines, the lines themselves go to the private 13Z0/runs.
- [`host-tests.yml`](.github/workflows/host-tests.yml) — by hand: the host tests that need the stands of the ports (`tools/local/host_tests.sh` of 13Z0/13Z0), quick or full, on x64 and arm64; the same rule of the same lines, the report goes to the private 13Z0/runs.
- [`state-fuzz.yml`](.github/workflows/state-fuzz.yml) — by hand: every field of a save state at its bounds, a session a job (`tools/local/state_fuzz.sh` of 13Z0/13Z0); the log has the counts, the report goes to the private 13Z0/runs.
- [`port-1320.yml`](.github/workflows/port-1320.yml) — by hand: the 1320 firmware of a port with its patches and its sizes, with the toolchain asked for and GCC 15 beside it; the report goes to the private 13Z0/runs, no image leaves the runner.
- [`script.yml`](.github/workflows/script.yml) — by hand: one script of 13Z0/13Z0 that counts over an open data set too big for a chat; the log has its exit code and seconds, the report goes to the private 13Z0/runs, nothing else of the data leaves the runner.
- [`delete-branch.yml`](.github/workflows/delete-branch.yml) — by hand: deletes a task branch `wip/...` of 13Z0/13Z0 after its task is accepted (names `wip/...` only; the head goes to the summary, with the command that brings it back).
- [`status.md`](status.md) — totals of the last run.
- Trigger: `workflow_dispatch` only, no schedule: a schedule of this new repository came hours late. No `pull_request`, `pull_request_target` or `issue_comment`: a pull request from outside never runs here and never sees a secret.
- The scripts live in the private 13Z0/13Z0 and are checked out at run time; the data goes to the private 13Z0/upstream-issues. This repository holds only the workflows, this README, the status and the license.
- The public log carries totals only: upstreams, requests and errors per job; for the firmware - how many tests or levels, how many ok, and a hash of the lines. The inputs that name private work (a branch, a test, a port) are read from the event and masked, a branch is checked out by its commit. The details - the full run log of the fetch, the lines and the output of the tests, the report of a build - are files in the private 13Z0/upstream-issues and 13Z0/runs.

License: [BSD-2-Clause](LICENSE).
