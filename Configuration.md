# Configuration

Everything is configured in **Administration settings → Artificial Intelligence**, in the
**OpenRouter Connector** section. There are no per-user settings.

## 1. API key

Create a key at [openrouter.ai/keys](https://openrouter.ai/keys), paste it into **API key** and save.

The key is stored as a *sensitive*, *lazy* app config value, which means Nextcloud keeps it encrypted at rest and
never sends it back to the browser. The settings form only receives a `api_key_set` flag. Saving an empty value
deletes the key.

**Check connection** calls the OpenRouter `key` endpoint and shows the label, the usage and the limit of the key.
Use it after every change — a wrong key only shows up as a failed task otherwise.

## 2. Select models

Pick models per modality. Each list is loaded from the OpenRouter catalog and is searchable:

| Section | Filled from | Becomes |
| --- | --- | --- |
| **Text models** | chat models of the catalog | the text task providers, plus image analysis and OCR if the model accepts image input |
| **Image models** | the dedicated OpenRouter image API (`images/models`) | image generation |
| **Speech-to-text models** | models with the `transcription` output modality | audio transcription |
| **Text-to-speech models** | models with the `speech` output modality | speech generation |

Model IDs that are not in the catalog can be typed in by hand (for example a preview or variant ID such as
`openai/gpt-5-mini:nitro`). Unknown models are registered as text-only.

At most **100 models** in total can be selected. Every selected text model creates 15 providers (17 with image
input), so a handful of well-chosen models keeps the AI settings readable.

When the selection changes, the app looks up the display name, the input/output modalities and the available voices
of each selected model and stores them, so providers can be built later without any network request. The catalog
itself is cached for one hour. **Refresh model data** repeats that lookup immediately, for example after a provider
adds a new voice.

## 3. Assign providers to tasks

In the **Artificial Intelligence** section above the app's section, pick the provider you want for each task type.
Providers are named after their model, for example *OpenAI: GPT-5 Mini (OpenRouter)*.

If a task type shows no OpenRouter provider, no selected model covers that modality — see [[Features and models]].

## Privacy options

See [[Privacy and data flow]] for what these actually do.

| Option | Default | Effect |
| --- | --- | --- |
| Only providers that do not store or train on data | off | sends `provider.data_collection: deny` with text requests |
| Only zero data retention providers | off | sends `provider.zdr: true` with text requests |
| Send the address of this instance to OpenRouter | off | adds the `HTTP-Referer` header for OpenRouter's usage attribution |

## Advanced options

| Option | Default | Range | Notes |
| --- | --- | --- | --- |
| Maximum output tokens | 4096 | 1 – 1 000 000 | default *and* upper limit of what a text model may generate per request |
| Request timeout | 240 s | 5 – 3600 s | per HTTP request, not per task |
| Chunk size | 10 000 tokens | 0, or ≥ 500 | long inputs are split into chunks of this size; `0` disables chunking. Roughly three characters per token |
| Default text-to-speech voice | `alloy` | — | used when a task does not specify a voice; the voices of the selected TTS models are offered where the catalog knows them |

Values outside the allowed range are clamped when saved, and again when read, so a hand-edited config cannot put the
app into an invalid state.

## Configuring from the command line

All values are plain app config entries and can be set with `occ`:

```bash
# selected models (JSON arrays)
sudo -u www-data php occ config:app:set openrouter_connector text_models --value '["openai/gpt-5-mini"]'
sudo -u www-data php occ config:app:set openrouter_connector image_models --value '[]'
sudo -u www-data php occ config:app:set openrouter_connector stt_models   --value '[]'
sudo -u www-data php occ config:app:set openrouter_connector tts_models   --value '[]'

# advanced options
sudo -u www-data php occ config:app:set openrouter_connector max_tokens       --value 4096
sudo -u www-data php occ config:app:set openrouter_connector request_timeout  --value 240
sudo -u www-data php occ config:app:set openrouter_connector chunk_size       --value 10000
sudo -u www-data php occ config:app:set openrouter_connector tts_voice        --value alloy

# privacy
sudo -u www-data php occ config:app:set openrouter_connector data_collection_deny --value 1
sudo -u www-data php occ config:app:set openrouter_connector zdr                  --value 1
sudo -u www-data php occ config:app:set openrouter_connector send_referer         --value 0

# list everything (the API key is not printed)
sudo -u www-data php occ config:app:get openrouter_connector text_models
```

Setting `text_models` this way does **not** refresh the model metadata — the model then falls back to its ID as
display name and to text-only capabilities. Open the admin settings once, or use **Refresh model data**, afterwards.

Do not set `api_key` with `occ config:app:set`: it would be stored unencrypted and would end up in your shell
history. Use the admin settings form.

## Full list of config keys

| Key | Type | Notes |
| --- | --- | --- |
| `api_key` | string | encrypted, lazy, write-only through the UI |
| `text_models`, `image_models`, `stt_models`, `tts_models` | array | selected model IDs |
| `model_metadata` | array | name, input/output modalities and voices per selected model |
| `tts_voice` | string | default voice |
| `max_tokens`, `request_timeout`, `chunk_size` | int | advanced options |
| `data_collection_deny`, `zdr`, `send_referer` | bool | privacy options |
| `runtime_text`, `runtime_image`, `runtime_stt`, `runtime_tts` | int | measured runtimes, maintained by the app |

The `runtime_*` values are a low-pass filtered estimate (factor 0.1) of how long a task of that modality takes, fed
back after every run and reported to the server as the expected runtime. Initial values: text 15 s, image 45 s,
speech-to-text 30 s, text-to-speech 20 s. They are not meant to be edited.
