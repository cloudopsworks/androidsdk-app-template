<!--
##
# (c) 2021-2026
#     Cloud Ops Works LLC - https://cloudops.works/
#     Find us on:
#       GitHub: https://github.com/cloudopsworks
#       WebSite: https://cloudops.works
#     Distributed Under Apache v2.0 License
#
-->

# Android SDK App Template

## Agent command policy

Use the Tronador CLI (`tronador-cli`, executable `tronador`) directly for
project setup, documentation, template upgrades, and version operations:

- Run `tronador readme build` to render README output. If committed target/dependency
  documentation also needs refresh, run `tronador docs targets` first.
- Use `tronador versions` for branch and version workflows. Before starting a
  feature, verify that the active GitVersion configuration declares the intended
  `# Agents: WayOfWork=...` policy. Missing or contradictory metadata blocks a
  release, except for the verified template source described under [Release Workflow](#release-workflow--use-cw-release).
  `tronador versions feature start "<slug>"` starts from `develop` for GitFlow and
  from the configured primary branch for GitHub Flow or trunk-based development.
  Use the matching `publish` and `finish` subcommands, and use
  `tronador versions tag --publish` when creating and publishing a version tag.
- For destructive cleanup after a verified merge, use
  `tronador versions feature purge ... --allow-network`,
  `tronador versions hotfix purge ... --allow-network`, or
  `tronador versions release purge ... --allow-network`. Fail closed if the
  WayOfWork policy, merge evidence, authentication, or remote state is missing or
  contradictory; do not fall back to Make. For a GitFlow release merged into
  `support/*`, the release must also be back-integrated into `develop` before purge;
  otherwise Tronador intentionally refuses deletion. CI jobs must install the CLI first with
  `uses: cloudopsworks/install-tronador-cli@v1`.
- Run `tronador project version --generate --yes` only after verified GitHub-template
  or source-owner policy explicitly makes `_VERSION` writable. When authorized, the
  command only writes the guarded file; review, stage, and commit it through the normal
  feature-branch and pull-request flow. In downstream implementations `_VERSION` remains
  a protected template marker; marker presence or inherited prose never grants authority.

This repository is the **CloudOps Works Android SDK application template** for bootstrapping a new Android application with a Gradle/Kotlin DSL project, GitHub Actions workflows, and CloudOps Works CI/CD delivery wiring already in place.

Use this template when you want a repository that already includes:

- an Android Gradle build pipeline (Kotlin DSL) producing APK/AAB artifacts
- CloudOps Works CI/CD configuration under `.cloudopsworks/`
- GitHub Actions workflows for PR validation, main builds, device testing, and cleanup
- deployment templates for AWS Device Farm and GCP Firebase Test Lab
- Dual GitVersion presets (GitFlow and GitHub Flow)
- optional security scanning via Snyk, Semgrep, and SonarQube

---

## What gets generated from this template

### Application scaffold
- `app/` — Android application module (Kotlin)
- `buildscripts/` — shared Gradle build logic and convention plugins
- `build.gradle.kts` — root Gradle build file
- `settings.gradle.kts` — module declarations and plugin management
- `gradle.properties` — Gradle JVM and build flags
- `gradlew` / `gradlew.bat` — Gradle wrapper scripts
- `spotless/` — code style and formatting configuration
- `Makefile` — legacy compatibility file; use `tronador versions` for version operations

### Delivery scaffold
- `.cloudopsworks/cloudopsworks-ci.yaml` — repository governance and deployment routing
- `.cloudopsworks/vars/inputs-global.yaml` — global Android SDK config, cloud target, security toggles
- `.cloudopsworks/vars/inputs-ANDROID-ENV.yaml` — per-environment Android build and device configuration
- `.cloudopsworks/vars/preview/` — preview environment configuration fragments
- `.cloudopsworks/_VERSION` — template version tracked by release automation
- `.cloudopsworks/gitversion_gitflow.yaml` — GitFlow reference configuration
- `.cloudopsworks/gitversion_githubflow.yaml` — GitHub Flow reference configuration
- `.github/workflows/` — reusable CI/CD orchestration

---

## Artifact packaging

The default `zipGlobs` (files to package) and `excludeGlobs` (files to leave out)
have moved to [`cloudopsworks/blueprints/artifacts/config/androidsdk.yaml`](https://github.com/cloudopsworks/blueprints/blob/v5.10/artifacts/config/androidsdk.yaml).
Remove both keys from `.cloudopsworks/cloudopsworks-ci.yaml`. To add project-specific
patterns, set either key as a top-level list in `.cloudopsworks/vars/inputs-global.yaml`.
Each list is merged with its blueprint defaults; omit both to use the defaults unchanged.

## Recommended bootstrap flow

### 1. Create a repository from this template
Create a new repository from `cloudopsworks/androidsdk-app-template`, then clone it locally.

### 2. Initialize the project metadata
Install Tronador CLI v0.5.0 or newer and GitHub CLI, then authenticate `gh`
(`gh auth status` must succeed). The Android profile uses GitHub only to resolve
the repository owner, so network access must be explicit:

```bash
tronador project init --allow-network
```

This validates the owner lookup; it does not rename the Android project or write
its version. Set `rootProject.name`, `applicationId`, and related Android metadata
manually, then run `tronador project version` to generate the GitVersion-derived
version metadata.

### 3. Replace the sample Android application
The template includes a JetSnack sample app so the build pipeline works immediately. Replace it with your actual Android project:

- update `app/build.gradle.kts` — set `applicationId`, `compileSdk`, `targetSdk`, `minSdk`, signing config
- update `settings.gradle.kts` — set `rootProject.name` and list real modules
- update `gradle.properties` — set project-specific flags
- replace the `app/` source code with your real application code

### 4. Choose a branching model
Two GitVersion presets are included. Copy the one matching your strategy:

```bash
# For GitFlow (develop, feature/*, release/*, hotfix/*)
cp .cloudopsworks/gitversion_gitflow.yaml .cloudopsworks/gitversion.yaml

# For GitHub Flow (main/master, short-lived feature branches)
cp .cloudopsworks/gitversion_githubflow.yaml .cloudopsworks/gitversion.yaml
```

### 5. Configure CloudOps Works settings
Update `.cloudopsworks/cloudopsworks-ci.yaml`:
- `branchProtection` — enable/disable branch protection
- `gitFlow.enabled` — set to `true` for GitFlow
- `requiredReviewers`, `reviewers`, `owners`, `contributors` — governance
- `cd.deployments` — branch/tag to environment mapping

### 6. Configure environment inputs
Set these values in `.cloudopsworks/vars/inputs-global.yaml` before the first pipeline run:
- `organization_name`
- `organization_unit`
- `environment_name`
- `repository_owner`
- `cloud` — `aws` or `gcp`
- `cloud_type` — `device-farm` (AWS) or `firebase-test-lab` (GCP)
- `android.version` — Android SDK command-line tools version number
- `android.sdks` — list of Android API levels to install
- `android.destinations` — emulator/device targets for local runs

### 7. Configure per-environment inputs
Fill in `.cloudopsworks/vars/inputs-ANDROID-ENV.yaml` for each environment:
- `environment` — target environment label
- `android.configuration` — `Debug` or `Release`
- For AWS Device Farm: uncomment and fill the `aws` block
- For GCP Firebase Test Lab: uncomment and fill the `gcp` block

---

## Deployment targets

**Azure and DigitalOcean are not supported for mobile device testing.** CloudOps
Works runs device tests on AWS Device Farm or GCP Firebase Test Lab. This does
not affect local tests, signing, or binary publication. Keep `disable_deploy: true`
in environments that only build the binary. Azure and DigitalOcean mobile previews are also
unsupported; keep `preview.enabled: false` for those clouds.

### AWS Device Farm
Use the `aws` block in `inputs-ANDROID-ENV.yaml`.

Key fields:
- `aws.region` — must be `us-west-2` (Device Farm requirement)
- `aws.device_farm_name` — name of the Device Farm project
- `aws.device_farm_pool` — device pool (or specify `aws.device` individually)
- `aws.test_script_path` — path to test artifacts
- `aws.test_script_type` — test framework type (e.g., `INSTRUMENTATION_TEST_PACKAGE`)

To discover available devices:
```bash
aws devicefarm list-devices --region us-west-2
```

### GCP Firebase Test Lab

Configure `DEPLOY_GCP_CREDENTIALS` as the GitHub Actions secret for the main
deployment and manual environment destroy and unlock workflows. Pull request
preview creation and teardown read `PREVIEW_GCP_CREDENTIALS` instead. Both
paths pass the selected secret to Blueprint as `gcp_credentials`; the action
input and the `GOOGLE_CREDENTIALS` runtime environment variable are not GitHub
secret names.

Use the `gcp` block in `inputs-ANDROID-ENV.yaml`.

Key fields:
- `gcp.project_id` — GCP project ID hosting Firebase Test Lab
- `gcp.region` — GCP region
- `gcp.devices` — list of `model_id`, `version_id`, `locale_id`, `orientation` entries
- `gcp.test_lab_bucket` — GCS bucket for test results
- `gcp.test_script_type` — test type: `robo`, `instrumentation`, or `game-loop`

To discover available Android devices:
```bash
gcloud firebase test android models list
```

---

## GitHub Actions workflow model

Key workflows in this template:

- `main-build.yml` — full Gradle build, artifact upload, GitVersion tagging on branch/tag events
- `pr-build.yml` — PR validation: lint, compile, unit test, security scan
- `deploy.yml` — dispatched per environment; runs the test suite against real devices
- `scan.yml` — periodic security and dependency scanning
- `automerge.yml` — auto-merge approved dependency-update PRs
- `pr-close.yaml` — preview environment cleanup when a PR closes
- `jira-integration.yml` — Jira ticket transitions on release events
- `environment-destroy.yml` / `environment-unlock.yml` — environment lifecycle operations

---

## Minimum checklist before first release

- [ ] Replace the JetSnack sample with the real Android application source
- [ ] Set `applicationId`, `compileSdk`, `targetSdk`, and signing config in `app/build.gradle.kts`
- [ ] Choose a GitVersion preset and copy it to `.cloudopsworks/gitversion.yaml`
- [ ] Replace all placeholders in `inputs-global.yaml` (`ORG_NAME`, `ORG_UNIT`, `ENV_NAME`, `REPO_OWNER`)
- [ ] Set real `cloud` and `cloud_type` values in `inputs-global.yaml`
- [ ] Fill in `inputs-ANDROID-ENV.yaml` with real environment, device, and cloud values
- [ ] Configure GitHub environment secrets for each deployment environment
- [ ] Update `README.md` to describe the actual application
- [ ] CI passes on a pull request to main/master

---

## Notes

- `.omx/`, `.claude/`, `.opencode/`, and similar agent/tooling directories are intentionally ignored and are not part of the application template contract.
- The template is designed for CloudOps Works blueprint-backed automation; if you remove that integration, also prune the related workflows and `.cloudopsworks/` configuration.

---

## Upgrading from the Template

Repositories derived from this template stay in sync with upstream releases using the
`tronador repos upgrade` command family. An agent asked to "upgrade", "update from template",
"sync with template", "apply template changes", or "bump template version" should use
these commands — never fetch or apply template changes manually.

### Available upgrade commands

| Target | When to use |
|---|---|
| `tronador repos upgrade` | **Default — patch upgrade.** Pulls the latest patch within the **same minor version**. No breaking changes. Use for routine maintenance. |
| `tronador repos upgrade major` | Pulls the latest release within the **same major version**. May include workflow-level changes. |
| `tronador repos upgrade master` | Pulls from the template's `master` branch tip. Use only when explicitly asked to track the latest unreleased template state. |
| `tronador repos upgrade develop` | Pulls from the template's `develop` branch. Use only for pre-release or preview upgrades. |
| `tronador repos available` | Lists the latest available patch and major versions without modifying anything. Run this first to see what is available. |

### Upgrade workflow for agents

1. Run `tronador repos available` to see the current and latest available versions.
2. Choose the appropriate command (default: `tronador repos upgrade` for a routine patch upgrade).
3. Review the diff — the upgrade overwrites `.github/workflows/` and selected `.cloudopsworks/` metadata; application source files are never touched.
4. Commit the result with: `chore: upgrade from <template-name> <old-version> → <new-version> +semver: patch`
5. Use `/cw-release` to create and merge the hotfix PR (see [Release Workflow — use `cw-release`](#release-workflow--use-cw-release)).

> **Note:** `Makefile`, `.github/`, `.cloudopsworks/labeler.yml`,
> and `.cloudopsworks/LICENSE` are owned by the template and will be overwritten on every upgrade.
> Do not edit these files manually in derived repositories.

---

## AI-assisted upgrade of `.cloudopsworks/vars` configuration files

This section is a machine-readable protocol for AI agents performing a seamless, non-destructive upgrade of all configuration files under `.cloudopsworks/vars/` when a new template version is released. Follow the steps below in order.

### Upgrade overview

The template version locked into this repository is recorded in `.cloudopsworks/_VERSION`. The canonical upstream source is the GitHub repository `cloudopsworks/androidsdk-app-template`, pinned to the tag that matches the content of `_VERSION`.

An upgrade merges new keys, updated comments, and structural changes from the upstream template into local files **without overwriting values the operator has already set**.

---

### Step 1 — determine current and target versions

1. Read `.cloudopsworks/_VERSION` to get the **current locked version** (e.g., `v1.4.15`).
2. The **target version** is either supplied by the operator or is the latest release tag on `cloudopsworks/androidsdk-app-template`.
3. Fetch any upstream file from GitHub using the pattern:
   ```
   https://raw.githubusercontent.com/cloudopsworks/androidsdk-app-template/<version>/<path>
   ```
   Example:
   ```
   https://raw.githubusercontent.com/cloudopsworks/androidsdk-app-template/v1.4.15/.cloudopsworks/vars/inputs-global.yaml
   ```

---

### Step 2 — identify the deployment type for each environment file

Each `inputs-<name>.yaml` file under `.cloudopsworks/vars/` maps to a specific upstream template. Determine the type using the following priority order:

**Priority 1 — `Agents:` header comment**

If the file contains an `# Agents:` line in its header block, read `cloud` and `cloud_type` directly from it:

```yaml
# Agents: cloud=aws ; cloud_type=device-farm
```

**Priority 2 — fallback to `inputs-global.yaml`**

If no `# Agents:` line is present, read the active `cloud` and `cloud_type` values from `.cloudopsworks/vars/inputs-global.yaml` and apply the mapping table below.

**`cloud` / `cloud_type` → upstream template file:**

| `cloud`  | `cloud_type`                    | Upstream template file         |
|----------|---------------------------------|--------------------------------|
| `aws`    | `device-farm`                   | `inputs-ANDROID-ENV.yaml`      |
| `gcp`    | `firebase-test-lab`             | `inputs-ANDROID-ENV.yaml`      |

`inputs-global.yaml` always maps to the upstream `inputs-global.yaml` regardless of cloud type.

---

### Step 3 — upgrade deployment target files

The deployment target files identified by the Step 2 mapping table — such as `inputs-KUBERNETES-ENV.yaml`, `inputs-LAMBDA-ENV.yaml`, `inputs-BEANSTALK-ENV.yaml`, `inputs-APPENGINE.yaml`, `inputs-CLOUDRUN.yaml`, `inputs-LIB-ENV.yaml`, and mobile equivalents such as `inputs-ANDROID-ENV.yaml` and `inputs-XCODE-ENV.yaml` — are **scaffolding templates**. They provide placeholder structures and documented examples, not finalized operator configuration.

**Do not merge these files. Overwrite them.**

Upgrade procedure for each deployment target file:

1. **Before overwriting** — inspect the local file and record any operator-configured values (keys that have been uncommented and set to non-placeholder values).
2. **Replace the file** — overwrite the local file entirely with the upstream template version.
3. **Re-apply operator values** — after overwriting, set each previously recorded operator-configured value at its corresponding key in the new file.
4. **Copy in absent files** — if a deployment target file is present in the upstream template but absent locally, copy it in from the upstream template as a new file.

---

### Step 4 — merge `inputs-global.yaml`

`inputs-global.yaml` requires special handling because it contains mandatory operator identity fields alongside a large body of optional commented-out sections.

Merge procedure:

1. **Retain the four mandatory identity fields** verbatim at the top of the file:
   ```yaml
   organization_name: "..."
   organization_unit: "..."
   environment_name: "..."
   repository_owner: "..."
   ```
2. **Retain `cloud` and `cloud_type`** exactly as the operator set them.
3. **For every optional commented-out section** in the upstream template, check the local file:
   - If the operator **has uncommented and configured it** — keep the operator's values; update only surrounding comment text if it changed upstream.
   - If the section **is still fully commented out locally** — replace the entire commented block with the upstream version, capturing any new fields or updated documentation within it.
4. **Append new optional sections** that appear in the upstream template but are entirely absent locally, in fully commented-out form, preserving their upstream position and comments.

---

### Step 5 — upgrade subdirectory files

Apply the merge rules from Step 4 to every file in the following subdirectories, matching each local file to its corresponding upstream file at the same relative path:

- `.cloudopsworks/vars/preview/inputs.yaml`
- `.cloudopsworks/vars/preview/values.yaml`

---

### Step 6 — verify the protected `_VERSION` marker

Do not write `.cloudopsworks/_VERSION` during a manual downstream merge. It is a protected template-generation marker and may change only through the repository's verified, authorized template-upgrade owner (for example `tronador repos upgrade`). After all merges are verified, confirm the authorized upgrade recorded the expected template version; otherwise leave the marker unchanged and report the mismatch.

---

### Upgrade invariants

An agent performing this upgrade must **never**:

- Overwrite a field the operator has explicitly set to a non-placeholder value.
- Remove a commented-out operator value without first reporting it.
- Change the YAML structure of any active (uncommented) operator section.
- Alter a file's opening description comment (`# This file contains...`) unless the upstream version changed it.
- Modify `.cloudopsworks/cloudopsworks-ci.yaml`, `gitversion_*.yaml`, or any file under `.github/workflows/` as part of a vars upgrade — those follow their own upgrade path.
- Hand-edit or stage `_VERSION`; only the verified, authorized template-upgrade owner may change it after the file merges are complete.

---

### Conflict resolution

When a merge cannot be resolved automatically (for example, the upstream template restructured a section that the operator has customized):

1. Emit a diff showing both the upstream template block and the local operator block side by side.
2. Pause and present the conflict to the operator, asking which version to keep or whether a manual merge is needed.
3. Never silently choose one side.

---

## Release Workflow — use `cw-release`

All releases **must** be performed using the `cw-release` skill from the CloudOps Works skill set. Do **not** create release branches, hotfix branches, version tags, or release PRs manually — the skill owns the full GitFlow-aware release lifecycle for this repository.

**Template source only:** When GitHub confirms the repository is the canonical
`cloudopsworks/androidsdk-app-template` template and `.cloudopsworks/gitversion.yaml`
is absent from the checkout, index and primary branch, release the template from
a feature branch based on `master`, using GitVersion defaults. Do not install a
preset just to release the template. For a patch, the branch calculation and
Tronador marker/tag previews must agree on the next patch after the last stable
release. After the PR merges, operator publication is permitted only if repository
Actions are disabled, no effective rules require checks, and no CI publisher owns
the release. If any condition changes, recheck release ownership before tagging.

This exception does not apply to generated applications or forks: select the
appropriate GitVersion preset there. It does not change their CI or their
`_VERSION` upgrade marker.

### When to invoke `cw-release`

Use it whenever you are asked to:
- Release, ship, or publish a new version (patch, minor, or major)
- Create a hotfix or patch release
- Create a release branch or feature-merge PR
- Tag and publish a version

### How to run it

In Claude Code (CLI, IDE extension, or web):

```
/cw-release
```

### What the skill does

1. Verifies the active GitVersion flow, or the canonical template-source exception above.
2. Reads the repo-local release policy from `.cloudopsworks/cloudopsworks-ci.yaml`.
3. Drives the shared `tronador` CLI / `gh` release path end-to-end.
4. Creates the correct branch, PR, tag, and GitHub Release in the right sequence.

> **Do not** run `git tag`, `gh release create`, or `tronador versions tag --publish` directly. Always let `cw-release` orchestrate these steps to keep version history and CI consistent.
