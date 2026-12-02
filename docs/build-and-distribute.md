# Build & Distribute

This action can be used to build plugin and theme archives and push them to corresponding build branches in a controlled and isolated environment via GitHub Actions.

To achieve that, the reusable workflow runs three jobs:

1. **`resolve`**
   1. Determines the package version and the correlating build branch (strips `dev/` prefix)
   2. Checks whether the build branch already contains a build with the same inputs (see [Duplicate run detection](#duplicate-run-detection))
2. **`build`** — skipped entirely if a matching build exists
   1. Installs dependencies (including dev-dependencies) defined in `composer.json`
   2. Installs Node.js dependencies and compiles assets via `npm run build`
   3. Updates version and SHA information in plugin/theme headers and `package.json`
   4. Executes [WordPress Translation Downloader](https://github.com/inpsyde/wp-translation-downloader) if configured by the package
   5. Executes [PHP-Scoper](https://github.com/humbug/php-scoper) if configured by the package
   6. Applies `.distignore` file filtering if present
   7. Commits and pushes the build to the determined build branch
3. **`package`** — uploads the build commit (freshly built or reused) as a GitHub Actions artifact for download

## Branch naming convention

The workflow implements a branch scheme where development branches are prefixed with `dev/` and build branches contain the compiled assets:

- **`dev/main`** → **`main`** (stable production code with assets, where releases are created)
- **`dev/ABC-123`** → **`ABC-123`** (feature branch with compiled assets)
- **`dev/feature/user-auth`** → **`feature/user-auth`** (feature branch with compiled assets)
- **`dev/hotfix/critical-bug`** → **`hotfix/critical-bug`** (hotfix branch with compiled assets)

This approach keeps source code separate from build artifacts while maintaining a clear relationship between development and build branches. The `main` branch (without `dev/` prefix) serves as the stable production branch where releases are created.

## Version handling

If no `PACKAGE_VERSION` is provided, the workflow automatically:

1. Fetches the latest GitHub Release from the repository
2. Strips the `dev/` prefix from the branch name and normalizes it to be semver-compatible (characters other than letters, digits, and hyphens become hyphens, the result is lowercased)
3. Appends the normalized branch name and the short (7-character) commit SHA as semver build metadata: `{release}+{branch}.{short-sha}`
4. Falls back to `0.0.0+{branch}.{short-sha}` if no published release exists

**Examples:**

- `dev/main` at commit `abc1234…` with latest tag `1.2.3` → `1.2.3+main.abc1234`
- `dev/ABC-123` at commit `def5678…` with latest tag `1.2.3` → `1.2.3+abc-123.def5678`
- `dev/feature/user-auth` at commit `0a1b2c3…` with latest tag `2.0.0` → `2.0.0+feature-user-auth.0a1b2c3`

This ensures every build has a unique, meaningful version identifier that traces back to the base release, the source branch, and the exact commit.

> [!NOTE]
> The suffix is build metadata (`+`), not a pre-release identifier (`-`). Semver ignores build metadata when comparing versions, so `1.2.3+main.abc1234` has the same precedence as `1.2.3`. It does **not** sort before the release, unlike a pre-release such as `1.2.3-main` would.

### GitHub Release tag format

The latest GitHub Release tag is used as the base for `PACKAGE_VERSION` and is validated by `npm version` against semver. Release tags must therefore exactly match this pattern:

```text
[v]MAJOR.MINOR.PATCH[-IDENTIFIER]
```

#### Valid and invalid samples

**Valid:**

- `1.2.3`
- `v1.2.3`
- `1.2.3-alpha`
- `1.2.3-feature.1`
- `1.2.3-2026-05-21`

**Invalid:**

- `1.2` → missing PATCH
- `1.2.3.4` → too many segments
- `1.2.3-` → empty identifier
- `v.1.2.3` → dot after `v`
- `a.b.c` → non-numeric segments
- `release/1.2.3` → contains a slash


## Simple usage example

### WordPress Plugin/Theme or PHP Library

For PHP-based projects with `composer.json`:

```yml
name: Build and push assets
on:
  push:
    branches: [ 'dev/main', 'dev/feature/**' ]
  workflow_dispatch:
    inputs:
      PACKAGE_VERSION:
        description: 'Package Version'
        required: false
jobs:
  build-and-distribute:
    uses: inpsyde/reusable-workflows/.github/workflows/build-and-distribute.yml@main
    secrets:
      COMPOSER_AUTH_JSON: ${{ secrets.PACKAGIST_AUTH_JSON }}
      GITHUB_USER_EMAIL: ${{ secrets.DEPLOYBOT_EMAIL }}
      GITHUB_USER_NAME: ${{ secrets.DEPLOYBOT_USER }}
      GITHUB_USER_SSH_KEY: ${{ secrets.DEPLOYBOT_SSH_PRIVATE_KEY }}
      GITHUB_USER_SSH_PUBLIC_KEY: ${{ secrets.DEPLOYBOT_SSH_PUBLIC_KEY }}
    with:
      PACKAGE_VERSION: ${{ inputs.PACKAGE_VERSION }}
```

### Frontend-only Library

For JavaScript-only projects without `composer.json`, you can omit PHP-related secrets:

```yml
name: Build and push assets
on:
  push:
    branches: [ 'dev/main', 'dev/feature/**' ]
  workflow_dispatch:
    inputs:
      PACKAGE_VERSION:
        description: 'Package Version'
        required: false
jobs:
  build-and-distribute:
    uses: inpsyde/reusable-workflows/.github/workflows/build-and-distribute.yml@main
    secrets:
      NPM_REGISTRY_TOKEN: ${{ secrets.NPM_TOKEN }}
      GITHUB_USER_EMAIL: ${{ secrets.DEPLOYBOT_EMAIL }}
      GITHUB_USER_NAME: ${{ secrets.DEPLOYBOT_USER }}
      GITHUB_USER_SSH_KEY: ${{ secrets.DEPLOYBOT_SSH_PRIVATE_KEY }}
      GITHUB_USER_SSH_PUBLIC_KEY: ${{ secrets.DEPLOYBOT_SSH_PUBLIC_KEY }}
    with:
      PACKAGE_VERSION: ${{ inputs.PACKAGE_VERSION }}
      NODE_VERSION: 20
```

**Note**: For frontend-only projects, the workflow automatically skips all PHP-related steps including:

- PHP setup
- Composer dependency installation
- `composer.json` version updates
- WordPress Translation Downloader
- PHP-Scoper

## Configuration parameters

### Inputs

| Name                  | Default                                          | Description                                                                                                                                                        |
|-----------------------|--------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `NODE_OPTIONS`        | `''`                                             | Space-separated list of command-line Node options                                                                                                                  |
| `NODE_VERSION`        | `''`                                             | Node version with which the assets will be compiled. If empty, the major version from `engines.node` in `package.json` is used, with a deprecated fallback to `18` |
| `NPM_REGISTRY_DOMAIN` | `'https://npm.pkg.github.com/'`                  | Domain of the private npm registry                                                                                                                                 |
| `PHP_VERSION`         | `'8.2'`                                          | PHP version with which the PHP tools are to be executed                                                                                                            |
| `PHP_EXTENSIONS`      | `''`                                             | PHP extensions supported by shivammathur/setup-php to be installed or disabled                                                                                     |
| `PHP_TOOLS`           | `''`                                             | PHP tools supported by shivammathur/setup-php to be installed                                                                                                      |
| `COMPOSER_ARGS`       | `'--no-dev --prefer-dist --optimize-autoloader'` | Set of arguments passed to Composer when gathering production dependencies                                                                                         |
| `PACKAGE_NAME`        | `''`                                             | The name of the package (falls back to the repository name)                                                                                                        |
| `PACKAGE_VERSION`     | `''`                                             | The new package version. If not provided, will use the latest GitHub Release version with branch name and short SHA as build metadata                              |
| `PRE_SCRIPT`          | `''`                                             | Run custom shell code before creating the release archive                                                                                                          |
| `BUILT_BRANCH_NAME`   | `''`                                             | Override the automatic build branch naming (defaults to stripping `dev/` prefix from origin branch)                                                                |

#### A note on `BUILT_BRANCH_NAME`

By default, the workflow strips the `dev/` prefix from the origin branch to determine the build branch. You can override this behavior by providing a custom `BUILT_BRANCH_NAME`. This is useful for specific branching strategies or when you need to maintain compatibility with existing build processes.

## Secrets

| Name                         | Description                                                                              |
|------------------------------|------------------------------------------------------------------------------------------|
| `COMPOSER_AUTH_JSON`         | Authentication for privately hosted packages and repositories as a JSON formatted object |
| `NPM_REGISTRY_TOKEN`         | Authentication for the private npm registry                                              |
| `GITHUB_USER_EMAIL`          | Email address for the GitHub user configuration                                          |
| `GITHUB_USER_NAME`           | Username for the GitHub user configuration                                               |
| `GITHUB_USER_SSH_KEY`        | Private SSH key associated with the GitHub user passed as `GITHUB_USER_NAME`             |
| `GITHUB_USER_SSH_PUBLIC_KEY` | Public SSH key associated with the GitHub user passed as `GITHUB_USER_NAME`              |
| `ENV_VARS`                   | Additional environment variables as a JSON formatted object                              |

### Example with configuration parameters

#### Recommendations

- Set up your repository's default branch to be `dev/main` to follow the new branching convention
- Ensure your `package.json` includes a `build` script for asset compilation
- Use `.distignore` to exclude development files from the final build
- Consider using [path filters](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#example-including-paths) to avoid unnecessary builds when only documentation changes
- Use [concurrency settings](https://docs.github.com/en/actions/using-jobs/using-concurrency) in the calling workflow if needed. The workflow itself already serializes runs per build branch (see [Concurrency](#concurrency)), so don't reuse its group name `build-and-distribute-<branch>` in the calling job, as that would deadlock

```yml
name: Build and push assets
on:
  push:
    branches: [ 'dev/main', 'dev/develop', 'dev/feature/**', 'dev/hotfix/**' ]
    paths:
      - 'src/**'
      - 'assets/**'
      - 'package.json'
      - 'composer.json'
      - '.github/workflows/build-and-distribute.yml'
  workflow_dispatch:
    inputs:
      CUSTOM_PACKAGE_VERSION:
        description: 'Custom Package Version (skip auto-generation of the development version)'
        required: false
      CUSTOM_BUILD_BRANCH:
        description: 'Custom build branch name'
        required: false

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: false

jobs:
  build-and-distribute:
    uses: inpsyde/reusable-workflows/.github/workflows/build-and-distribute.yml@main
    secrets:
      COMPOSER_AUTH_JSON: ${{ secrets.PACKAGIST_AUTH_JSON }}
      NPM_REGISTRY_TOKEN: ${{ secrets.NPM_REGISTRY_TOKEN }}
      GITHUB_USER_EMAIL: ${{ secrets.DEPLOYBOT_EMAIL }}
      GITHUB_USER_NAME: ${{ secrets.DEPLOYBOT_USER }}
      GITHUB_USER_SSH_KEY: ${{ secrets.DEPLOYBOT_SSH_PRIVATE_KEY }}
      GITHUB_USER_SSH_PUBLIC_KEY: ${{ secrets.DEPLOYBOT_SSH_PUBLIC_KEY }}
      ENV_VARS: >-
        [{"name":"BUILD_ENV", "value":"production"}]
    with:
      PACKAGE_VERSION: ${{ inputs.CUSTOM_PACKAGE_VERSION }}
      BUILT_BRANCH_NAME: ${{ inputs.CUSTOM_BUILD_BRANCH }}
      NODE_VERSION: 20
      PHP_VERSION: '8.3'
      PRE_SCRIPT: |
        echo "Starting custom build process..."
```

## Build process details

### Project Type Detection

The workflow automatically detects the project type and adjusts the build process accordingly:

**PHP-based projects** (WordPress plugins/themes or PHP libraries):

- Detected by the presence of `composer.json`
- Includes PHP setup, Composer dependency installation, and PHP-specific tooling
- Updates version in `composer.json`

**Frontend-only projects** (JavaScript libraries):

- No `composer.json` present
- Skips PHP-related steps entirely
- Only processes Node.js dependencies and asset compilation

This makes the workflow flexible enough to handle both full-stack WordPress projects and frontend-only library packages.

### Version Management

The workflow handles version information for both plugins and themes:

- Updates `Version:` header in the main plugin file
- Upserts `SHA:` header with the current commit hash — replaces the existing value if the field is present, or inserts a new line after `Version:` if it is absent
- Updates version in `package.json` and `composer.json`

### Asset Compilation

The workflow expects a `build` script in your `package.json`:

```json
{
  "scripts": {
    "build": "wp-scripts build"
  }
}
```

### PHP-Scoper Integration

If a `scoper.inc.php` file is present, the workflow will:

1. Run PHP-Scoper to prefix all PHP dependencies
2. Rebuild the autoloader for the scoped dependencies
3. Ensure unique autoload cache keys to prevent conflicts

### Duplicate run detection

The workflow detects when the build branch already contains a build made from the same inputs and skips the entire compilation pipeline in that case.

Before any toolchain setup, the workflow computes a build fingerprint (a SHA-256 hash) from everything that affects the build output: the commit SHA, the resolved package version, all workflow inputs, and the revision of this reusable workflow itself. `ENV_VARS` is a secret and is not part of the fingerprint: changing it alone does not trigger a rebuild. Every build commit records its fingerprint in a `Build-Key:` commit trailer.

The workflow then searches the **whole history** of the build branch, not just its tip, for a commit with the same fingerprint:

- **Match:** The `build` job is skipped. The artifact is created from the matching commit, and nothing is pushed — the build branch stays untouched.
- **No match:** The `build` job builds the package, commits it with its fingerprint, and pushes it.

As a result, the same commit can be built with different inputs without them interfering. For example, a release build with an explicit `PACKAGE_VERSION` always rebuilds, even if a development build of the same commit already exists, while re-running that release build reuses it.

This is transparent to downstream jobs: the `artifact` and `build-commit` outputs are always populated, whether the build was freshly compiled or reused.

> [!IMPORTANT]
> Do not rewrite the history of build branches (squash, force-push). Removed builds can no longer be found and are rebuilt.

### Concurrency

All runs targeting the same build branch are serialized as a whole (lookup, build, and push), so a queued run always sees the build pushed by the run before it. Two identical runs never build twice, and two different commits on the same branch never race on push.

GitHub keeps at most one pending run per concurrency group, and a newly queued run cancels the pending one. For rapid pushes this means intermediate commits may not be built, which is usually fine for a build branch.

> [!WARNING]
> A pending release run (explicit `PACKAGE_VERSION`) is cancelled as well if a development push to the same branch is queued after it. The release run then shows as cancelled and has to be re-run.

The concurrency group uses `BUILT_BRANCH_NAME` if given, otherwise the origin branch name (e.g. `dev/main`), because workflow expressions cannot strip the `dev/` prefix.

### Distignore Support

If a `.distignore` file is present, the workflow will:

1. Replace `.gitignore` with `.distignore` for the build process
2. Remove all files and directories listed in `.distignore`
3. Clean up any untracked files that match the ignore patterns

This is particularly useful for excluding source files, tests, and development tools from the final build.

## Artifact Output

The workflow produces two outputs:

1. **Build Branch**: The compiled code pushed to the build branch (e.g., `dev/main` → `main`)
2. **GitHub Artifact**: A downloadable archive named `{package-name}-{version}` containing exactly the files committed in the build commit (without `.git` folder)

### Workflow outputs

| Name           | Description                                                  |
|----------------|--------------------------------------------------------------|
| `artifact`     | Name of the uploaded GitHub artifact                         |
| `build-commit` | SHA of the build branch commit the artifact was created from |

When tagging, deploying, or publishing a build, always reference `build-commit` (or the artifact) instead of the build branch name. If a build is reused (see [Duplicate run detection](#duplicate-run-detection)), it is not necessarily the tip of the build branch, so a branch name can resolve to a different build than the one this run produced.

Downstream jobs in the calling workflow can reference the outputs without having to reconstruct them:

```yml
jobs:
  build-and-distribute:
    uses: inpsyde/reusable-workflows/.github/workflows/build-and-distribute.yml@main
    secrets: inherit
    with:
      PACKAGE_VERSION: ${{ inputs.PACKAGE_VERSION }}

  deploy:
    needs: build-and-distribute
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: ${{ needs.build-and-distribute.outputs.artifact }}

  # Releases only: development builds have no MAJOR.MINOR.PATCH version to publish.
  publish:
    needs: build-and-distribute
    if: ${{ inputs.PACKAGE_VERSION != '' }}
    uses: inpsyde/reusable-workflows/.github/workflows/wordpress-org-release.yml@main
    secrets: inherit
    with:
      SVN_PLUGIN_SLUG: my-plugin
      PLUGIN_VERSION: ${{ inputs.PACKAGE_VERSION }}
      GIT_REF: ${{ needs.build-and-distribute.outputs.build-commit }}
      UPDATE_TRUNK_ONLY: false
```

## Migration from previous workflows

If you're migrating from a previous build workflow, consider these changes:

1. **Update branch triggers**: Change from `main` to `dev/main` and `feature/**` to `dev/feature/**`
2. **Update default branch**: Set your repository's default branch to `dev/main`
3. **Update Composer constraints**: If you use branch-specific Composer constraints, update them to reference the new build branches (e.g., `dev-main` instead of `dev-dev/main`)
4. **Update deployment targets**: Update any deployment scripts or configurations that reference the old branch names

The new branching convention provides clearer separation between development and production-ready code, with the `main` branch always containing the latest stable build artifacts ready for release.
