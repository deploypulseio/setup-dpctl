<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
    <img src="assets/logo-light.png" width="300" alt="DeployPulse" />
  </picture>
</p>

# setup-dpctl

Automate your DeployPulse app deployments with a single GitHub Actions step. This action wraps the [dpctl](https://github.com/deploypulseio/dpctl) installation into a simple step. Use it to deploy or manage your DeployPulse apps via [Github Actions events](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows).

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/light-theme/tip.svg">
>   <img alt="Tip" src="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/dark-theme/tip.svg">
> </picture><br>
>
> For production deployments, [pin dpctl to a specific version][pinning] to avoid unexpected behavior in edge releases.

[pinning]: #pin-to-a-specific-version-of-dpctl

## Usage

The minimal setup requires only the action reference - all inputs have sensible defaults and no `with:` block is needed for most workflows.

```yaml
name: Publish to DeployPulse
on: [push]
jobs:
  deploy:
    name: Deploy to DeployPulse
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: deploypulseio/setup-dpctl@v1
      - name: Get Target Version from package.json
        id: app_version
        run: echo "target_version=$(node -p 'require("./package.json").version')" >> "$GITHUB_OUTPUT"

      - name: Release iOS Update to DeployPulse
        run: |
          dpctl release-react \
            "$APP_NAME" ios \
            -d "$DEPLOYMENT" \
            --mandatory \
            --targetBinaryVersion "$TARGET_VERSION" \
            --description "CodePush Release for Version $TARGET_VERSION" \
            --disabled false
        env:
          DEPLOYPULSE_ACCESS_KEY: ${{ secrets.DEPLOYPULSE_ACCESS_KEY }}
          APP_NAME: ${{ vars.DEPLOYPULSE_IOS_APP_NAME }}
          DEPLOYMENT: ${{ vars.DEPLOYPULSE_DEPLOYMENT_NAME }}
          TARGET_VERSION: ${{ steps.app_version.outputs.target_version }}

      - name: Release Android Update to DeployPulse
        run: |
          dpctl release-react \
            "$APP_NAME" android \
            -d "$DEPLOYMENT" \
            --mandatory \
            --targetBinaryVersion "$TARGET_VERSION" \
            --description "CodePush Release for Version $TARGET_VERSION" \
            --disabled false
        env:
          DEPLOYPULSE_ACCESS_KEY: ${{ secrets.DEPLOYPULSE_ACCESS_KEY }}
          APP_NAME: ${{ vars.DEPLOYPULSE_ANDROID_APP_NAME }}
          DEPLOYMENT: ${{ vars.DEPLOYPULSE_DEPLOYMENT_NAME }}
          TARGET_VERSION: ${{ steps.app_version.outputs.target_version }}
```

## Inputs

| Input | Required | Default | Valid values | Description |
|---|---|---|---|---|
| `version` | No | `"latest"` | Any npm version tag (e.g. `v1.0.0`) for `npm` source; any Git ref (branch, tag, SHA) for `git` source | The version of `dpctl` to install. `"latest"` resolves to the most recent npm release, or the latest commit on `main` when `source` is `"git"`. |
| `source` | No | `"npm"` | `npm`, `git` | The install source. Use `npm` for stable versioned releases. Use `git` to install directly from the GitHub repository - useful for pre-release or unreleased changes. |
| `node-version` | No | `"22"` | Any version string accepted by `actions/setup-node` (e.g. `"20"`, `"22"`, `"22.x"`) | The Node.js version to install. Node.js >= 22 is recommended. If you are already running `actions/setup-node` earlier in your workflow, pass the same version here to avoid conflicts. |

> When `source` is `"git"`, the `version` input is passed as a Git ref (branch, tag, or SHA) appended to the repository URL. When `source` is `"npm"`, it is passed as an npm version specifier. The special value `"latest"` is the default for both sources.

## Configuration Examples

### Pin to a specific version of `dpctl`

```yaml
- uses: deploypulseio/setup-dpctl@v1
  with:
    version: "v1.0.0"
```

> Replace `v1.0.0` with any release tag listed on the [dpctl npm page](https://www.npmjs.com/package/@deploypulseio/dpctl?activeTab=versions) or the [GitHub releases page](https://github.com/deploypulseio/dpctl/releases). Pinning a version is strongly recommended for production workflows.

### Pin to a specific version of `Node.js`

```yaml
- uses: deploypulseio/setup-dpctl@v1
  with:
    node-version: "22"
```

> The default is `"22"`. Any version string accepted by [`actions/setup-node`](https://github.com/actions/setup-node) is valid. Node.js >= 22 is recommended.

### Specify the source `dpctl` is installed from

**npm (default):**

```yaml
- uses: deploypulseio/setup-dpctl@v1
  with:
    source: "npm"        # default - stable versioned release from the npm registry
    version: "v1.0.0"
```

**git with a branch:**

```yaml
- uses: deploypulseio/setup-dpctl@v1
  with:
    source: "git"
    version: "main"      # installs the latest commit on main
```

**git with a tag or SHA:**

```yaml
- uses: deploypulseio/setup-dpctl@v1
  with:
    source: "git"
    version: "v1.2.0-beta.1"   # or a full commit SHA
```

> Use `git` to install directly from the [dpctl GitHub repository](https://github.com/deploypulseio/dpctl). The `version` input accepts any Git ref - branch, tag, or full commit SHA. Not recommended for production.

See the [dpctl](https://github.com/deploypulseio/dpctl#readme) GitHub project for more information on using `dpctl`.

## Secrets

`DEPLOYPULSE_ACCESS_KEY` - **Required**. The token to use for authentication. You can create a token by running `dpctl login` or `dpctl access-key add "CI/CD Workflow"` if you're already logged in.

> Store this value as a [GitHub Actions secret](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions) named `DEPLOYPULSE_ACCESS_KEY` in your repository or organization settings.
