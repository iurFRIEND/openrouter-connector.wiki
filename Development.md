# Development

## Setting up

Clone into the `custom_apps` folder of a Nextcloud 34 instance, **as `openrouter_connector`** — the folder name is
the app ID:

```bash
cd /path/to/nextcloud/custom_apps
git clone git@github.com:iurFRIEND/nextcloud-openrouter-connector.git openrouter_connector
cd openrouter_connector

composer install       # php-cs-fixer, psalm, phpunit, OCP stubs
npm ci                 # frontend dependencies
npm run dev            # build the frontend once
sudo -u www-data php ../../occ app:enable openrouter_connector
```

`npm run watch` rebuilds on change. The bundle goes to `js/`, which is not committed.

## Everyday commands

| Command | Does |
| --- | --- |
| `make build` | `npm ci && npm run build` |
| `make dev` | `npm ci && npm run dev` |
| `make lint` | `php -l`, php-cs-fixer, psalm, eslint, stylelint |
| `make test` | PHPUnit unit tests |
| `make clean` | remove build output |
| `make appstore` | clean, build and package with krankerl |

CI runs the same checks: *Lint php*, *Lint php-cs*, *Static analysis* (psalm), *Lint eslint*, *Node build*,
*PHPUnit* and *REUSE Compliance Check*. Run `make lint && make test` before opening a pull request and you will not
be surprised.

> If `psalm` or `phpunit` fail on your machine with a missing extension (commonly `php-xml`), run the PHP tooling
> inside the container or environment that has the full PHP setup, rather than installing packages ad hoc.

## Layout

```
appinfo/     info.xml (app metadata, dependencies, description) and routes.php
lib/
  AppInfo/       Application: constants, event listener registration
  Controller/    the admin settings endpoints
  Listener/      hands the built providers to the server
  Service/       API client, model catalog, settings, message builder, chunking
  Settings/      the admin settings section
  TaskProcessing/  one class per task type, plus the factory and the base classes
src/         Vue admin settings (built into js/ by Vite)
templates/   the settings template
tests/Unit/  PHPUnit tests
```

See [[Architecture]] for how these fit together.

## Tests

```bash
make test                                  # everything
vendor/bin/phpunit -c tests/phpunit.xml    # directly
vendor/bin/phpunit -c tests/phpunit.xml --filter ProviderFactory
```

The suite covers `ChatMessageBuilder`, `ChunkService`, `OpenRouterApiService`, `SettingsService`, `ProviderFactory`
and the provider classes. They are unit tests against mocks — no Nextcloud server and no network needed. Note that
`OpenRouterApiService::wait()` is `protected` precisely so tests can override it and not sleep through retries.

## Adding a task type

1. Add a class in `lib/TaskProcessing/`, extending `AbstractTextProvider` (or `AbstractRewriteProvider` for a
   rewrite-style task), implementing `getTaskTypeId()` and the shape methods it needs.
2. Register it in `ProviderFactory::TEXT_PROVIDER_CLASSES`, or in `VISION_PROVIDER_CLASSES` if it needs a model with
   image input.
3. Add it to `ProvidersTest`.
4. Mention it in `README.md`, `appinfo/info.xml` and `CHANGELOG.md`.

Provider IDs are derived from the model ID and the task type ID, so a new task type gets stable IDs for free — but
**renaming a task type ID changes every provider ID** and silently drops the administrator's assignments. Don't.

## Conventions

* Every file needs an SPDX header with the copyright line and `AGPL-3.0-or-later`; the repository is
  [REUSE](https://reuse.software) compliant and CI enforces it.
* PHP follows the Nextcloud coding standard via php-cs-fixer (`.php-cs-fixer.dist.php`); tabs for indentation.
* Psalm runs over `lib/`; keep the psalm types (`@psalm-type ModelMetadata`, `list<string>`, …) accurate.
* User-facing strings go through `IL10N::t()`. Add a `// TRANSLATORS` comment wherever a placeholder needs context.
* Log messages are English and not translated; user-facing exception messages are translated. `OpenRouterApiException`
  carries both.
* Never log prompt or file content.

## Contributing

Branch off `main` (`fix/…`, `feature/…`, `docs/…`), run `make lint && make test`, open a pull request. By
contributing you agree that your contribution is licensed under AGPL-3.0-or-later. Full text:
[CONTRIBUTING.md](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/CONTRIBUTING.md).
