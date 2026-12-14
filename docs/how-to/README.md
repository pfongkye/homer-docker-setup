# How-to guides

Setup, in order:

- [gitlab-setup.md](gitlab-setup.md) – root login, Homer's GitLab user and token, a project, its webhook, `projects.json`
- [gitlab-runner.md](gitlab-runner.md) – register the docker runner so pipelines run
- [slack-app.md](slack-app.md) – create the Slack app, collect its tokens, link channels

Optional:

- [github.md](github.md) – use a GitHub repository: Homer's access, the webhook, the keys of `start-tunnels.sh`
- [release-config-in-slack.md](release-config-in-slack.md) – test a Homer image that keeps the release configuration in its database

When something breaks:

- [troubleshooting.md](troubleshooting.md) – known failures and their fixes
