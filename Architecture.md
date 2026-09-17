# Architecture

A tour of the code, for anyone changing it or debugging it. File paths link into `main`.

## The central idea: providers are data, not classes

A normal Nextcloud app registers its task processing providers as classes in the DI container. This app cannot:
the providers depend on which models the administrator selected, which is only known at runtime.

So instead:

1. [`Application::register()`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/AppInfo/Application.php)
   registers a listener for `GetTaskProcessingProvidersEvent`.
2. [`TaskProcessingProviderListener`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/Listener/TaskProcessingProviderListener.php)
   asks the factory for the current set of providers and hands them to the server.
3. [`ProviderFactory`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/TaskProcessing/ProviderFactory.php)
   builds one provider object per *(selected model, task type)* — **from the app configuration alone, with no network
   request.** That is why the selected models' names and modalities are cached in the config: building providers
   happens on every request that lists them, and must stay cheap.

```
selected models (app config)
        │
        ▼
ProviderFactory ──► 15 text providers per text model
                    + 2 vision providers if the model accepts images
                    + 1 image / stt / tts provider per model of that modality
        │
        ▼
GetTaskProcessingProvidersEvent ──► Nextcloud task processing ──► Assistant
```

## Provider identity

```
openrouter_connector-<slugified model>-<slugified task type>
```

* The model ID has everything outside `A-Za-z0-9._-` replaced by `_`, so `openai/gpt-5-mini` becomes
  `openai_gpt-5-mini`.
* The task type keeps its ID, except that a leading `core:` is dropped — prefixes of other apps are kept, to avoid
  collisions.

Example: `openrouter_connector-openai_gpt-5-mini-text2text`.

The ID is derived from configuration only, never from a database row or a random value. That is what makes the task
assignments in the AI settings survive restarts, updates and even a re-selection of the same model.

The **display name** is `"<model name> (OpenRouter)"`, so an administrator can tell providers apart in the AI
settings.

## Layers

| Layer | Files | Responsibility |
| --- | --- | --- |
| Providers | [`lib/TaskProcessing/`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/tree/main/lib/TaskProcessing) | one class per task type; input/output shapes, prompts, progress reporting |
| API client | [`OpenRouterApiService`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/Service/OpenRouterApiService.php) | every HTTP call, retries, error mapping |
| Catalog | [`ModelCatalogService`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/Service/ModelCatalogService.php) | fetching, filtering and caching the model list; storing metadata of selected models |
| Config | [`SettingsService`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/Service/SettingsService.php) | typed, validated, clamped access to the app config |
| Messages | [`ChatMessageBuilder`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/Service/ChatMessageBuilder.php) | building chat message arrays, attaching images and PDFs |
| Chunking | [`ChunkService`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/Service/ChunkService.php) | splitting long input, ~3 characters per token |
| HTTP | [`ConfigController`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/Controller/ConfigController.php), [`OpenRouterController`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/Controller/OpenRouterController.php) | the admin settings endpoints |
| Frontend | [`src/components/AdminSettings.vue`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/src/components/AdminSettings.vue), `ModelSelector.vue` | the admin settings UI (Vue, built with Vite into `js/`) |

### Provider class hierarchy

```
AbstractProvider                 ID, name, expected runtime, progress, shape defaults
└── AbstractTextProvider         chat completion, chunking, max tokens
    └── AbstractRewriteProvider  the "rewrite this text" family
```

`ProviderFactory::TEXT_PROVIDER_CLASSES` lists the 15 text providers,
`ProviderFactory::VISION_PROVIDER_CLASSES` the two that need image input. Adding a task type means adding a class
and one line to one of those lists.

## OpenRouter endpoints used

Base URL `https://openrouter.ai/api/v1`.

| Endpoint | Used for | Key required |
| --- | --- | --- |
| `POST /chat/completions` | all text tasks, image analysis, OCR | yes |
| `POST /images` | image generation | yes |
| `POST /audio/transcriptions` | speech to text | yes |
| `POST /audio/speech` | text to speech (binary response) | yes |
| `GET /models` | the text catalog, and `?output_modalities=` for stt/tts | no |
| `GET /images/models` | the image catalog | no |
| `GET /models/{id}` | looking up a hand-typed model ID | no |
| `GET /key` | the connection check | yes |

## Request handling

[`OpenRouterApiService::request()`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/Service/OpenRouterApiService.php)
is the single choke point. It:

* refuses early when no key is configured and the endpoint needs one,
* sets `Authorization`, `User-Agent`, `X-Title`, and `HTTP-Referer` when enabled,
* uses the configured timeout and Nextcloud's `IClientService` (so proxy settings apply),
* handles binary responses (audio) separately from JSON,
* treats an `error` object in a `200` body as an error — OpenRouter reports some upstream rate limits that way,
* retries `429` and `503` at most twice, honouring `Retry-After` up to 60 seconds, **only** when
  `PHP_SAPI === 'cli'`,
* reads the status and body off a client exception without depending on Guzzle's classes (they are not public API),
* and maps everything to an `OpenRouterApiException` carrying both a detailed log message and a short, translated,
  user-facing message.

## Routing preferences

The privacy settings become a `provider` object on chat completion requests:

```json
{ "provider": { "data_collection": "deny", "zdr": true } }
```

Only on chat completions — the image, transcription and speech endpoints do not take them. See
[[Privacy and data flow]].

## Runtime estimates

The server wants to know how long a provider takes. The app measures each run and feeds it into a low-pass filter
per modality (`new = 0.9 × old + 0.1 × measured`), stored as `runtime_<modality>` in the app config. Initial values:
text 15 s, image 45 s, speech-to-text 30 s, text-to-speech 20 s.

## Limits worth knowing

| Constant | Value |
| --- | --- |
| `MAX_SELECTED_MODELS` | 100 |
| `MAX_IMAGES_PER_REQUEST` | 10 |
| `MAX_INPUT_FILE_SIZE` | 50 MB total per request |
| `MAX_MAX_TOKENS` | 1 000 000 |
| `MIN`/`MAX_REQUEST_TIMEOUT` | 5 s / 3600 s |
| `MIN_CHUNK_SIZE` | 500 tokens |
| `CHARS_PER_TOKEN` | 3 |
| catalog cache TTL | 3600 s |
| API retries | 2, wait capped at 60 s |

All of them live in
[`lib/AppInfo/Application.php`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/AppInfo/Application.php),
except the last two ([`OpenRouterApiService`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/Service/OpenRouterApiService.php),
[`ModelCatalogService`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/Service/ModelCatalogService.php))
and `CHARS_PER_TOKEN` ([`ChunkService`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/Service/ChunkService.php)).

## HTTP routes

Admin-only, defined in
[`appinfo/routes.php`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/appinfo/routes.php):

| Route | Verb | Purpose |
| --- | --- | --- |
| `/admin-config` | PUT | save the non-secret settings |
| `/admin-config/api-key` | PUT | save the API key |
| `/admin-config/refresh-metadata` | POST | re-read the metadata of the selected models |
| `/models/{modality}` | GET | the catalog for a modality |
| `/key-info` | GET | the connection check |

There is no database schema and no migration step — the app stores nothing outside the app config.
