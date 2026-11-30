<img src="https://github.com/astronomy-commons/lsdb/blob/main/docs/lincc-logo.png?raw=true" width="300">

# lsdb.io

Source code for the lsdb.io website.

Links:

- https://lsdb.io/
- https://data.lsdb.io/
- https://github.com/astronomy-commons/data.lsdb.io

### Deploying

Publishing a GitHub release deploys the site. Once a PR is merged to `main`:

1. Go to [Releases → Draft a new release](https://github.com/astronomy-commons/lsdb.io/releases/new).
2. Create a new tag on `main` (for example `v0.1.0`) and click **Generate release notes**.
3. Click **Publish release**.

The site is live a few minutes later, with no downtime. There is nothing to copy by hand.

How it works: the release moves the `production` branch to the released commit ([release-to-production.yml](.github/workflows/release-to-production.yml)). The server checks that branch every minute and switches over. A release marked as a pre-release is not deployed.

To check which commit is live, open https://lsdb.io/VERSION. The server side is described in [middle-earth-lsdb](https://github.com/lincc-frameworks/middle-earth-lsdb/blob/main/DEPLOY.md).

## Acknowledgements

This project is supported by Schmidt Sciences.
