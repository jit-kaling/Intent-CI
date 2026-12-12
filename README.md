# Intent-CI

Public CI infrastructure for the private Intent programming-language repository.

## Repository boundary

- `Intent` remains **Private** and is the source of truth.
- `Intent-CI` is **Public** and contains workflow definitions and CI documentation only.
- Private source is checked out temporarily by a GitHub-hosted runner using a short-lived GitHub App installation token.
- Do not commit, upload, cache, publish, or print private source files in this repository or its workflow logs.

## Current status

- [x] Public repository created.
- [x] Ubuntu hosted-runner probe passed.
- [x] Windows hosted-runner probe passed.
- [x] Manual private-source checkout workflow added.
- [x] Checkout uses a repository-scoped, read-only GitHub App token.
- [ ] Register and install the GitHub App.
- [ ] Configure the App Client ID variable and private-key secret.
- [ ] Run the private-source checkout test.
- [ ] Add the full compiler, standard-library, Native / LLVM, Windows, and A01 test jobs.

Probe run: https://github.com/jit-kaling/Intent-CI/actions/runs/49001946860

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

## Planned validation

After private checkout is verified, migrate the existing test commands from the private repository's workflows:

- Compiler: `go test ./internal/compiler -count=1`, `go test ./... -count=1`, `go vet ./...`.
- Architecture and documentation guards.
- IntentStd Native tests and LLVM Iterable / Graph / Tree tests.
- Windows x64 Native / LLVM PE tests and Windows-target cross-builds.
- A01 Stage 0 self-hosting smoke test.

The source repository's current workflow files remain authoritative for exact commands. Do not claim a test passed until a runner-backed job has executed it successfully.
