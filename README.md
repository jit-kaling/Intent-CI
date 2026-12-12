# Intent-CI

Public CI infrastructure for the private Intent programming-language repository.

## Repository boundary

- `Intent` remains **Private** and is the source of truth.
- `Intent-CI` is **Public** and contains only workflow definitions and CI documentation.
- Private source is checked out temporarily by a GitHub-hosted runner using a read-only Deploy Key.
- Do not commit, upload, cache, publish, or print private source files in this repository or its workflow logs.

## Current status

- [x] Public repository created.
- [x] Ubuntu hosted-runner probe passed.
- [x] Windows hosted-runner probe passed.
- [x] Manual private-source checkout workflow added.
- [ ] Configure the read-only Deploy Key and Actions secret.
- [ ] Run the private-source checkout test.
- [ ] Add the full compiler, standard-library, Native / LLVM, Windows, and A01 test jobs.

Probe run: https://github.com/jit-kaling/Intent-CI/actions/runs/49001946860

## One-time private source authorization

This step is required because a GitHub Actions runner in this public repository does not inherit the ChatGPT GitHub connector's private-repository access.

1. On a trusted computer, generate a dedicated SSH key pair:

   ```powershell
   ssh-keygen -t ed25519 -C "Intent-CI read-only" -f "$env:USERPROFILE\.ssh\intent-ci-readonly"
   ```

   Do not set a passphrase, because the key is used non-interactively by Actions. Do not upload or commit either file to a repository.

2. Open the private source repository's Deploy Keys page:

   https://github.com/jit-kaling/Intent/settings/keys

   Add a Deploy Key:
   - Title: `Intent-CI read-only`
   - Key: the complete contents of `intent-ci-readonly.pub`
   - **Leave “Allow write access” unchecked.**

3. Open the public CI repository's Actions Secrets page:

   https://github.com/jit-kaling/Intent-CI/settings/secrets/actions

   Create a repository secret:
   - Name: `INTENT_READONLY_SSH_KEY`
   - Value: the complete contents of the private `intent-ci-readonly` file.

4. Run the workflow **Private Intent Source Access** manually:
   - https://github.com/jit-kaling/Intent-CI/actions/workflows/private-source-access.yml
   - Select ref `develop`.
   - Confirm both Ubuntu and Windows jobs finish successfully and print `PRIVATE_SOURCE_CHECKOUT_OK`.

Never paste the private key into chat, an issue, a pull request, a commit, or a workflow log.

## Security rules

- Private-source checkout is manual-only; it is not triggered by public pull requests or arbitrary pushes.
- The Deploy Key must be read-only and scoped only to `jit-kaling/Intent`.
- Checkout uses `persist-credentials: false`.
- Do not upload private source as an Actions artifact or publish build outputs containing source.
- Do not echo environment variables, secrets, SSH material, or source contents.
- Do not execute code from untrusted public pull requests in a job that has access to the private-source secret.
- Only trusted maintainers should be able to modify or dispatch secret-bearing workflows.

## Planned validation

After private checkout is verified, migrate the existing test commands from the private repository's workflows:

- Compiler: `go test ./internal/compiler -count=1`, `go test ./... -count=1`, `go vet ./...`.
- Architecture and documentation guards.
- IntentStd Native tests and LLVM Iterable / Graph / Tree tests.
- Windows x64 Native / LLVM PE tests and Windows-target cross-builds.
- A01 Stage 0 self-hosting smoke test.

The source repository's current workflow files remain authoritative for exact commands. Do not claim a test passed until a runner-backed job has executed it successfully.
