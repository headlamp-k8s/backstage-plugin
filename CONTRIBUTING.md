# Contributing to the Headlamp Integration for Backstage

Thank you for your interest in contributing! This repository holds the
[Backstage](https://backstage.io/) plugins that run
[Headlamp](https://headlamp.dev) inside Backstage, and contributions follow the
Headlamp contribution process:

- [Contributing guidelines](https://headlamp.dev/docs/latest/contributing/)
- [Code of Conduct](https://github.com/kubernetes-sigs/headlamp/blob/main/code-of-conduct.md)
- [#headlamp](https://kubernetes.slack.com/messages/headlamp) channel in the Kubernetes Slack
- [Monthly community meeting](https://zoom-lfx.platform.linuxfoundation.org/meetings/headlamp)

## Working on the plugins

The repository has two packages, each with its own `package.json` and `yarn.lock`:

- [`headlamp/`](./headlamp): the frontend plugin, which shows Headlamp in Backstage.
- [`headlamp-backend/`](./headlamp-backend): the backend plugin, which serves
  Headlamp and passes the authentication to it.

Run the scripts from the package's directory, for example:

```bash
cd headlamp
yarn install
yarn lint
yarn test
```

See each package's README for how to install and configure it in a Backstage app.

## Pull requests

- Keep each pull request to one change where you can.
- Start commit messages with the package you changed, for example
  `headlamp: Add checks for empty iframeURL` or
  `headlamp-backend: Add proxy server to headlamp`.
- Sign off every commit (`git commit -s`), as the other Headlamp repositories
  require.

## Security issues

Do not report security issues in public issues or pull requests. Follow the
[security issues](https://headlamp.dev/docs/latest/contributing/#security-issues)
section of the Headlamp contributing guidelines.
