# jess-vibe-check: instructions for Claude

What this is and how it works are in `README.md`. This repo is public: no secrets or private client details.

## Change workflow
1. One branch and one pull request per change. Never push to `main`.
2. Run the checks listed in `AGENTS.md` and update the README when behavior changes.
3. **Review handoff** (the owner starts none of this):
   a. When the pull request opens, Claude subscribes to it. Codex then reviews by itself, using `AGENTS.md` and `SECURITY.md`. This runs from the automatic review setting in the owner's Codex account, not from a workflow in this repo.
   b. If Codex has not started after about 20 minutes, or says its review failed, Claude comments `@codex review`. If that fails too, a separate Claude session reviews the diff and the owner is told Codex did not run.
   c. Claude checks each finding, then fixes it (with a test where there are tests) or replies on the pull request with why it is wrong.
   d. At most two Codex rounds. Anything minor left after that becomes a backlog issue.
   e. **Final Claude review:** read the whole diff again, confirm every finding is answered, run the checks, and check that the docs and pull request text match the change. Record the result in the pull request description, then tell the owner it is ready.
4. Merge only when the owner says "merge it".
