# Setup

Use Node.js from `.nvmrc` and Yarn 4. Install the standalone CLI globally:

```bash
npm install -g twenty
yarn install
```

Connect to your existing Twenty workspace, or start a server using the [local-server guide](https://docs.twenty.com/developers/extend/apps/getting-started/local-server):

```bash
twenty auth login --url https://your-workspace.twenty.com --name dev
twenty app apply --create
twenty app dev
```

The first apply registers and installs your app. Dev watches and syncs later source changes. `twenty app init` does not authenticate, start containers, or install the app.

## Settings

After install, open the app's settings in Twenty and fill in:

| Variable | Required | Value |
| --- | --- | --- |
| `POSTHOG_HOST` | yes | PostHog Cloud US (default), PostHog Cloud EU, or Self-hosted |
| `POSTHOG_CUSTOM_HOST` | only for Self-hosted | Your instance's private API host, not the `*.i.posthog.com` ingestion host |
| `POSTHOG_PROJECT_ID` | yes | PostHog, Settings > Project |
| `POSTHOG_PERSONAL_API_KEY` | yes (secret) | A `phx_` personal API key with only the `query:read` scope, restricted to this project |

## Validation

- `yarn lint`, lint the project.
- `yarn typecheck`, check source and test types.
- `yarn test:unit`, run unit tests.
- `yarn test`, run integration tests against a disposable workspace configured with `TWENTY_API_URL` and `TWENTY_API_KEY`.

Integration tests install and uninstall the app. Install the CLI globally or set `TWENTY_CLI` to a local executable path.

## Publishing

The `Publish` workflow (`.github/workflows/publish.yml`) publishes the app to npm with provenance using [npm trusted publishing](https://docs.npmjs.com/trusted-publishers). To publish:

1. On npmjs.com register this repository as a trusted publisher of your package, pointing at the `publish.yml` workflow.
2. Bump the version in `package.json`, then push a version tag (e.g. `git tag v1.0.0 && git push --tags`) or run the workflow manually from the Actions tab.

Publishing with provenance is also how you prove ownership when claiming your app in a Twenty marketplace.
