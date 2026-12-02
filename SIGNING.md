# Self-Signing the Extension for Firefox

Release and Beta builds of Firefox only load **signed** extensions permanently.
This guide shows how to have Mozilla sign the extension as an **unlisted** add-on:
it is signed by Mozilla (AMO) but **not** published in the add-on store.

Result: a signed `.xpi` file you can install permanently in regular Firefox on Linux.

---

## Prerequisites

- A Firefox account (free) with access to <https://addons.mozilla.org/developers/>
- Node.js and npm
- [`web-ext`](https://github.com/mozilla/web-ext):

  ```bash
  npm install -g web-ext
  ```

## One-time setup

### 1. Set a fixed extension ID in `manifest.json`

The ID must be unique and must never change between versions.

```json
{
  "browser_specific_settings": {
    "gecko": {
      "id": "my-extension@example.org"
    }
  }
}
```

Use an email-like string (the domain does not need to be real) or a GUID in braces.

> Newer AMO submissions may also require declaring data collection. If signing
> fails with a validation error about this, add inside `gecko`:
> `"data_collection_permissions": { "required": ["none"] }`
> (adjust to what the extension actually does).

### 2. Create API credentials

1. Open <https://addons.mozilla.org/developers/addon/api/key/>
2. Generate new credentials. You get:
   - **JWT issuer** → used as `--api-key`
   - **JWT secret** → used as `--api-secret`

**Never commit these.** Pass them via environment variables (see below).

---

## Signing

From the extension's directory (the one containing `manifest.json`):

```bash
export WEB_EXT_API_KEY="user:12345:67"       # JWT issuer
export WEB_EXT_API_SECRET="0123456789abcdef" # JWT secret

web-ext sign --channel=unlisted
```

Equivalent with explicit flags:

```bash
web-ext sign --channel=unlisted \
  --api-key="$WEB_EXT_API_KEY" \
  --api-secret="$WEB_EXT_API_SECRET"
```

The signed file is written to `web-ext-artifacts/`, e.g.
`web-ext-artifacts/my_extension-1.0.0.xpi`.

Signing usually takes from a few seconds to a few minutes.

### Excluding files from the package

Keep repo clutter (docs, tests, CI config, this file) out of the `.xpi`:

```bash
web-ext sign --channel=unlisted \
  --ignore-files "SIGNING.md" "README.md" "tests/**" ".github/**" "package*.json"
```

---

## Installing the signed extension

1. Open `about:addons` in Firefox.
2. Click the gear icon → **Install Add-on From File…**
3. Select the signed `.xpi` from `web-ext-artifacts/`.

Alternatively, drag the `.xpi` into the Firefox window, or open it via
`File → Open File…`.

The extension now persists across restarts.

---

## Releasing a new version

1. Bump `"version"` in `manifest.json` (AMO rejects a version that was already signed).
2. Run `web-ext sign --channel=unlisted` again.
3. Install the new `.xpi` the same way; it replaces the old version.

Note: unlisted add-ons do **not** auto-update unless you host an update manifest
and set `browser_specific_settings.gecko.update_url`. Without it, install new
versions manually.

---

## Recommended `.gitignore` entries

```gitignore
web-ext-artifacts/
.env
```

If you keep the credentials in a local `.env` file, load them with
`set -a; source .env; set +a` before signing, and never commit that file.

---

## Troubleshooting

| Problem | Likely cause / fix |
|---|---|
| `Version already exists` | Increase `version` in `manifest.json` and sign again. |
| `The add-on ID is missing` or similar | Add `browser_specific_settings.gecko.id` to the manifest. |
| `401` / auth errors | Wrong or regenerated API credentials; check issuer/secret. |
| Validation errors | Run `web-ext lint` and fix reported problems first. |
| "This add-on could not be installed because it appears to be corrupt" | Unsigned `.xpi`, or the file was modified after signing. Install the file from `web-ext-artifacts/` unchanged. |
| Extension disappears after restart | It was loaded via `about:debugging` (temporary). Install the signed `.xpi` instead. |

Check the manifest and code before signing:

```bash
web-ext lint
```

---

## Alternatives (no signing)

Unsigned extensions can only be installed permanently in **Firefox Developer
Edition, Nightly, ESR, or unbranded builds**, by setting
`xpinstall.signatures.required` to `false` in `about:config`. This does **not**
work in regular Release or Beta builds.
