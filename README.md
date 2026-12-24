# ci-templates

Reusable GitHub Actions workflows and composite actions for my apps — Flutter and native Kotlin, Android and desktop. One repo holds all the CI logic; every app repo keeps a thin ~5-line workflow that calls into it.

## Layout

```
ci-templates/
├── .github/workflows/
│   ├── app-flutter.yml          # reusable: Flutter apps (android/linux/windows/macos)
│   └── app-android.yml          # reusable: native Kotlin/Java Android apps (Gradle)
└── actions/
    ├── setup-flutter/           # Flutter toolchain with caching (+ JDK for Android)
    ├── prepare-flutter/         # pub get, .env, prebuild hook, build_runner
    ├── sign-android/            # sign built APKs/AABs with the release key (release job only)
    ├── publish-release/         # create the tag's GitHub Release or add files to it
    └── package-appimage/        # pack a built Linux app dir into an AppImage + .zsync
```

## Naming

- **Reusable workflows:** `<kind>-<project-type>.yml`
  - kind = what sort of repo calls it: `app` (more later, e.g. `lib` for packages, `repo` for housekeeping)
  - project-type = what the caller would call their project: `flutter`, `android` (native Gradle), …
  - One workflow per project type. The platforms it builds for are an input, not part of the name.
  - The workflow's `name:` reads the same way: `Flutter app`, `Android app`.
- **Workflow inputs:** an input that only one platform's build uses starts with that platform (`android_build_args`). Inputs without a prefix apply to every platform.
- **Composite actions:** `actions/<verb>-<noun>/` (`setup-flutter`, `sign-android`, `publish-release`). Verbs for actions and nouns for workflows keep the two easy to tell apart.

## Workflows

