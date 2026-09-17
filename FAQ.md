# FAQ

**Do users need their own OpenRouter account?**
No. There is one API key for the whole instance, configured by the administrator. All usage is billed to that key.

**Can I limit which users may use it?**
Not in this app. Access is controlled by the server's task processing and by the Assistant app — restrict the
Assistant app to the groups you want.

**How much does it cost?**
Whatever OpenRouter charges for the model, per request. The app adds nothing and spends nothing on its own: only
tasks that users or apps start cause requests. Watch usage at [openrouter.ai/activity](https://openrouter.ai/activity)
— the app identifies itself there with the `X-Title` header.

**Can I use free models?**
Yes, models with a `:free` suffix work. They are rate-limited hard, so run dedicated background workers — see
[[Troubleshooting]].

**Why are there so many providers in the AI settings?**
Every selected text model registers 15 providers (17 with image input), one per task type, so you can assign
different models to different tasks. Select fewer models if the list is unwieldy.

**Can I use one model for everything?**
Yes. Select one text model and assign it to every text task type. Image generation, transcription and speech need
models of those modalities.

**Will my task assignments survive an update?**
Yes. Provider IDs are derived from the model ID and the task type, not from a database row — see [[Architecture]].
They also survive removing and re-adding the same model.

**My model is not in the list.**
Type the ID in by hand. The catalog is cached for an hour, and hand-typed IDs are looked up individually. An
unknown ID is registered as text-only.

**Does the app support streaming responses?**
No. Task processing in Nextcloud is job-based: a task runs to completion in a background job and the result appears
when it is done.

**Does it work without the Assistant app?**
The providers are registered either way, and other apps can use them through task processing. The Assistant app is
what gives users a UI.

**Is my data used for training?**
That depends on the model provider, not on this app. The admin settings can restrict routing to providers that do
not store or train on data, and to zero-data-retention endpoints — for text tasks only. Read
[[Privacy and data flow]] before relying on it.

**Can I run the models on my own hardware?**
Not through this app — OpenRouter is a hosted API. If on-premises inference is the goal, use a local backend app
instead.

**Which Nextcloud versions are supported?**
34 only, as declared in `appinfo/info.xml`. Newer Nextcloud releases need a version bump and a re-test.

**Something fails and the message is vague.**
The user-facing messages are deliberately short. The full reason, including the upstream provider, is in
`nextcloud.log` — see [[Troubleshooting]].
