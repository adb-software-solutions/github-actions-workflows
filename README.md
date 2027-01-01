# ADB GitHub Actions Workflows

Reusable GitHub Actions workflows for ADB Software Solutions repositories.

This repository is intentionally public. It contains workflow implementation only; credentials and application secret values remain in Infisical and are obtained at runtime through GitHub OIDC.

The goal is to keep application repositories declarative: the application owns **when** a workflow runs and the small amount of configuration that genuinely differs, while this repository owns the repeated CI/CD implementation.

## Conventions

The workflows are designed around the conventions used by current ADB projects:

- Python 3.12.
- Node.js 22 and pnpm.
- Repository-local `tools/lint` as the source of truth for linting.
- Django backends under `backend/`.
- Frontends commonly under `website/` or `auth-frontend/`.
- Docker images in the DigitalOcean Container Registry.
- Trivy filesystem/image scanning.
- Infisical machine identities authenticated with GitHub OIDC.
- Production deployment through `adb-software-solutions/adb-deploy` and `deploy_application.yml`.

These are defaults, not hard requirements. Inputs exist for genuine differences between repositories.

## Reusable workflows

| Workflow | Purpose |
| --- | --- |
| `lint.yml` | Prepare the standard Python/Node/shell toolchain and run the repository's own `tools/lint`. |
| `django-ci.yml` | Run Django tests with PostgreSQL and Valkey, produce coverage, and optionally upload it. |
| `frontend-ci.yml` | Install pnpm dependencies, run frontend tests, and build the frontend, optionally against a throwaway MongoDB (`mongo: true`). |
| `docker-build-push.yml` | Build one or more Docker images, authenticate to the ADB registry through Infisical, push, and scan them. Applications now build in `deploy-application.yml` instead. |
| `docker-build-ci.yml` | Build the same images as `docker-build-push.yml` without logging in to the registry or pushing, so pull requests prove their Dockerfiles still build. |
| `deploy-application.yml` | Build the application's images from the deploy commit (optional), then authenticate through OIDC, obtain deployment credentials/secrets from Infisical, and invoke `adb-deploy`. |
| `devcontainer-ci.yml` | Build a repository devcontainer as a CI smoke test. |
| `macos-app-release.yml` | For a pushed `v*` tag: build a macOS app, sign it with Developer ID, notarise it, and publish a GitHub release with a DMG and, for Sparkle apps, an update zip and `appcast.xml`. |
| `ios-app-release.yml` | For a pushed version tag: build an iOS or tvOS app, sign it for the App Store with the shared Apple Distribution certificate, and upload it to App Store Connect (TestFlight). |
| `android-app-release.yml` | For a pushed version tag: build a signed Android release APK with the upload key from Infisical, check its certificate and version, and publish a GitHub release with the APK. |
| `godot-ci.yml` | Import a Godot project on a headless runner and run its tests. |
| `godot-release.yml` | Build a Godot game for Windows, Linux and macOS and, for a pushed `v*` tag, sign and notarise the Mac app and publish them all as a GitHub release. |

## macOS app releases

`macos-app-release.yml` releases a Mac app from a version tag. The caller:

```yaml
name: Release

on:
  push:
    tags: ["v*"]

permissions:
  contents: write
  id-token: write

jobs:
  release:
    uses: adb-software-solutions/github-actions-workflows/.github/workflows/macos-app-release.yml@v1
    with:
      app-name: ExampleApp
      app-path: dist/ExampleApp.app
      build-command: scripts/build-app.sh --release
      infisical-identity-id: <app release identity>
      infisical-signing-project-id: <adb-apple-signing>
      infisical-application-project-id: <app project>
```

The build command gets `CODESIGN_IDENTITY` (the Developer ID identity from a temporary keychain), `VERSION` (the tag without its `v`) and `BUILD_NUMBER` (the commit count, so it always rises). It must sign every nested component inside out with `--options runtime --timestamp`. The workflow refuses a build without Developer ID, the hardened runtime or a timestamp, or whose `CFBundleShortVersionString` doesn't match the tag.

