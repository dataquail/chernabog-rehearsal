# Rehearsal

This repo is where chernabog's flows are rehearsed. Its issues and pull requests are made by those rehearsals, so don't expect them to describe real work. A rehearsal starts when an issue here is labelled `auto:ship` or `auto:eligible`. A run job on GitHub Actions ends while its pull request's CI runs, and a finished CI run starts the next job. This behaviour comes from dataquail/chernabog#513.


## How the flows run

Every flow runs on GitHub Actions as one of two GitHub Apps (dataquail/chernabog#477, #185). **chernabog-author** implements issues, addresses reviews and merges approved `auto:ship` pull requests (the `land` flow). **chernabog-review** reviews them. The reviewer reports its review as the `chernabog review` check, which `main` requires. A pull request a person opens is reviewed only when it carries the `chernabog:review` label.
