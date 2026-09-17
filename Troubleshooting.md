# Troubleshooting

## Error messages

These are the messages users see, and what to do about them.

| Message | Cause | What to do |
| --- | --- | --- |
| *No OpenRouter API key is configured.* | no key saved | save a key in the admin settings |
| *The OpenRouter API key is invalid.* (401) | key wrong, revoked or truncated | create a new key and paste it again; use **Check connection** |
| *The OpenRouter account has insufficient credits.* (402) | out of credits | top up at [openrouter.ai/credits](https://openrouter.ai/credits), or select a free model |
| *OpenRouter refused the request: …* (403) | rejected by moderation, or the key lacks permission | the appended message comes from OpenRouter and names the reason |
| *The selected model is not available on OpenRouter.* (404) | model ID wrong, or model retired | re-select the model in the admin settings |
| *The request to OpenRouter timed out.* (408) | slow upstream | raise the request timeout |
| *The OpenRouter rate limit was reached.* (429) | rate limit, upstream or on your key | see [Rate limits](#rate-limits) below |
| *OpenRouter or the model provider is currently unavailable.* (5xx) | upstream outage | retry later; check [status.openrouter.ai](https://status.openrouter.ai) |
| *OpenRouter is currently not reachable.* | no connection from the server | see [Network](#network) below |
| *OpenRouter returned an invalid / unreadable response* | non-JSON or truncated body | check `nextcloud.log`, it holds the first part of the body |
| *OpenRouter did not return an image / a transcription / any audio* | the model answered without the expected payload | usually the wrong model for the modality |

The detailed reason, including the upstream provider name, is logged; the user-facing message is deliberately short.

## Rate limits

`429` and `503` responses are retried automatically — but only under two conditions:

* **at most twice** per request, and
* **only in CLI processes.** In a web request the app fails immediately rather than blocking the request.

The wait comes from the `Retry-After` header and is capped at 60 seconds; if the header asks for longer, the app
does not wait and fails instead. OpenRouter also reports some upstream rate limits with a `200` status and an
`error` object in the body — those are retried the same way.

The practical consequence: **run dedicated background workers.** Without them, task processing happens in web
requests or in cron, and rate limits turn into failed tasks instead of a short delay.

```bash
sudo -u www-data php occ background-job:worker 'OC\TaskProcessing\SynchronousBackgroundJob'
```

Free models (`:free` suffix) are rate-limited hard enough that this matters even for light use.

## No OpenRouter providers in the AI settings

Work through this in order:

1. Is the app enabled? `occ app:list | grep openrouter`
2. Is at least one model selected? `occ config:app:get openrouter_connector text_models`
3. Does the modality match the task? Image generation needs a model in **Image models**, not in **Text models** —
   see [[Features and models]].
4. For image analysis and OCR: does the model's metadata list `image` as an input modality?
   `occ config:app:get openrouter_connector model_metadata`. If not, use **Refresh model data**.
5. Clear the server caches: `occ maintenance:repair`.

## Admin settings section is empty

The frontend bundle is missing. On a source checkout, run `make build` (or `npm ci && npm run build`) in the app
folder; `js/` is not committed. Then reload with a hard refresh.

## Model list stays empty or shows an error

The catalog is fetched live from OpenRouter. The general `models` endpoints are public, so this works even without
a key — if the list is empty, the server cannot reach `openrouter.ai`. See [Network](#network).

The catalog is cached for one hour per modality. A model added to OpenRouter today may not show up until the cache
expires; type the ID in by hand in the meantime.

## Tasks stay "scheduled" forever

This is the server's task processing, not this app. Check that background jobs run at all (*Administration
settings → Basic settings*), and set up the dedicated workers described above.

## Network

The server *and* every background worker host need outgoing HTTPS to `openrouter.ai`. Behind a proxy, configure
Nextcloud's `proxy` and `proxyuserpwd` in `config.php` — the app uses Nextcloud's HTTP client and inherits those
settings. Quick test from the server:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://openrouter.ai/api/v1/models
```

`200` means the path is clear.

## Reading the log

```bash
sudo -u www-data php occ log:watch                 # live
grep openrouter_connector /var/log/nextcloud.log   # after the fact
```

Useful entries the app writes:

* `OpenRouter API error <status> for <endpoint>` — with the response body (first 2000 characters)
* `OpenRouter answered <status> for <endpoint>, retrying in <n> seconds` — a retry happened
* `OpenRouter connection error for <endpoint>` — the request never reached the API
* `Could not load the OpenRouter <modality> model catalog` — catalog refresh failed, metadata kept as-is

## Checking the key from the command line

The admin settings' **Check connection** button calls `GET /key`. The same information, using the key directly:

```bash
curl -sS -H "Authorization: Bearer $OPENROUTER_API_KEY" https://openrouter.ai/api/v1/key
```

It returns the label, usage and limit of the key. Do not paste the key into a chat, a ticket or a shell you do not
control — use an environment variable as above, and rotate the key if it was ever exposed.

## Still stuck

Open an issue with the app version, the Nextcloud version, the selected model, and the relevant `nextcloud.log`
lines (with any key or prompt content removed):
<https://github.com/iurFRIEND/nextcloud-openrouter-connector/issues>
