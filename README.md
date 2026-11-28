# Penmoss Relay

Lets Claude read and write your [Penmoss](https://penmoss.app) notebooks: on claude.ai, in the desktop app and on your phone. It runs on your own Cloudflare account and reaches your notebooks' GitHub repositories through a GitHub App of your own. Penmoss never sees your notes.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/htxryan/penmoss-relay)

1. Press **Deploy to Cloudflare**, and replace `your-github-login` in `OWNER_GITHUB_LOGIN` with your GitHub login.
2. Open the relay's address, then **Set Up This Relay**: it makes its GitHub App on your account, and you install it on your notebooks' repositories.
3. Sign in, and add your notebooks on the **Notebooks** page.
4. In Claude, add a custom connector with the address the Notebooks page shows.

The whole guide: [Use Penmoss in Claude](https://penmoss.app/docs/agents/claude-ai/).

## Updating

Your copy of this repository is yours: it doesn't follow this one. To update, download [`index.js`](https://github.com/htxryan/penmoss-relay/raw/main/index.js) from here and upload it to your copy on GitHub (**Add file**, **Upload files**). Cloudflare deploys it. The relay's pages show which version you run.

This is version 878f423 (28 Nov 2026). It is built from [`apps/relay`](https://github.com/htxryan/penmoss/tree/main/apps/relay) in htxryan/penmoss, and every change here is made there: edits to this repository are overwritten.
