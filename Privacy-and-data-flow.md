# Privacy and data flow

This app sends user content to a third party. Read this page before enabling it on an instance with sensitive data.

## What leaves the instance

Every task sends its input to `https://openrouter.ai/api/v1`, which routes the request to one of the upstream
providers hosting the selected model. Depending on the task that input is:

* the prompt, the chat history and any instruction text of a text task,
* the images or PDF files attached to an image-analysis or OCR task,
* the audio file of a transcription task,
* the text of a speech-generation task.

**Nextcloud does not mediate this.** The content goes to OpenRouter and then to the model provider, under their
terms, not under yours.

## What is sent alongside

| Header | Always? | Content |
| --- | --- | --- |
| `Authorization: Bearer …` | yes | your OpenRouter API key |
| `User-Agent` | yes | `Nextcloud OpenRouter Connector` |
| `X-Title` | yes | `Nextcloud OpenRouter Connector` — so the app is identifiable in the OpenRouter activity view |
| `HTTP-Referer` | only if enabled | the absolute URL of your Nextcloud instance |

The `HTTP-Referer` header is **off by default**. It exists for OpenRouter's usage attribution; enabling it tells
OpenRouter the address of your instance.

No user names, user IDs, email addresses, file paths or Nextcloud metadata are sent. The request body contains the
model ID, the message content and the generation parameters, nothing else.

## What is stored locally

| | |
| --- | --- |
| API key | app config, encrypted at rest (`sensitive`, `lazy`), never sent to the browser |
| Selected models and their metadata | app config, plain |
| Runtime estimates | app config, plain integers |
| Task inputs and outputs | in the server's task processing tables, as for any AI provider — **not** by this app |

The app writes no logs of prompt content. Error paths log at most the first 2000 characters of an OpenRouter *error*
response body and the first 500 characters of an unparseable response — these can contain fragments of the request
echoed back by the API, so treat `nextcloud.log` with the usual care.

## Routing options

OpenRouter can restrict which upstream providers a request may be routed to. Two of those controls are exposed in
the admin settings:

* **Only providers that do not store or train on data** sends `provider.data_collection: deny`.
* **Only zero data retention providers** sends `provider.zdr: true`.

Both apply to **text tasks (chat completions) only.** Image generation, transcription and speech generation use the
dedicated OpenRouter endpoints, which do not take these routing preferences. If that matters for your instance, do
not select image, speech-to-text or text-to-speech models.

Enabling either option narrows the pool of providers, which can mean a request fails where it would otherwise have
succeeded, or is routed to a slower or more expensive provider.

These are OpenRouter's controls, and this app can only pass them on. Verify what they cover against the
[OpenRouter privacy documentation](https://openrouter.ai/docs/guides/privacy/provider-logging), and read the terms
of the model providers you select.

## Ethical AI rating

Nextcloud's [Ethical AI Rating](https://nextcloud.com/blog/nextcloud-ethical-ai-rating/) for this app depends on the
model:

* **Proprietary models** (OpenAI, Anthropic, Google, …): 🔴 — training and inference software is proprietary, the
  models cannot be run on-premises, the training data is not available.
* **Open-weight models** (Llama, Mistral, Qwen, DeepSeek, …): 🟡 — the weights are freely available and could be run
  on-premises, but the training data usually is not.

Note that routing through OpenRouter means even an open-weight model runs on someone else's hardware. If
on-premises inference is the goal, use a local backend app instead of this one.

## Checklist before rolling out

1. Decide whether sending user content to OpenRouter is acceptable under your data protection rules, and document
   the decision.
2. Enable the two routing options if you need them, and accept that they cover text tasks only.
3. Leave `HTTP-Referer` off unless you want OpenRouter to see your instance address.
4. Review the terms of the specific model providers you select, not just OpenRouter's.
5. Tell your users which model their data goes to — the provider names in the Assistant make this visible, since
   every provider is named after its model.