Then it notarises and staples the app, zips it for Sparkle, builds a DMG with an Applications link, signs, notarises and staples that, and writes a one-item `appcast.xml` signed with the app's EdDSA key (`sign_update` from the app's SwiftPM Sparkle artifact). The release is created as a draft, given its files, then published as latest, so `releases/latest/download/appcast.xml` never points at a release whose files aren't there yet. Tags with a pre-release suffix (`v1.2.0-beta.1`) become pre-releases, which Sparkle's latest feed ignores. If the release already exists (made by hand), the files are attached to it.

Infisical (env `prod`):

| Project | Path | Secrets |
| --- | --- | --- |
| `adb-apple-signing` (shared) | `/developer-id` | `DEVELOPER_ID_P12_BASE64`, `DEVELOPER_ID_P12_PASSWORD` |
| `adb-apple-signing` (shared) | `/app-store-connect` | `APP_STORE_CONNECT_KEY_ID`, `APP_STORE_CONNECT_ISSUER_ID`, `APP_STORE_CONNECT_PRIVATE_KEY_BASE64` (the `.p8`, base64) |
| the app's project | `/sparkle` | `SPARKLE_ED_PRIVATE_KEY` (from `generate_keys -x`) |

Each Mac app gets a release identity from adb-iac (`macos_release` on its project), bound to the app repository, `refs/tags/v*` and this workflow, with Viewer on the shared signing project and its own project.

Apps built somewhere else can skip the build here: `app-artifact` names an artifact from an earlier job in the same run, which is unpacked into `app-artifact/`, so the build command only has to unpack and sign it. `file-name` sets the start of the download names when `app-name` has spaces.

## Godot games

`godot-ci.yml` runs a project's tests:

```yaml
jobs:
  test:
    uses: adb-software-solutions/github-actions-workflows/.github/workflows/godot-ci.yml@<sha>
    with:
      godot-version: "4.8"
      test-command: tests/run.sh
      logs-path: logs/
```

`godot-release.yml` builds and releases the game:

```yaml
name: Release

on:
  push:
    tags: ["v*"]
  workflow_dispatch:

permissions:
  actions: write # deletes the build artifacts once they are on the release
  contents: write
  id-token: write

jobs:
  release:
    uses: adb-software-solutions/github-actions-workflows/.github/workflows/godot-release.yml@<sha>
    with:
      app-name: Example Game
      file-name: example-game
      godot-version: "4.8"
      infisical-identity-id: <game release identity>
      infisical-signing-project-id: <adb-apple-signing>
```

The game needs an `export_presets.cfg` with presets called `Windows`, `Linux` and `macOS` (inputs rename them; an empty name skips that platform). The macOS preset exports arm64, so the project needs `rendering/textures/vram_compression/import_etc2_astc=true`, and its `application/short_version` and `application/version` keys must be present, as the workflow fills them in from the tag and commit count.

All three platforms are exported on one Linux runner, and the Linux build is started headless to catch missing files. For a tag, the builds go on a draft release, `macos-app-release.yml` signs, notarises and adds the Mac DMG, and the release is published once everything is there. Run it on a branch (`workflow_dispatch`) to get unsigned builds as artifacts, kept for three days, without releasing anything. A release deletes its artifacts once it is published; if it fails, they stay for a day so the failed jobs can be re-run. Windows builds are not signed, so SmartScreen warns about them.

The game gets its release identity from adb-iac (`macos_release` on its project), the same as any Mac app: the signing job runs from `macos-app-release.yml`, which is what the identity is bound to. Games in C# or with native extensions would also need entitlements, which this doesn't support yet.

## iOS app releases

`ios-app-release.yml` uploads an iPhone/iPad or Apple TV app to App Store Connect from a version tag. The build then appears in TestFlight; submitting it for review stays a manual step. The caller:

