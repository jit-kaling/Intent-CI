# Intent-CI

Public CI infrastructure for the private Intent programming-language repository.

## Repository boundary

- `Intent` remains **Private** and is the source of truth.
- `Intent-CI` is **Public** and contains workflow definitions and CI documentation only.
- Private source is checked out temporarily by a GitHub-hosted runner using a short-lived GitHub App installation token.
- Do not commit, upload, cache, publish, or print private source files in this repository or its workflow logs.

## Current status

- [x] Public repository created; the private `Intent` repository remains private.
- [x] Ubuntu and Windows hosted-runner probes passed.
- [x] GitHub App installed with access restricted to `jit-kaling/Intent`.
- [x] Private source checkout succeeded on Ubuntu and Windows using a short-lived, read-only installation token.
- [x] Full validation workflow added: Linux compiler / IntentStd / LLVM / IDE, Windows Native / LLVM PE, and A01 Stage 0.
- [x] First full validation passed on Linux, Windows, and A01 Stage 0.
- [x] Single-App polling workflow added to Intent-CI.
- [x] First polling run successfully dispatched three validations.
- [x] Retired the private-runner dispatcher from the 16 branches where it was installed.
- [ ] Confirm recurring scheduled polling and the new validation runs.

Private checkout verification: https://github.com/jit-kaling/Intent-CI/actions/runs/49008823937

Full validation (all 3 jobs passed): https://github.com/jit-kaling/Intent-CI/actions/runs/49009356268

## Running CI

Open [Intent Full Validation](https://github.com/jit-kaling/Intent-CI/actions/workflows/full-validation.yml), choose **Run workflow**, and enter the private Intent branch, tag, or commit. The default is `develop`.

The workflow runs three independent jobs:

- **Linux full:** Go compiler tests, IntentStd Native tests, LLVM Iterable / Graph / Tree tests, Windows cross-build checks, IDE web tests, documentation guards, architecture guard, and runtime synchronization.
- **Windows compiler:** Native / LLVM PE execution, Windows-target compiler tests, platform-independent Go tests, static analysis, and architecture guard.
- **A01 Stage 0:** host compiler tests and the self-hosting regression smoke suite.

Full validation accepts manual requests or requests from the polling workflow. Use a trusted source revision. The public CI main branch is the only intended execution entry point.

## Automatic source polling (single App)

[Detect Intent Updates](https://github.com/jit-kaling/Intent-CI/actions/workflows/poll-intent.yml) runs every five minutes (minute 3, 8, 13, etc.), on manual dispatch, and when the polling workflow changes on main.

The existing Source Reader App queries the private repository's branch heads with Contents: Read. The public repository's own temporary GITHUB_TOKEN (Actions: Write, confined to the polling workflow) dispatches full validation using exact source commit SHAs.

- Monitors main, develop, and work/, feature/, fix/, a01/, and docs/ branches; excludes the retired runner probe branch.
- Prioritizes integration branches and current language-stabilization branches.
- Deduplicates commit SHAs against recent validation history (up to 1,000 runs) and limits concurrent validation workflows to three per polling cycle.
- A failed revision can be retried manually; a newer head is evaluated automatically.
- Intermediate commits between polls may be skipped. Scheduled events may be delayed or disabled by GitHub after 60 days of public-repository inactivity.
- No second App, private-repository runner, or additional credential is required for polling.
- Native GitHub PR checks/status reporting and private diagnostic delivery are not yet integrated.

First successful polling run: https://github.com/jit-kaling/Intent-CI/actions/runs/49025958622

## One-time GitHub App authorization

A GitHub Actions runner does not inherit the ChatGPT GitHub connector's private-repository access. The following one-time setup gives this workflow narrowly scoped, temporary read access without an SSH Deploy Key or personal access token.

### 1. Register the GitHub App

Open [New GitHub App](https://github.com/settings/apps/new) and use:

- **GitHub App name:** `Intent-CI Private Source Reader` (or another globally unique name)
- **Homepage URL:** `https://github.com/jit-kaling/Intent-CI`
- **Webhook:** disable Active
- **Repository permissions:**
  - Contents: **Read-only**
  - Metadata: Read-only (required/default)
  - All other permissions: No access
- **Where can this GitHub App be installed?** Only on this account

Create the App. On its settings page, copy the **Client ID** and generate a **Private key**. Keep the private-key file private; never paste it into chat, issues, pull requests, or commits.

### 2. Install the App on only the Intent repository

Open the App's **Install App** page:

1. Select account `jit-kaling`.
2. Choose **Only select repositories**.
3. Select only `Intent`.
4. Install the App.

Do not grant access to all repositories.

### 3. Configure Intent-CI variables and secrets

Open [Intent-CI Actions Variables](https://github.com/jit-kaling/Intent-CI/settings/variables/actions) and add:

- Variable name: `INTENT_CI_APP_CLIENT_ID`
- Value: the App's Client ID

Open [Intent-CI Actions Secrets](https://github.com/jit-kaling/Intent-CI/settings/secrets/actions) and add:

- Secret name: `INTENT_CI_APP_PRIVATE_KEY`
- Value: the complete contents of the downloaded App private-key PEM file

Never share the private key. The Client ID is an identifier; the private key is the credential.

### 4. Run the private-source checkout test

Open [Private Intent Source Access](https://github.com/jit-kaling/Intent-CI/actions/workflows/private-source-access.yml):

1. Choose **Run workflow**.
2. Set ref to `develop`.
3. Run it.
4. Confirm both Ubuntu and Windows jobs finish successfully and print `PRIVATE_SOURCE_CHECKOUT_OK`.

The workflow uses `actions/create-github-app-token@v3`, scopes the installation token to repository `jit-kaling/Intent`, requests only `Contents: Read`, and checks out with `persist-credentials: false`. The installation token is short-lived and is revoked by the action after the job completes.

## Security rules

- Private-source checkout is initiated by trusted main-branch workflows; no public pull-request trigger is configured.
- Public run metadata includes source commit SHA and test step names. Normal test command output is suppressed; private diagnostic delivery is not implemented. This is not a guarantee against malicious source code or third-party actions disclosing data.
- Do not grant untrusted contributors write access to source branches or CI workflow definitions.
- Install the App on only the private `Intent` repository.
- Grant only `Contents: Read` (plus GitHub's required Metadata read permission).
- Do not upload private source as an Actions artifact or publish build outputs containing source.
- Do not echo environment variables, secrets, or source contents.
- Do not execute code from untrusted public pull requests in a job that has access to the private-source credential.
- Only trusted maintainers should be able to modify or dispatch secret-bearing workflows.
- Review workflow changes before running the private-source checkout workflow.
