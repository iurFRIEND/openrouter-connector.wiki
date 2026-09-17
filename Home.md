# OpenRouter Connector for Nextcloud

Connect the Nextcloud Assistant to hundreds of AI models through [OpenRouter](https://openrouter.ai) — large
language, image, speech-to-text and text-to-speech models from many providers, behind a single API key.

The app registers [task processing providers](https://docs.nextcloud.com/server/latest/developer_manual/digging_deeper/task_processing.html)
for the models an administrator selects. Every selected model becomes its own set of providers, named after the
model, so different models can be assigned to different tasks in the **Artificial Intelligence** admin settings.

## Start here

| I want to … | Page |
| --- | --- |
| Install the app | [[Installation]] |
| Set up the API key and pick models | [[Configuration]] |
| Know which Assistant features I get | [[Features and models]] |
| Understand what leaves my instance | [[Privacy and data flow]] |
| Fix an error message | [[Troubleshooting]] |
| Read up on the internals | [[Architecture]] |
| Hack on the app | [[Development]] · [[Releasing]] |
| Just get a quick answer | [[FAQ]] |

## At a glance

* **Requires** Nextcloud 34, PHP 8.2–8.5, an OpenRouter API key, and the
  [Assistant app](https://apps.nextcloud.com/apps/assistant) for the user interface.
* **Configured** entirely in *Administration settings → Artificial Intelligence*. There are no per-user settings.
* **Costs** are billed by OpenRouter per request; a few models are free. The app never spends credits on its own —
  only tasks that users or apps start cause requests.
* **Licensed** under [AGPL-3.0-or-later](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/LICENSES/AGPL-3.0-or-later.txt).

## Getting help

* Bugs and feature requests: [issue tracker](https://github.com/iurFRIEND/nextcloud-openrouter-connector/issues)
* Security reports: see [SECURITY.md](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/SECURITY.md)
* Release notes: [CHANGELOG.md](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/CHANGELOG.md)

---

*This wiki documents the app itself. For the OpenRouter API, see the
[OpenRouter documentation](https://openrouter.ai/docs); for Nextcloud AI in general, the
[Nextcloud AI admin manual](https://docs.nextcloud.com/server/latest/admin_manual/ai/overview.html).*
````