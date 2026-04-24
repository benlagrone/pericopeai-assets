# PericopeAI Assets

Shared static asset library for PericopeAI and True Vine OS frontends.

The first asset family is `scriptorium-icons`: custom SVG icon+text button glyphs inspired by illuminated monastic manuscript initials. Assets are versioned by URL so clients can cache them aggressively.
The second asset family is `scriptorium-initials`: reusable ornamental frames for illuminated scripture initials, with the letter itself still rendered as live text by the client.

## Public URL Contract

Intended production base URL:

```text
https://assets.pericopeai.com/
```

Versioned icon URLs:

```text
https://assets.pericopeai.com/scriptorium-icons/v1/manifest.json
https://assets.pericopeai.com/scriptorium-icons/v1/sprite.svg
https://assets.pericopeai.com/scriptorium-icons/v1/daily-opening.svg
https://assets.pericopeai.com/scriptorium-initials/v1/manifest.json
https://assets.pericopeai.com/scriptorium-initials/v1/frame-gold.svg
```

## Rules

- Keep SVGs script-free.
- Do not use external references, remote fonts, or `foreignObject`.
- Use visible button text in product UIs. These icons are decorative and should be rendered with `aria-hidden="true"`.
- Add new versions under a new immutable path, for example `scriptorium-icons/v2/`.

## Local Check

```bash
docker build -t pericopeai-assets:local .
docker run --rm -p 13084:80 pericopeai-assets:local
curl -fsS http://127.0.0.1:13084/healthz
curl -fsS http://127.0.0.1:13084/scriptorium-icons/v1/manifest.json
```