```yaml
name: iOS Release

on:
  push:
    tags: ["ios-v*"]

permissions:
  contents: write
  id-token: write

jobs:
  release:
    uses: adb-software-solutions/github-actions-workflows/.github/workflows/ios-app-release.yml@<sha>
    with:
      app-name: ExampleApp
      bundle-id: com.example.app
      team-id: <Apple team ID>
      tag-prefix: ios-v
      project: ExampleApp.xcodeproj
      scheme: ExampleApp
      profiles: |
        com.example.app=APP_PROFILE_BASE64
        com.example.app.widgets=WIDGETS_PROFILE_BASE64
      infisical-identity-id: <app iOS release identity>
      infisical-signing-project-id: <adb-apple-signing>
      infisical-application-project-id: <app project>
```

The tag is `<tag-prefix>MAJOR.MINOR.PATCH`. It sets `MARKETING_VERSION`; `CURRENT_PROJECT_VERSION` is the commit count plus the run attempt (`120.1`), so it rises with each release and a re-run never repeats an uploaded build number. `prepare-command` runs first, for projects that generate their `.xcodeproj`.

The app is compiled before any credential is fetched, then signed when it is exported. An unsigned archive holds no entitlements, so an app with its own (associated domains, app groups, iCloud, push) must pass its file as `entitlements`; the signed app is checked for them. That covers the app itself, not its extensions.

For an Apple TV app set `platform: tvos` and use a tvOS App Store profile. An app on both platforms can call the workflow once for each from the same tag, with a matrix.

The workflow refuses a profile that has expired or belongs to another bundle ID, and an app whose signature, bundle ID, version or build number is wrong.

It also makes a GitHub release with notes, never marked latest: a Mac app in the same repository updates from `releases/latest`.

Infisical (env `prod`):

| Project | Path | Secrets |
| --- | --- | --- |
| `adb-apple-signing` (shared) | `/apple-distribution` | `APPLE_DISTRIBUTION_P12_BASE64`, `APPLE_DISTRIBUTION_P12_PASSWORD` |
| `adb-apple-signing` (shared) | `/app-store-connect` | As for macOS; the key needs the Developer role to upload |
| the app's project | `infisical-profiles-path` (default `/app-store`) | One App Store provisioning profile per bundle ID, base64, under the names given in `profiles` |

The certificate and profiles last a year. Each iOS app gets a release identity from adb-iac (`ios_release` on its project), bound to the app repository, its tag prefix and this workflow, with Viewer on the shared signing project and its own project.

## Android app releases

`android-app-release.yml` releases an Android app from a version tag. The caller:

```yaml
name: Android Release

on:
  push:
    tags: ["v*"]

permissions:
  contents: write
  id-token: write

jobs:
  release:
    uses: adb-software-solutions/github-actions-workflows/.github/workflows/android-app-release.yml@<sha>
    with:
      app-name: ExampleApp
      certificate-sha256: <SHA-256 of the upload certificate>
      infisical-identity-id: <app Android release identity>
      infisical-application-project-id: <project holding the upload key>
```

The tag is `<tag-prefix>MAJOR.MINOR.PATCH` (`tag-prefix` defaults to `v`; a repository with apps for several platforms can use `android-v`). The build command (default `./gradlew --no-daemon assembleRelease` in `working-directory`) gets `VERSION_NAME`, `VERSION_CODE` (`MAJOR*10000 + MINOR*100 + PATCH`, so it always rises; minor and patch stop at 99), `ANDROID_KEYSTORE_FILE`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` and `ANDROID_KEY_PASSWORD`, and the app's Gradle signing config reads them. The workflow refuses an APK not signed with `certificate-sha256`, or whose `versionCode`/`versionName` don't match the tag: Android won't update an app signed with a different key, so a missing key must never fall back to the debug one. The release is created as a draft, given `<app-name>-<version>.apk`, then published as latest.

Infisical (env `prod`, `infisical-signing-path`, default `/`): `ANDROID_KEYSTORE_BASE64` (the keystore, base64), `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` and, if it differs from the keystore password, `ANDROID_KEY_PASSWORD`. Keep the key in a project of its own: the app gets a release identity from adb-iac (`android_release` on that project), bound to the app repository, its tag prefix and this workflow, with Viewer on that project only.

## MongoDB in frontend CI

`frontend-ci.yml` with `mongo: true` starts a throwaway MongoDB before tests
and the build:
- it runs `mongo-image` (default `mongo:8.0`) as a single-node replica set,
  so transactions work, as Payload CMS needs;
- it is published on 127.0.0.1 only and has no authentication;
- it exports `DATABASE_URI=mongodb://127.0.0.1:27017/test?replicaSet=rs0`.

