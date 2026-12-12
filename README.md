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
- [x] Automatic dispatcher workflow added to Intent main/develop and active work/a01 branches.
- [ ] Create and install the separate Intent-CI Dispatcher App.
- [ ] Add dispatcher Client ID and private key to Intent Actions.
- [ ] Verify an automatic dispatch from Intent to Intent-CI.

Private checkout verification: https://github.com/jit-kaling/Intent-CI/actions/runs/49008823937

Full validation (all 3 jobs passed): https://github.com/jit-kaling/Intent-CI/actions/runs/49009356268

## Running CI

Open [Intent Full Validation](https://github.com/jit-kaling/Intent-CI/actions/workflows/full-validation.yml), choose **Run workflow**, and enter the private Intent branch, tag, or commit. The default is `develop`.

The workflow runs three independent jobs:

- **Linux full:** Go compiler tests, IntentStd Native tests, LLVM Iterable / Graph / Tree tests, Windows cross-build checks, IDE web tests, documentation guards, architecture guard, and runtime synchronization.
- **Windows compiler:** Native / LLVM PE execution, Windows-target compiler tests, platform-independent Go tests, static analysis, and architecture guard.
- **A01 Stage 0:** host compiler tests and the self-hosting regression smoke suite.

The workflow is manual-only for arbitrary source refs. A push to `main` that changes this workflow file also runs the validation suite. Public pull requests do not receive the private-source credential.

## Automatic cross-repository dispatch

The private `Intent` repository now contains `.github/workflows/dispatch-intent-ci.yml` on `main`, `develop`, the active `work/*` branches, and the current `a01/*` branch.

It dispatches the exact source commit SHA to `full-validation.yml` in this public repository:

- Pushes to `main`, `develop`, `work/**`, and `a01/**`.
- Pull requests targeting `main` or `develop` (opened, reopened, marked ready, and updated).
- Same-repository pull requests only; fork pull requests are skipped because they do not receive the dispatcher credential.
- Pull request dispatch uses `pull_request_target`, but the workflow never checks out or executes pull-request code. It only reads the event's branch, PR number, and head SHA before dispatching the validation workflow.

A separate GitHub App is required so the existing read-only source-reader App does not gain workflow-write permissions.

### 1. Register the dispatcher GitHub App

Create a second GitHub App named `Intent-CI Dispatcher`:

- Homepage URL: `https://github.com/jit-kaling/Intent-CI`
- Webhook: disabled
- Repository permissions:
  - Actions: **Read and write**
  - All other permissions: **No access** (Metadata read is required/default)
- Installation target: **Only on this account**

### 2. Install it on Intent-CI only

Install the dispatcher App on `jit-kaling` and choose **Only select repositories**. Select only `Intent-CI`; do not select the private `Intent` repository.

### 3. Store its credentials in the private Intent repository

Open [Intent Actions Variables](https://github.com/jit-kaling/Intent/settings/variables/actions) and add:

- Variable: `INTENT_CI_DISPATCH_APP_CLIENT_ID`
- Value: the dispatcher App's Client ID

Open [Intent Actions Secrets](https://github.com/jit-kaling/Intent/settings/secrets/actions) and add:

- Secret: `INTENT_CI_DISPATCH_APP_PRIVATE_KEY`
- Value: the complete contents of the dispatcher App's PEM private-key file

The dispatcher App is installed only on `Intent-CI` and cannot read or modify the private source repository. Its short-lived token is restricted to `Intent-CI` and Actions: write. The existing source-reader App remains restricted to reading `Intent`.

### 4. Verify the first dispatch

After configuring the variable and secret, open [Dispatch Intent-CI](https://github.com/jit-kaling/Intent/actions/workflows/dispatch-intent-ci.yml), select the `main` branch, and run it with ref `develop`.

Then verify that a new `Intent Full Validation` run appears in this repository and checks out the requested Intent commit SHA.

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

- Private-source checkout is manual-only; it is not triggered by public pull requests or arbitrary pushes.
- Install the App on only the private `Intent` repository.
- Grant only `Contents: Read` (plus GitHub's required Metadata read permission).
- Do not upload private source as an Actions artifact or publish build outputs containing source.
- Do not echo environment variables, secrets, or source contents.
- Do not execute code from untrusted public pull requests in a job that has access to the private-source credential.
- Only trusted maintainers should be able to modify or dispatch secret-bearing workflows.
- Review workflow changes before running the private-source checkout workflow.
