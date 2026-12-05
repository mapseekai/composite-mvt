# Automated review

The hosted workflows run public-repository checks; they do not contain private governance documents or credentials.

- PR Review runs on opened, synchronized, reopened and ready-for-review pull requests. All PRs run deterministic checks and record the results.
- Release Review is a manual candidate check and a reusable workflow called by Publish. It never publishes. The candidate must be an exact commit SHA.
- Publish runs Release Review before requesting crates.io OIDC credentials or creating a GitHub Release. The publish job checks out the reviewed SHA, verifies the package version, and confirms the remote tag still resolves to that SHA before requesting credentials. It preserves the existing trusted publishing workflow identity.
- Hosted AI review is not part of the PR or release workflows. Perform AI-assisted or independent review separately under the current engineering standards; record and verify any required governance evidence in Notion/Linear.
- Enable branch protection only after observing real successful and failing runs. Require PR checks on all PRs. Do not use pull_request_target to run untrusted code with secrets.
- Link remediation PRs to existing Linear issues in the PR description using contributing references (e.g. "Updates ISSUE-123"), then complete each issue only after its acceptance checks and audit record are verified. This repository does not configure the external Linear workspace's integration.
- No workflow automatically approves or merges a PR. The Publish workflow intentionally retains its existing tag-triggered release behavior after successful gates. Do not create a release tag merely to test the workflow; use Release Review first.