`mongo-database` and `mongo-uri-env` change the database and the variable
name. The exported URI takes precedence over the same key from Infisical:
callers that read their prod project on `main` (for build variables) would
otherwise hand tests the production database URI.

```yaml
  frontend:
    uses: adb-software-solutions/github-actions-workflows/.github/workflows/frontend-ci.yml@v1
    with:
      mongo: true
```

## Caller responsibility

Application repositories retain event and path filters. A normal caller should be deliberately small:

```yaml
name: Backend CI

on:
  push:
    branches: [main]
    paths:
      - "backend/**"
      - "Dockerfile.backend"
      - "tools/**"
  pull_request:
    paths:
      - "backend/**"
      - "Dockerfile.backend"
      - "tools/**"

jobs:
  lint:
    permissions:
      contents: read
    uses: adb-software-solutions/github-actions-workflows/.github/workflows/lint.yml@v1

  backend:
    permissions:
      contents: read
      id-token: write
    uses: adb-software-solutions/github-actions-workflows/.github/workflows/django-ci.yml@v1
    with:
      django-settings-module: creatorclerk.settings
```

Only jobs that actually authenticate with OIDC should receive `id-token: write`.

The shared workflows should never need individual secret values as inputs. Machine identity IDs and Infisical project IDs are identifiers rather than credentials and may safely be passed as workflow inputs or repository variables.

## OIDC and Infisical

Secret-bearing jobs authenticate to Infisical with GitHub OIDC and short-lived access tokens. The OIDC token remains tied to the **calling repository** even when the implementation comes from a reusable workflow.

A called workflow cannot use OIDC unless the caller grants `id-token: write`; the reusable workflow cannot elevate permissions removed by the caller.

Before a production application is onboarded, its Infisical OIDC binding should constrain the calling repository, event/ref, and `job_workflow_ref` for the approved reusable workflow release. That prevents an application identity from being reused through an arbitrary workflow implementation.

For pull requests from public repositories, secret-bearing jobs must not authenticate for fork PRs. The reusable workflows defensively avoid Infisical authentication for fork pull requests, but callers should also keep untrusted fork jobs secret-free and must not use `pull_request_target` to execute untrusted changes with secrets.

## Docker build values

`docker-build-push.yml` and `docker-build-ci.yml` can read selected values from an application's Infisical project for frontend/container builds. The `build-arg-keys` and `build-env-keys` mechanisms are intended for **non-sensitive build-time configuration** such as `NEXT_PUBLIC_*` values that happen to be centrally managed in Infisical.

Do not pass passwords, private keys, access tokens, database credentials, or other sensitive values as Docker build arguments or bake them into generated dotenv files. Docker build arguments and files copied into build layers can become visible in image metadata or history. A workload that genuinely needs a sensitive build-time credential should use a BuildKit secret-based mechanism instead.

Temporary build argument and generated dotenv files are removed by the workflow after the build.

`docker-build-ci.yml` takes the same inputs except the registry ones, plus `infisical-environment` (default `dev`). Infisical is optional: without `infisical-identity-id` and `infisical-application-project-id`, and always for fork pull requests, it builds with no build values. For pull requests, pass the PR identity and the CI project, and list build values as optional keys, so a value missing from `dev` doesn't fail the build:

```yaml
docker-build:
    if: ${{ github.event_name == 'pull_request' && github.event.pull_request.draft == false }}
    permissions:
        contents: read
        id-token: write
    uses: adb-software-solutions/github-actions-workflows/.github/workflows/docker-build-ci.yml@v1
    with:
        application: example
        images: '["website"]'
        infisical-identity-id: <PR identity>
        infisical-application-project-id: <CI project>
        build-env-file: website/.ci.env
        optional-build-env-keys: '["NEXT_PUBLIC_API_URL"]'
```

