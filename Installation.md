# Installation

## Requirements

| | |
| --- | --- |
| Nextcloud | 34 (`min-version` and `max-version` in `appinfo/info.xml`) |
| PHP | 8.2 – 8.5 |
| Assistant app | [assistant](https://apps.nextcloud.com/apps/assistant), to use the features from the user interface |
| Account | An [OpenRouter](https://openrouter.ai) account with an API key and credits (a few models are free) |
| Network | Outgoing HTTPS to `openrouter.ai` from the Nextcloud server and from the background job workers |

The app has no database tables and no per-user data; everything it stores lives in the app configuration.

## From the App Store

Install **OpenRouter Connector** from the Nextcloud App Store (categories *Integration* and *AI*), either in
*Apps → Integration* in the web interface or with

```bash
sudo -u www-data php occ app:install openrouter_connector
```

## From source

```bash
cd /path/to/nextcloud/custom_apps
git clone https://github.com/iurFRIEND/nextcloud-openrouter-connector.git openrouter_connector
cd openrouter_connector
make build            # npm ci && npm run build
sudo -u www-data php ../../occ app:enable openrouter_connector
```

> **The app folder must be named `openrouter_connector`.** That is the app ID, and Nextcloud resolves the app by
> folder name. Cloning without the target name gives you `nextcloud-openrouter-connector`, and the app will not load.

The frontend bundle in `js/` is **not** committed — a source checkout without `make build` shows an empty admin
settings section.

## After installing

1. Configure the API key and select models: [[Configuration]]
2. Assign the providers to task types in *Administration settings → Artificial Intelligence*.
3. Set up background workers so tasks are not picked up only every few minutes:

```bash
sudo -u www-data php occ background-job:worker 'OC\TaskProcessing\SynchronousBackgroundJob'
```

Run these as a service (systemd unit or similar) as described in
[Improve AI task pickup speed](https://docs.nextcloud.com/server/latest/admin_manual/ai/overview.html#improve-ai-task-pickup-speed).
Without dedicated workers, tasks wait for the regular cron run.

> Retries after an OpenRouter rate limit only happen in CLI processes (`PHP_SAPI === 'cli'`), so background workers
> also make the app more resilient — see [[Troubleshooting]].

## Updating

Updates from the App Store need nothing extra. After a source update, run `make build` again and check
`occ app:update openrouter_connector`. Provider IDs are derived from the model ID and the task type, so the task
assignments in the AI settings survive updates — see [[Architecture]].

## Uninstalling

```bash
sudo -u www-data php occ app:remove openrouter_connector
```

This removes the app configuration including the stored API key. Revoke the key at
[openrouter.ai/keys](https://openrouter.ai/keys) as well if it is no longer needed.
