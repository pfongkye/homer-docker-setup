# Testing Homer with the release configuration in Slack

Homer's next major version keeps the release configuration in its database and lets users change it in Slack ([ManoManoTech/homer#225](https://github.com/ManoManoTech/homer/pull/225)). The image pinned in `docker-compose.yml` does not have it. This guide runs a Homer image that does. It records what a test of that change showed in this stack.

## 1. Run that Homer image

Build the image from a Homer checkout of that change (`docker build -t homer:release-config .`), then point the stack at it with a `docker-compose.override.yml` next to `docker-compose.yml`:

```yaml
services:
  homer:
    image: homer:release-config
```

Back up the database before the first start, because the new image runs a migration:

```bash
docker compose up -d postgres
docker compose exec postgres sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' > homer-backup.sql
```

Then `./start-tunnels.sh`. To go back, delete the override file: the migration only adds a table, so the pinned image runs on the same database.

## 2. What happens to `projects.json`

- At its first start, Homer copies `homer-config/projects.json` into a `ReleaseConfigs` table, and records the import in a `ReleaseConfigImports` table. Its log says `Imported <n> release configuration(s) from projects.json. The file is not read again.`
- After that, a change in `projects.json` has no effect.
- The import runs one time. If you remove every configuration in Slack and restart Homer, nothing comes back.
- To import the file again, delete the rows of `ReleaseConfigImports` and restart Homer: `docker compose exec postgres sh -c 'psql -U "$POSTGRES_USER" "$POSTGRES_DB" -c "DELETE FROM \"ReleaseConfigImports\""'`. Homer then copies the entries of the projects that have no configuration.
- While Homer starts, it answers 503 to Slack, GitLab and GitHub. A command sent in that time fails: send it again.

## 3. Manage the configuration in Slack

- `/homer release config` opens a modal to create, change or remove a release configuration.
- `/homer release config <gitlab|github> <project id or path>` opens one project from any channel. Give the numeric id or the exact path, such as `group/project`: a part of the name is not enough.
- `/homer release` lists the projects whose release channel is the current channel. A new configuration starts with the current channel as its release channel: change it if the project is released from another one.
- Homer posts each change in the release channel and the notification channels of the project. Invite the app to these channels.
- While a release of a project is in progress, Homer refuses a change of its release manager or release channel, and its removal.

## 4. The release manager plugin

The modal offers a release manager only for the providers that it declares. `homer-plugins/release/simpleReleaseManager.js` declares `providers: ["gitlab"]`. A plugin with no `providers` still loads and its projects still release, but the modal does not offer it for a new configuration.

A plugin must be one file directly in the mounted `plugins/release` directory, with a name made of letters, digits, `_` and `-`.

## 5. The search (optional)

With many projects, the list of the modal can become a search. Set `RELEASE_CONFIG_SEARCH=true` in `.env`, then `docker compose up -d homer`.

The search needs the "Options Load URL" of the Slack app (Interactivity & Shortcuts → Select Menus). `start-tunnels.sh` sets it at each run when `SLACK_APP_ID` is set, and prints an `options load:` line. Without `SLACK_APP_ID`, set it by hand to the same value as the interactivity Request URL.