## Build on deploy

Applications build their images in `deploy-application.yml`, from the commit
on `deploy`, and deploy that commit's SHA in the same run. What is live is
therefore exactly the `deploy` branch: a newer `main` build can never be
deployed by accident, and a deploy never races a still-running `main` build.

```yaml
on:
  push:
    branches: [deploy]
  workflow_dispatch:
    inputs:
      image_tag:
        description: Leave empty to build and deploy this commit; a full Git SHA redeploys that image (rollback)
        type: string
        default: ""

jobs:
  deploy:
    uses: adb-software-solutions/github-actions-workflows/.github/workflows/deploy-application.yml@v1
    with:
      application: stackedfinds
      image-tag: ${{ inputs.image_tag }}
      infisical-registry-project-id: <adb-container-registry project>
      build-images: >-
        ["backend", "celery-worker", "celery-beat",
         {"image": "website", "build-env-file": "website/.ci.env",
          "build-env-keys": ["NEXT_PUBLIC_API_URL", "NEXT_PUBLIC_SITE_URL"]}]
      # ...plus the existing infisical-* deploy inputs
```

- `image-tag` empty: build `build-images` and deploy `${GITHUB_SHA}`.
- `image-tag` set: deploy that image without building (redeploy, rollback).
- No `build-images`: deploy `latest`, as before (callers not yet migrated).

Each `build-images` entry is an image suffix or an object with `image` and
any of `context`, `build-env-file`, `build-env-keys`,
`optional-build-env-keys`, `build-arg-keys` and `optional-build-arg-keys`;
the workflow inputs of the same names are the defaults. Images build in
parallel, and the deploy runs only if every build succeeded.

The build job runs inside `deploy-application.yml`, so it uses the
application's **deploy** identity, whose OIDC binding only accepts this
workflow on `refs/heads/deploy`; that identity already reads the registry and
application projects. The build steps are the composite action
`.github/actions/docker-build-push`, shared with `docker-build-push.yml`.
`main` keeps its lint and tests; pull requests still prove the Dockerfiles
build with `docker-build-ci.yml`.

## Cleaning up after a migration

When adb-deploy moves an application to another host
(`application.migration.from_host`), the old host keeps its stopped
containers, data and media for rollback. Once the move is verified, a
separate, manually run caller removes them with `operation:
cleanup-migration-source`. That runs adb-deploy's
`cleanup_migration_source.yml` and builds and deploys nothing. adb-deploy
refuses unless the new host's migration marker records that exact move.

```yaml
# .github/workflows/cleanup-migration-source.yml
name: Clean up migration source

on:
  workflow_dispatch:
    inputs:
      confirm:
        description: Type the application name to remove it from its old host
        required: true
        type: string

permissions:
  contents: read
  id-token: write

jobs:
  cleanup:
    if: inputs.confirm == 'example'
    uses: adb-software-solutions/github-actions-workflows/.github/workflows/deploy-application.yml@v1
    with:
      application: example
      operation: cleanup-migration-source
      infisical-identity-id: <deploy identity>
      # ...the same Infisical project IDs as the Deploy workflow
```

Run it from the `deploy` branch (the identity and the Tailscale trust
credential accept only that branch), then remove `migration:` from the
definition.

## Deployment security

`deploy-application.yml` is intentionally more restrictive than the generic CI workflows:

- the calling ref must be `refs/heads/deploy`;
- the application name is validated as a safe slug;
- supported caller repositories are explicitly bound to the application they are permitted to deploy;
- overlapping deployments of the same application are serialised;
- the deployment repository is fixed to `adb-software-solutions/adb-deploy@main` rather than being caller-controlled.

The initial repository/application bindings are CreatorClerk, TechWiki, Reseller Workbench, and Wedding of Rebecca and Peter. Additional applications should only be added when their `adb-deploy` application definition and Infisical access model are ready.

The repository/application binding is intentionally explicit for the first release. Longer term, it should be generated or validated from the same application catalogue used by `adb-deploy` so there is only one authoritative mapping.

