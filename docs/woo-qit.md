# Run Quality Insights Toolkit (QIT) for WooCommerce extensions

This workflow runs the [Quality Insights Toolkit](https://qit.woo.com/) tests.

Usually, it should be used after the [archive creation workflow](/docs/archive-creation.md).

## Simple usage example

```yml
name: Create release package and run QIT
on:
  workflow_dispatch:
jobs:
  create_archive:
    uses: inpsyde/reusable-workflows/.github/workflows/build-plugin-archive.yml@main
  qit:
    strategy:
      matrix:
        test: ['activation', 'security']
    uses: inpsyde/reusable-workflows/.github/workflows/woo-qit.yml@main
    needs: create_archive
    secrets:
      WOO_PARTNER_USER: ${{ secrets.WOO_PARTNER_USER }}
      WOO_PARTNER_SECRET: ${{ secrets.WOO_PARTNER_SECRET }}
    with:
      ARTIFACT_NAME: ${{ needs.create_archive.outputs.artifact }}
      QIT_TEST: ${{ matrix.test }}
```

## Test the artifact of another run

To run QIT after a build workflow has finished, without building again, pass the ID of the run that uploaded the artifact. If the artifact name contains a generated part, such as a version, match it with `ARTIFACT_PATTERN`. The pattern must match exactly one artifact of that run. Both `RUN_ID` and `ARTIFACT_PATTERN` require the `actions: read` permission.

```yml
name: QIT
on:
  workflow_run:
    workflows: [ 'Build and distribute' ]
    types: [ completed ]
jobs:
  qit:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    permissions:
      actions: read
    uses: inpsyde/reusable-workflows/.github/workflows/woo-qit.yml@main
    secrets:
      WOO_PARTNER_USER: ${{ secrets.WOO_PARTNER_USER }}
      WOO_PARTNER_SECRET: ${{ secrets.WOO_PARTNER_SECRET }}
    with:
      ARTIFACT_PATTERN: 'my-plugin-*'
      RUN_ID: ${{ github.event.workflow_run.id }}
```

## Configuration parameters

### Inputs

| Name                 | Default        | Description                                                                                                                                                                     |
|----------------------|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ARTIFACT_NAME`      | `''`           | The name of the generated artifact, usually the output of the archive creation workflow. Set either this or `ARTIFACT_PATTERN`                                                  |
| `ARTIFACT_PATTERN`   | `''`           | A glob pattern that matches the name of exactly one artifact, for when the exact name is not known. Set either this or `ARTIFACT_NAME`. Requires the `actions: read` permission |
| `RUN_ID`             | `''`           | The ID of the workflow run that uploaded the artifact (falls back to the current run). Requires the `actions: read` permission                                                  |
| `PLUGIN_FOLDER_NAME` | `''`           | The name of the plugin folder/slug (falls back to the repository name)                                                                                                          |
| `QIT_TEST`           | `'activation'` | The name of the QIT test to run (activation, security, ...)                                                                                                                     |
| `QIT_OPTIONS`        | `''`           | The string with additional QIT options, such as `'--wordpress_version=6.5.1 --optional_features=hpos'`                                                                          |
| `ALLOW_WARNINGS`     | `false`        | Whether to pass the job when QIT reports only warnings (exit code 3). The warnings are shown as an annotation                                                                   |
| `TIMEOUT_MINUTES`    | `5`            | Maximum number of minutes the job may run before it is cancelled                                                                                                                |

## Secrets

| Name                 | Description                                                                             |
|----------------------|-----------------------------------------------------------------------------------------|
| `WOO_PARTNER_USER`   | The Woo.com email                                                                       |
| `WOO_PARTNER_SECRET` | The Woo.com [QIT token](https://qit.woo.com/docs/support/authenticating/)               |
