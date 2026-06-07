# App Content Repository

Centralized public content repo for FutureConnect apps.

## Structure

```
app_content/
├── bhakti_sangrah/
│   └── content/
│       ├── version.json
│       ├── meta.json
│       ├── deities.json
│       ├── aartis.json
│       ├── chalisas.json
│       ├── mantras.json
│       ├── bhajans.json
│       ├── stotras.json
│       └── shloks.json
└── [future apps here]
```

## Bhakti Sangrah Content

When you update Bhakti Sangrah content:

1. Edit files in `bhakti_sangrah/content/`
2. Update `version.json` with new Unix timestamp
3. Commit and push
4. App detects update on next restart (automatic)

### Example Update

```bash
cd bhakti_sangrah/content
# Edit aartis.json
# Update version.json timestamp
git add aartis.json version.json
git commit -m "content: update ganesh aarti"
git push origin main
```
