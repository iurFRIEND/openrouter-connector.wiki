# Releasing

## One-time: register the app

Before the first release, the app needs an App Store certificate.

1. Generate a key and a certificate request:

```bash
mkdir -p ~/.nextcloud/certificates && cd ~/.nextcloud/certificates
openssl req -nodes -newkey rsa:4096 \
  -keyout openrouter_connector.key \
  -out openrouter_connector.csr \
  -subj "/CN=openrouter_connector"
```

2. Open a pull request adding `openrouter_connector/openrouter_connector.csr` to
   [nextcloud/app-certificate-requests](https://github.com/nextcloud/app-certificate-requests).
3. Store the issued certificate as `~/.nextcloud/certificates/openrouter_connector.crt`.
4. Register the app at <https://apps.nextcloud.com/developer/apps/new> with the certificate and the signature of the
   app ID:

```bash
echo -n "openrouter_connector" | \
  openssl dgst -sha512 -sign ~/.nextcloud/certificates/openrouter_connector.key | \
  openssl base64
```

The private key is a credential. Keep it outside any project folder, `chmod 600`, and never commit it or paste it
anywhere. The CI needs it as the repository secret `APP_PRIVATE_KEY`.

## Required repository secrets

| Secret | Used for |
| --- | --- |
| `APP_PRIVATE_KEY` | signing the release archive |
| `APPSTORE_TOKEN` | uploading the release to the App Store |

The certificate itself is fetched by the workflow from
[nextcloud/app-certificate-requests](https://github.com/nextcloud/app-certificate-requests); only the key is a
secret.

## Cutting a release

1. Bump `<version>` in `appinfo/info.xml` **and** `version` in `package.json` — they must match.
2. Move the `Unreleased` entries in `CHANGELOG.md` under a new `## X.Y.Z - YYYY-MM-DD` heading.
3. Check whether `<nextcloud min-version max-version>` in `appinfo/info.xml` still fits.
4. Merge that to `main` through a pull request.
5. Tag and push:

```bash
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin vX.Y.Z
```

6. Create the GitHub release for the tag, with the changelog section as the body.

The **Build and publish app release** workflow then builds the frontend, packages the app with
[krankerl](https://github.com/ChristophWurst/krankerl), signs it, attaches the archive to the release and uploads it
to the App Store.

## Releasing by hand

If the workflow is unavailable:

```bash
make appstore     # clean, build, package with krankerl
```

Then upload the archive URL and its signature at
<https://apps.nextcloud.com/developer/apps/releases/new>.

## Versioning

[Semantic Versioning](https://semver.org/spec/v2.0.0.html), and the changelog follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

Treat a change to a provider ID or a task type ID as **breaking**: it silently resets the administrator's task
assignments in the AI settings. See [[Architecture]].

## After the release

* Check that the release shows up at <https://apps.nextcloud.com/apps/openrouter_connector>.
* Verify the update path on a test instance (`occ app:update openrouter_connector`), and confirm the task
  assignments in the AI settings are still there.
