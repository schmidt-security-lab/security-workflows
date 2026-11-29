# security-workflows
Reusable security workflows with informational Trivy dependency scanning.

## Included workflow

`.github/workflows/trivy.yml` scans the caller's checked-out repository with Trivy in filesystem mode. It reports known dependency vulnerabilities, including those without a fix. It does not perform a CodeQL-style source-code analysis or an active DAST test.

- All severity levels are included.
- Vulnerability findings do not fail the scan (`exit-code: '0'`). Setup, network, report, and execution errors can still fail a run.
- A SARIF report is always uploaded as an Actions artifact and retained for 14 days.
- The Actions summary shows the finding count.
- Code Scanning publication is optional (`publish-sarif`, default `false`). Enable it only when the caller is eligible for Code Scanning and can grant `security-events: write`.
- No personal access token or inherited application secrets are required.
- Trivy Action is pinned to a commit and the scanner is pinned to a version. Review updates before changing either pin.

## Use from another repository

1. Confirm that the caller is a private repository in `schmidt-security-lab`.
2. In this repository, open **Settings > Actions > General > Access** and explicitly allow access from repositories in the same organization. This access setting has not been enabled automatically.
3. Copy `examples/trivy-caller.yml` into the caller's `.github/workflows/trivy.yml`.
4. Open a pull request and inspect its Actions run, summary, and report artifact.
5. If Code Scanning is available, set `publish-sarif: true` in the caller. Results are published in the caller repository, not here.

The example uses `@main` for a moving central policy. Consumers requiring reviewed, immutable updates should replace it with a reviewed commit SHA.

## Private repository access limitation

This central repository is private and owned by `schmidt-security-lab`. GitHub supports sharing its reusable workflows with other private repositories in that organization after the Actions access setting is enabled. Public callers can only use reusable workflows stored in public repositories, so the public `schmidt-security-lab/scanner-instrument-store` repository still cannot call this private workflow directly.

Supporting the public scanner requires a separate visibility or integration decision. The central repository was transferred from `aeroschmidt` to `schmidt-security-lab`; no application repository has been modified or made private. GitHub Actions does not follow reusable-workflow redirects, so callers must use the current `schmidt-security-lab/security-workflows` path.

## Manual verification

Open **Actions > Reusable Trivy Dependency Scan > Run workflow**. Leave Code Scanning publication off for a basic smoke test. A run in this central repository scans this repository itself; it does not scan the Instrument Store application. An empty dependency report here is expected and is not evidence about the application's security.

## Maven coverage

For Maven, Trivy reads `pom.xml` and resolves supported dependency scopes. Test-scoped and optional dependencies are not currently analyzed in this mode. The `target` directory is excluded to keep the initial scan focused on manifests. A separate packaged-JAR or container scan can be added after its scope is agreed.

This repository does not add merge rules. Existing caller rulesets can still impose their own requirements, including on uploaded Code Scanning results.

## Official references

- [Reuse workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
- [Share workflows with your organization](https://docs.github.com/en/actions/how-tos/reuse-automations/share-with-your-organization)
- [Trivy GitHub Action](https://github.com/aquasecurity/trivy-action)
- [Trivy Java coverage](https://www.trivy.dev/docs/latest/coverage/language/java/)
