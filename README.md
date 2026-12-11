# Sufu Apps Catalog

Public remote catalog for **My Apps (我的应用)** across Sufu Inc. Android & iOS applications.

## Raw JSON Endpoint

```
https://raw.githubusercontent.com/SufuTeam/sufu-apps-catalog/main/apps.json
```

## How Apps Consume This Catalog

1. On opening Settings, the app fetches `apps.json` asynchronously (with ETag / local disk cache).
2. Apps filter out their own `packageName` and render the latest remote app names, descriptions, and `icons/<id>.png` artwork matching the user's active locale (`en`, `zh-CN`, `zh-TW`, `ja`, `ko`, `es`, `pt-BR`, `de`, `fr`, `hi`, `id`, `vi`).
3. If offline or unreachable, the app seamlessly falls back to its cached snapshot or bundled local catalog.

## Updating Apps / Logos

Edit `apps.json` and replace/add `icons/<id>.png`, then push to `main`. All installed Sufu apps automatically reflect the update without requiring a Play Store release.
