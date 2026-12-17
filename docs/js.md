<!-- markdownlint-disable MD024 -->

# Reusable workflows – JavaScript

## Unit tests JavaScript

This workflow runs [Jest](https://jestjs.io/). It does so by executing the binary in the
`./node_modules/.bin/` folder.

**Simplest possible example:**

```yml
name: Unit tests JavaScript
on:
  pull_request:
jobs:
  tests-unit-js:
    uses: inpsyde/reusable-workflows/.github/workflows/tests-unit-js.yml@main
```

### Configuration parameters

#### Inputs

| Name                  | Default                                            | Description                                                                                                                                                              |
|-----------------------|----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `NPM_REGISTRY_DOMAIN` | `'https://npm.pkg.github.com/'`                    | Domain of the private npm registry                                                                                                                                       |
| `NODE_VERSION`        | `''`                                               | Node version with which the unit tests are to be executed. If empty, the major version from `engines.node` in `package.json` is used, with a deprecated fallback to `18` |
| `JEST_ARGS`           | `'--reporters=default --reporters=github-actions'` | Set of arguments passed to Jest                                                                                                                                          |
| `CODECOV`             | `false`                                            | Whether to collect code coverage and upload it to Codecov                                                                                                                |
| `CODECOV_FLAGS`       | `'unittests'`                                      | Flags to be passed to Codecov                                                                                                                                            |

**Note**: The default `github-actions` reporter requires Jest 28 or higher.

#### Secrets

| Name                  | Description                                                                  |
|-----------------------|------------------------------------------------------------------------------|
| `NPM_REGISTRY_TOKEN`  | Authentication for the private npm registry                                  |
| `GITHUB_USER_EMAIL`   | Email address for the GitHub user configuration                              |
| `GITHUB_USER_NAME`    | Username for the GitHub user configuration                                   |
| `GITHUB_USER_SSH_KEY` | Private SSH key associated with the GitHub user passed as `GITHUB_USER_NAME` |
| `ENV_VARS`            | Additional environment variables as a JSON formatted object                  |
| `CODECOV_TOKEN`       | Codecov token                                                                |

**Example with configuration parameters:**

```yml
name: Unit tests JavaScript
on:
  pull_request:
jobs:
  tests-unit-js:
    uses: inpsyde/reusable-workflows/.github/workflows/tests-unit-js.yml@main
    secrets:
      NPM_REGISTRY_TOKEN: ${{ secrets.NPM_REGISTRY_TOKEN }}
      ENV_VARS: >-
        [{"name":"EXAMPLE_USERNAME", "value":"${{ secrets.USERNAME }}"}]
      CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}
    with:
      NODE_VERSION: 14
      JEST_ARGS: 'my-test --reporters=jest-junit'
      CODECOV: true
      CODECOV_FLAGS: 'js'
```

## Static analysis JavaScript

This workflow runs
the [TypeScript compiler](https://www.typescriptlang.org/docs/handbook/compiler-options.html) with
the `--noEmit` argument. It does so by executing the `tsc` binary in the `./node_modules/.bin/`
folder.

**Simplest possible example:**

```yml
name: Static code analysis JavaScript
on:
  push:
jobs:
  static-analysis-js:
    uses: inpsyde/reusable-workflows/.github/workflows/static-analysis-js.yml@main
```

### Configuration parameters

#### Inputs

| Name                  | Default                         | Description                                                                                                                                                        |
|-----------------------|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `NODE_OPTIONS`        | `''`                            | Space-separated list of command-line Node options                                                                                                                  |
| `NODE_VERSION`        | `''`                            | Node version with which the assets will be compiled. If empty, the major version from `engines.node` in `package.json` is used, with a deprecated fallback to `18` |
| `NPM_REGISTRY_DOMAIN` | `'https://npm.pkg.github.com/'` | Domain of the private npm registry                                                                                                                                 |

#### Secrets

| Name                  | Description                                                                  |
|-----------------------|------------------------------------------------------------------------------|
| `NPM_REGISTRY_TOKEN`  | Authentication for the private npm registry                                  |
| `GITHUB_USER_EMAIL`   | Email address for the GitHub user configuration                              |
| `GITHUB_USER_NAME`    | Username for the GitHub user configuration                                   |
| `GITHUB_USER_SSH_KEY` | Private SSH key associated with the GitHub user passed as `GITHUB_USER_NAME` |
| `ENV_VARS`            | Additional environment variables as a JSON formatted object                  |

**Example with configuration parameters:**

```yml
name: Static code analysis JavaScript
on:
  pull_request:
jobs:
  static-analysis-js:
    uses: inpsyde/reusable-workflows/.github/workflows/static-analysis-js.yml@main
    secrets:
      NPM_REGISTRY_TOKEN: ${{ secrets.NPM_REGISTRY_TOKEN }}
      ENV_VARS: >-
        [{"name":"EXAMPLE_USERNAME", "value":"${{ secrets.USERNAME }}"}]
    with:
      NODE_VERSION: 18
```
