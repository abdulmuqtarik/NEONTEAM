# Foundation review notes

This is a proposed foundation patch. Review before merging.

1. The repository README currently identifies a ZIAM Mint R5.3.9 playback-backend candidate. Confirm whether that content belongs in this public community repository. Do not overwrite or delete product code without reviewing the complete Git history and working tree.
2. This patch deliberately does not include a blanket LICENSE. Decide licensing policy first; see LICENSING.md.
3. GOVERNANCE.md is a founding proposal, not a claim that a council, mentors or maintainers have already been appointed.
4. CODEOWNERS initially names @abdulmuqtarik as repository owner. Update it when project maintainers are formally appointed.
5. Configure GitHub rulesets to protect main: require pull requests, require at least one approval, dismiss stale approvals after new commits, require status checks once CI exists, block force pushes and deletion, and restrict bypass to a documented emergency administrator process.
6. Do not give minors write access to production repositories or infrastructure.
7. Run a secret scan and review all repository history before publishing additional material.
