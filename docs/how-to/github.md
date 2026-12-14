# GitHub

Homer can also share pull requests and drive releases of a GitHub repository. The stack needs no other container for that: Homer calls github.com, and GitHub calls Homer through the tunnel.

## 1. Homer's access

In `.env`:

| `.env` key | Notes |
|---|---|
| `GITHUB_TOKEN` | the token Homer uses to read the repository and create releases; [Homer's GitHub guide](https://github.com/ManoManoTech/homer/blob/main/docs/github.md) lists the permissions |
| `GITHUB_SECRET` | any value; Homer refuses GitHub's requests without it |

Apply with `docker compose up -d homer`.

## 2. The webhook

Repository → Settings → Webhooks → Add webhook:

- Payload URL: any `https://` placeholder that ends with `/api/v1/homer/github`, `start-tunnels.sh` replaces it
- Content type: `application/json`
- Secret: `GITHUB_SECRET` from `.env`
- Events: pull requests, pull request reviews, pull request review comments, issue comments and deployment statuses

## 3. Keys for `start-tunnels.sh`

| `.env` key | Notes |
|---|---|
| `GITHUB_WEBHOOK_REPO` | `owner/name`; without it the script skips GitHub |
| `GITHUB_WEBHOOK_TOKEN` | optional; a token that can change the repository's webhooks. Classic token: `write:repo_hook` or `repo` scope. Fine-grained token: Webhooks permission, read and write. Without it the script uses `GITHUB_TOKEN` |
| `GITHUB_WEBHOOK_ID` | optional; without it the script picks the webhook whose URL ends with `/api/v1/homer/github` |

At each run the script sets the webhook's Payload URL to `<homer-url>/api/v1/homer/github`. It sends the content type and the secret again, so GitHub keeps them. `./start-tunnels.sh --dry-run` prints the change only.

## 4. When the update fails

A GitHub failure does not stop the script: the tunnels and GitLab still work. It prints `warning: GitHub webhook not updated:` with the cause, and the URL to set by hand.

| Warning | Fix |
|---|---|
| `no token` | set `GITHUB_WEBHOOK_TOKEN` or `GITHUB_TOKEN` |
| `GITHUB_SECRET is not set` | set it to the webhook's secret |
| `GitHub refuses the token (401 …)` | the token is wrong or expired |
| `the token may not manage the webhooks (403 …)` | give the token the scope or permission of step 3 |
| `GitHub does not find … (404 …)` | check `GITHUB_WEBHOOK_REPO` and `GITHUB_WEBHOOK_ID`; GitHub also answers 404 when the token cannot see the webhooks |
| `has no webhook whose URL ends with /api/v1/homer/github` | do step 2, or set `GITHUB_WEBHOOK_ID` |
| `has several homer webhooks` | set `GITHUB_WEBHOOK_ID` |
| `cannot reach …` | check the network, and `GITHUB_API_URL` for GitHub Enterprise Server |