| Workflow | For | Does |
|---|---|---|
| `app-flutter.yml` | Flutter apps | analyze + test once; builds each platform in `platforms` (APK, linux tar.gz + AppImage, windows/macos zip; the APK [only when needed](#what-runs-when-flutter)); on `v*` tags, signs the APKs and publishes one GitHub Release with every build, only if everything passed |
| `app-android.yml` | Native Kotlin Android | runs a Gradle task (default `assembleRelease`), collects APK/AAB; on `v*` tags, signs them and publishes a release |

## What runs when (Flutter)

The APK build is the slowest job, so `app-flutter.yml` skips it where it can:

| Trigger | analyze + test | APK build |
|---|---|---|
| `v*` tag, manual run (`workflow_dispatch`) | yes | yes |
| push to a branch, e.g. `main` | yes | no |
| pull request changing `android/`, `pubspec.yaml`, `pubspec.lock`, `.fvmrc`, `.fvm/` or `.github/` | yes | yes |
| pull request changing other files in `project_dir` | yes | no |
| pull request changing nothing in `project_dir` (e.g. only a backend) | no | no |

- `android/` and the files after it are looked for in `project_dir`; the dependency files and Flutter pin also in the directories above it. `.github/` is the repo's.
- With `project_dir: .`, the app is the whole repo, so only plain docs skip the tests: `*.md` at the root or under `docs/`, and `LICENSE*`.
- In a monorepo, code the app uses from outside `project_dir` (a path dependency) doesn't count as a change to the app.
- If the pull request's changes can't be listed, everything runs.
- A break in the APK build from any other change shows up on the tag, and nothing is published. Start a manual run to check earlier.
- Desktop builds run on every trigger.

A newer commit on the same branch or pull request cancels the older run of this workflow; tag runs are never cancelled. Apps don't need a `concurrency` block for this. One workflow calling `app-flutter.yml` twice needs a different `project_dir` for each call, or one call cancels the other.

## Quick start

### Flutter app

`.github/workflows/ci.yml` in the app repo:

```yaml
name: CI
on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:

jobs:
  flutter:
    permissions:
      contents: write  # for the release job; see "Releases need write permission"
    uses: johan456789/ci-templates/.github/workflows/app-flutter.yml@v1
    secrets:
      DOTENV: ${{ secrets.DOTENV }}  # only if the app uses a .env; drop otherwise
      ANDROID_KEYSTORE_BASE64: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
      ANDROID_KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
      ANDROID_KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}        # optional
      ANDROID_KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}  # optional
```

Pass the secrets by name rather than `secrets: inherit`, so the workflow gets only what it needs. The `ANDROID_*` ones live in the `release` environment (see [Android signing](#android-signing)); passing them doesn't expose them to the build jobs. Desktop-only apps can drop them.

Useful inputs:

```yaml
    with:
      platforms: '["android", "linux", "windows"]'  # default '["android"]'; "macos" also available
      lfs: true                 # fetch Git LFS files (fonts/assets) on checkout
      analyze_args: --no-fatal-infos            # extra flags for `flutter analyze`
      check_tag_version: false  # skip the v* tag == pubspec.yaml version check (default true)
      publish_release: true     # attach builds to release on v* tags (default true)
      flutter_version: '3.24.0' # pin if needed; default is the FVM pin (.fvmrc), else latest stable
      android_abi_splits: true  # one APK per CPU architecture instead of universal
      android_build_args: --dart-define-from-file=.env  # extra flags for `flutter build apk`
      linux_appimage_name: My App          # launcher name (required with "linux"); see "Linux AppImages"
      linux_appimage_categories: Office;   # menu categories (required with "linux")
```

Inputs that only affect one platform's build start with that platform (`android_*`, `linux_*`).

### Native Kotlin Android app

```yaml
jobs:
  android:
    permissions:
      contents: write
    uses: johan456789/ci-templates/.github/workflows/app-android.yml@v1
    with:
      gradle_task: assembleRelease
    secrets:
      ANDROID_KEYSTORE_BASE64: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
      ANDROID_KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
      ANDROID_KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}        # optional
      ANDROID_KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}  # optional
```

`app-android` requires the first two, so a caller that forgets them fails on its first run rather than its first release.

Repos that aren't build-ready after checkout (e.g. a gitignored native
library compiled by a repo script) can hook in setup without forking the
template:

```yaml
    with:
      prebuild_script: mkdir -p app/libs && ./build_ffmpegkit.sh  # what to run after checkout
      prebuild_cache_path: app/libs                               # what it produces
      prebuild_cache_key: ffmpeg-aar                              # cache namespace
      prebuild_cache_hash_files: build_ffmpegkit.sh               # auto-invalidate when this changes
```

The script runs in the *caller's* checkout, so `./` paths resolve to the app
repo. `prebuild_cache_hash_files` is hashed post-checkout (a caller-side
`hashFiles()` in `with:` would evaluate before checkout and always miss).
All four default to empty = hook skipped, so existing callers are unaffected.

### All inputs

Each workflow declares every input with its default and a description at the top of the file. That is the reference:

- [`app-flutter.yml`](.github/workflows/app-flutter.yml)
- [`app-android.yml`](.github/workflows/app-android.yml)

## Android signing

The signing key never reaches a job that builds the app. Build jobs run project code, Gradle plugins, `build_runner`, the prebuild script and every dependency, so they produce unsigned or debug-signed APKs. Only the `release` job, which runs on `v*` tags and runs no project code, gets the key: it downloads the builds, signs them with `apksigner` (APKs) or `jarsigner` (AABs), and publishes.

### Set up the `release` environment (each app repo)

**Shortcut:** from this repo, `just keystore-upload <app-repo>` does steps 1–3. It asks for the keystore password and checks that it opens the keystore, creates the `release` environment with the `v*` tag rule if the repo doesn't have one, uploads `ANDROID_KEYSTORE_BASE64` and `ANDROID_KEYSTORE_PASSWORD`, and lists any repo-level `ANDROID_*` secrets left to delete (step 4). Pass a second argument (`just keystore-upload <app-repo> path/to/keystore.p12`) if it isn't `release-keystore.p12` in the current directory.

By hand:

1. **Settings → Environments → New environment**, name it `release`.
2. **Deployment branches and tags → Selected branches and tags → Add rule**, type **Tag**, pattern `v*`.
3. Add the signing secrets as **environment secrets**:

   | Secret | Description |
   |---|---|
   | `ANDROID_KEYSTORE_BASE64` | base64-encoded keystore (`.p12`) |
   | `ANDROID_KEYSTORE_PASSWORD` | keystore password |
   | `ANDROID_KEY_ALIAS` | which key in the keystore to sign with — **optional**; only needed when the keystore holds more than one key (`just keystore-gen` makes one) |
   | `ANDROID_KEY_PASSWORD` | key password — **optional**; defaults to `ANDROID_KEYSTORE_PASSWORD` (correct for PKCS12 keystores, which is `keytool`'s default) |

4. Delete any repo-level copies of those secrets (**Settings → Secrets and variables → Actions**).
5. Optional: a tag ruleset (**Settings → Rules → Rulesets**, target `v*` tags, restrict creations) so only you can create `v*` tags.

GitHub then hands those secrets only to jobs that declare `environment: release` **and** run on a `v*` tag. GitHub enforces that, not the workflow YAML, so someone who can push a branch can't add a workflow that prints them. Repo-level secrets offer no such protection.

The calling workflow must still pass them by name (see [Quick start](#quick-start)); a reusable workflow gets an empty value for any secret the caller doesn't pass, even an environment secret. Passing them only lets the workflow use them: the build jobs don't declare the environment, so they still get nothing.

Release builds fail if the signing secrets are missing, so an unsigned or debug-signed APK is never published. Pull request and manual builds on a branch never sign and are just compile checks.

Create a keystore and upload it:

```bash
just keystore-gen                  # writes release-keystore.p12 (PKCS12, alias: release), prints the base64 for ANDROID_KEYSTORE_BASE64
just keystore-upload <app-repo>    # sets ANDROID_KEYSTORE_BASE64 + ANDROID_KEYSTORE_PASSWORD in its release environment
```

That keystore holds one key, so `ANDROID_KEY_ALIAS` can stay unset. Override the file or key name with `just keystore-gen my.p12 myalias`. It refuses to run if the named file already exists, so an existing signing key is never prompted over or overwritten; pass a new file name to create a new keystore.

### No Gradle signing wiring

Apps don't need a `key.properties` signing config any more; remove it if you added one. Leave release builds on Flutter's default (`signingConfig = signingConfigs.getByName("debug")`) or, for native apps, with no signing config (Gradle writes `app-release-unsigned.apk`; the `-unsigned` suffix is dropped when signed). `apksigner` replaces the debug signature.

### Other guards

- The workflows fail immediately when called from `pull_request_target`, which runs with the repo's secrets and is how outsider PR code usually gets hold of them. Use `pull_request`; GitHub already withholds secrets from fork and Dependabot PRs.
- `DOTENV` is a **repo secret**, not a `release` environment secret, because every job that runs the app's code (tests too) needs it. It's stored as a secret to keep it out of git, but its values are compiled into the APK and can be extracted, so don't put real secrets in it.

### Releases need write permission

The release job creates GitHub Releases with `GITHUB_TOKEN`, so it needs `contents: write`. A called workflow can't get more than its caller grants, so grant it on the calling job instead of switching the whole repo to **Read and write** in Settings:

```yaml
jobs:
  flutter:
    permissions:
      contents: write
    uses: johan456789/ci-templates/.github/workflows/app-flutter.yml@v1
```

Without it, a repo whose default token is read-only fails at startup (`startup_failure`): the called workflow asks for more than the caller grants. Callers with `publish_release: false` can grant `contents: read` instead.

Only the release job uses the write grant. The workflows set `contents: read` for every other job, since those run project code and dependencies.

## Releases & Obtainium

Releases are created automatically when you push a tag:

```bash
git tag v1.2.3 && git push origin v1.2.3
```

- The tag becomes the release name; notes are auto-generated.
- Flutter apps: the APK version comes from `pubspec.yaml`, and the build fails if the tag doesn't match it (`v1.2.3` needs `version: 1.2.3+N`). Bump `pubspec.yaml`, including `+N`, before tagging.
- Built APKs are attached as release assets — point Obtainium at the repo's GitHub Releases and it picks up updates.
- Obtainium installs **APKs only** (not AABs) — use `app-flutter.yml` or `assembleRelease`, not `bundleRelease`.
- Private repos work in Obtainium since v0.14.11-beta but require each user to supply a PAT with read access.

## Linux AppImages & AppManager

Every Linux build (`"linux"` in `platforms`) also ships `<repo>-x86_64.AppImage` and `<repo>-x86_64.AppImage.zsync`, next to the tar.gz. Install it with [AppManager](https://github.com/kem-a/AppManager) (or any AppImage updater), and it updates itself from the repo's GitHub Releases:

- The AppImage embeds `gh-releases-zsync|<owner>|<repo>|latest|<repo>-x86_64.AppImage.zsync`, so updaters know where to look. With the `.zsync` file they download only the changed blocks.
- Its `.desktop` file sets `X-AppImage-Version` to the tag minus the `v`. AppManager reads the installed version from there and compares it with the tag. Without it, every check would report an update.
- **Icon:** `linux_appimage_icon` (`.png` or `.svg`, relative to `project_dir`). Defaults to the Android launcher icon at `android/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png`, which every Flutter project has but is only 192×192; point it at something larger if you have it.
- **Launcher name and category (required):** `flutter build linux` makes no `.desktop` file, the thing launchers, docks and AppManager read an app's name and menu section from, so the template writes one and you supply the values: `linux_appimage_name` (e.g. `My App`) and `linux_appimage_categories` (e.g. `Office;`, from the [category registry](https://specifications.freedesktop.org/menu-spec/latest/category-registry.html)). This doesn't change the window title, which the app's own code sets in `linux/runner/my_application.cc`. The file is named `<APPLICATION_ID>.desktop` (from `linux/CMakeLists.txt`).
- **Your own .desktop instead:** for actions, keywords or anything else, pass `linux_appimage_desktop_file` in place of the name and categories. Its `Icon=` names the icon, and `X-AppImage-Version` is overwritten.
- **Private repos:** AppManager supports them since [kem-a/AppManager@fa178a1](https://github.com/kem-a/AppManager/commit/fa178a11388e2e057fc317ec72272f590316d0ea). Each user adds a GitHub token in its preferences: fine-grained with **Contents: read** on the repo, or classic with `repo`. Private updates download the whole AppImage; delta updates are public-only.
- **Pre-releases:** AppManager drops everything after the numbers, so `v1.3.0-rc1` and `v1.3.0` both read as `1.3.0`, and it won't offer the final release to someone on the rc. Bump the patch number instead of using `-rc` tags.
- **Runs on:** the AppImage bundles the Flutter build but uses the host's GTK 3 and glibc. It's built on `ubuntu-latest`, so distros older than that may not run it.

Other Linux apps can reuse the packaging: build, then call `johan456789/ci-templates/actions/package-appimage@v1` with the built directory, a file name, a display name, categories, a version and an icon. See the action's inputs.

## Versioning these templates

Callers pin a major tag (`@v1`). The workflows call this repo's actions at the same tag, so a `v1` commit only ever runs `v1` code. To ship template changes:

1. Merge to `main`. No caller sees it yet, not even the actions it changes.
2. Non-breaking: move the tag (`git tag -fa v1 -m "v1: stable template interface" && git push -f origin v1`).
3. Breaking: in the commit you tag, change the workflows' `ci-templates/actions/*@v1` refs to `@v2`, then `git tag -a v2 -m "v2: stable template interface" && git push origin v2`. Callers move to `@v2` on their own schedule.

Changes on `main` aren't used anywhere until the tag moves. To try one in an app first, push a branch whose action refs point at that branch, and call the workflow `@<branch>` from the app.

Never reference `@main` from app repos.

## Notes

- All workflows run on `ubuntu-latest` by default — free for public repos (~300–500 Android builds/month within typical free quotas).
- macOS desktop runners cost ~10x per-minute vs Linux; keep `"macos"` out of `platforms` unless needed.
- The workflows call this repo's actions by full path (`johan456789/ci-templates/actions/<name>@v1`), not `./actions/...`: inside a reusable workflow, `./` resolves against the *caller's* checkout. Hence the tag in those refs (see [Versioning](#versioning-these-templates)).
