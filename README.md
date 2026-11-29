# upstream-fetch

Snapshot and mirror of upstream issues and pull requests for the [13Z0](https://13z0.com) project, run on the GitHub-hosted runners of this public repository.

- Triggers: `schedule` and `workflow_dispatch` only. No `pull_request`, `pull_request_target` or `issue_comment`: a pull request from outside never runs here and never sees a secret.
- The scripts live in the private 13Z0/13Z0 and are checked out at run time; the data goes to the private 13Z0/upstream-issues. This repository holds only the workflows, this README and the license.
- The public log carries totals only: upstreams, requests and errors per job. The full run log is a file in 13Z0/upstream-issues.

License: [BSD-2-Clause](LICENSE).
