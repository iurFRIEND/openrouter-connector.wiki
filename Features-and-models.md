# Features and models

Which Assistant features appear depends entirely on the models you select. The app does not guess: it reads the
input and output modalities of each selected model from the OpenRouter catalog and registers the matching providers.

## What each modality gives you

### Text models

Every selected text model registers 15 providers:

free prompt · chat · chat with tools (agent) · summarize · headline · topics · context write · reformulate ·
proofread · change tone · formalization · simplification · reformat paragraphs · translate · emoji

### Text models that accept image input

Two more providers, for a total of 17:

analyze images · optical character recognition (OCR)

OCR accepts images (`image/png`, `image/jpeg`, `image/webp`, `image/gif`) and PDF files (`application/pdf`). At most
10 files per request, at most 50 MB in total.

### Image models

Image generation, through the dedicated OpenRouter image API. Optional task parameters:

* **Aspect ratio** — `auto`, `1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `3:2`, `2:3`. `auto` lets the provider choose.
* **Quality** — `auto`, `low`, `medium`, `high`. Ignored by models without a quality setting.

### Speech-to-text models

Audio transcription, through the dedicated OpenRouter transcription API, with an optional language parameter.

### Text-to-speech models

Speech generation, through the dedicated OpenRouter speech API. Optional task parameters:

* **Voice** — offered as a drop-down when the catalog knows the model's voices, as free text otherwise. Falls back
  to the default voice from the admin settings.
* **Speed** — 1 is normal speed. Ignored by models without a speed setting.

## Languages

Translation and transcription offer around 100 languages, listed by ISO 639-1 code and endonym — English, 中文,
Deutsch, Español, Русский, 한국어, Français, 日本語 and so on. The full list is
`Application::LANGUAGE_CODES_AND_ENDONYMS` in
[`lib/AppInfo/Application.php`](https://github.com/iurFRIEND/nextcloud-openrouter-connector/blob/main/lib/AppInfo/Application.php).

Whether a model actually handles a given language well is a property of the model, not of this app.

## Picking models

A few things worth weighing:

* **One model can cover everything text.** Selecting a second text model doubles the providers in the AI settings.
  Select several only when you actually want to assign different models to different tasks — for example a cheap,
  fast model for headlines and topics, and a stronger one for free prompt and chat.
* **Image input is worth having** if anyone will use image analysis or OCR. The app enables those providers
  automatically when the model's catalog entry lists `image` as an input modality.
* **Chat with tools** requires a model that supports tool calling; a model without it will fail the task rather
  than silently ignoring the tools.
* **Free models** exist on OpenRouter (usually with a `:free` suffix) and are useful for a trial run, but they are
  heavily rate-limited — expect the retry behaviour described in [[Troubleshooting]].
* **Context length** matters for long documents. The app chunks long inputs (default 10 000 tokens per chunk), but
  chunking is not free: each chunk is a separate request, and summaries of chunks are of lower quality than a
  summary of the whole document.

## Long inputs

Text longer than the configured chunk size is split and processed chunk by chunk, and the results are joined. With
chunk size `0` the whole text is sent in one request, which fails if it exceeds the model's context window. Roughly
three characters count as one token when the app measures the input.

## How the catalog is filtered

| Modality | Source |
| --- | --- |
| Text | the general model list (`GET /models`) |
| Image | the image model list (`GET /images/models`) |
| Speech-to-text | `GET /models?output_modalities=transcription` |
| Text-to-speech | `GET /models?output_modalities=speech` |

The result is sorted by display name and cached for one hour per modality. A model ID typed in by hand is looked up
individually (`GET /models/{id}`); if that fails, the model is registered as text-only under its own ID.