## Deployment targets

The target host is the application's `host` in its `adb-deploy` definition (or
`application_host_override` passed in `ansible-extra-vars-json`).

Every host is built by `adb-iac` (the legacy port-1999 hosts and their
shared `DEPLOY_SSH_KEY` were retired in October 2026):

- **Hosts** are resolved from the adb-iac deploy inventory
  (`adb-deploy/scripts/fetch-iac-inventory.sh`, read-only credentials from
  `adb-deployment-bootstrap /r2`). The job then:
  - joins the tailnet through Tailscale workload identity federation, using
    the host's deploy pool credential. That credential is bound to the
    callers allowed to deploy to the pool, so other repositories cannot
    obtain the pool's runner tag;
  - connects as `deploy` on port 22 with the pool's own key
    (`IAC_DEPLOY_SSH_KEY_<POOL>`), trusting only the published, pinned host
    keys (no `ssh-keyscan`);
  - refuses hosts the inventory lists as pending, and shows the reason.

See adb-iac `docs/DEPLOY-INVENTORY.md` for pools and the inventory format.

## Deployment secret mapping

`deploy-application.yml` deliberately avoids application-specific secret maps. Application secrets are read from the application's Infisical project and converted to Ansible extra-vars by convention:

```text
BACKEND_SECRET_KEY -> <application>_backend_secret_key
DB_PASSWORD        -> <application>_db_password
```

Shared platform secrets remain shared, for example `CLOUDFLARE_API_TOKEN -> cloudflare_api_token`.

The application-backup R2 credentials in `adb-infrastructure` `/cloudflare` are passed too, when present: `R2_APP_BACKUP_ACCESS_KEY_ID -> app_backup_r2_access_key_id` and `R2_APP_BACKUP_SECRET_ACCESS_KEY -> app_backup_r2_secret_access_key`. They are optional here; adb-deploy refuses to deploy an application with data to back up without them.

This keeps application deploy callers small while allowing `vars/applications/<application>.yml` in `adb-deploy` to remain the deployment catalogue.

## Deploy notifications

Every deploy ends with a `notify` job that posts the result to Slack through the incoming webhook `SLACK_DEPLOY_WEBHOOK_URL` in `adb-deployment-bootstrap` (prod, `/slack`; the folder is managed by adb-iac). Callers need no changes.

The message gives the application, the result (deployed, image build failed, failed before building, failed on the server, or cancelled), the commit title, host, image tag (linked to its commit when it is a SHA), who triggered it, and the containers that run the image, read from the application's adb-deploy definition (`components` plus Celery beat and workers). Postgres and Redis/Valkey containers are not listed, since a deploy does not change their image. When the deploy job never ran, it lists the images the run was building instead.

The job cannot change the run's result. Without the secret, or when Infisical or Slack fails, it only leaves a warning.

## Linear releases

Set `linear-release: true` to record each successful deploy as a release in Linear, with the issues it ships. It is off unless a caller asks for it.

1. Create a continuous release pipeline in Linear and generate its access key.
2. Store the key as `LINEAR_RELEASE_ACCESS_KEY` in the application's Infisical project (prod, `/`).
3. Set `linear-release: true` in the caller.

Linear finds issues by reading the commits since the last release. Rebase merges keep no link to the pull request, so a commit needs to name its issue, such as `Fixes ABC-123` in its body. The first release only looks at the newest commit.

Redeploys and rollbacks by image tag are not recorded. The job cannot change the run's result: without the key, or when Linear fails, the deploy still succeeds.

## Versioning

Feature branches may be used while developing or testing a workflow. Production callers should use a stable release tag such as `@v1`; use an immutable commit SHA where maximum reproducibility and supply-chain protection are required.

Changes to the behaviour of an existing major tag should remain backwards-compatible. Breaking workflow contracts should receive a new major version.

## Public repository policy

The repository is public so both public and private ADB repositories can consume the same reusable workflows. Public visibility is not a security boundary: no credential, private key, password, deployment token, or application secret may ever be committed here.

See [SECURITY.md](SECURITY.md) for the security model and handling expectations.
