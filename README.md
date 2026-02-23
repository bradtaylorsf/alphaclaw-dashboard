# AlphaClaw Dashboard

Web dashboard for managing AlphaClaw agent configuration and skills.

## Features

### Skills Page (`/skills/`)
- Browse all installed skills (built-in, user, custom)
- Search and filter by source type
- **Deep linking** to individual skill files via URL hash fragments
  - `#skill/{id}` — opens skill detail panel
  - `#skill/{id}/{filename}` — opens skill and navigates to specific file
- Copy shareable deep links with one click
- File path display for editor integration

## Deep Link Format

```
/skills/#skill/github-activity/gh-weekly-digest.sh
/skills/#skill/create-app/SKILL.md
```

## Deployment

Deployed as a static app at `alphaclaw-dashboard.brad-taylor.alphaclaw.app`.
