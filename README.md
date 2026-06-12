# UK Wayfinding Directory

A searchable, filterable directory of UK wayfinding consultancies, signage strategy studios, placemaking teams and environmental graphics specialists.

## Live Data

- **30 verified wayfinding entries**
- Extracted from the UK Business Directory where records were explicitly wayfinding-related
- Expanded with a focused deep pass for wayfinding, placemaking, signage strategy and environmental graphics specialists
- Direct website evidence retained in each row via `website`, `notes`, and `source` fields

## Categories

| Category | Description |
|----------|-------------|
| Wayfinding | Wayfinding strategy, signage design, placemaking, environmental graphics, visitor navigation and sign systems |

## Running Locally

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Data Files

- `data/directory-data.json` - live wayfinding directory
- `data/metadata.json` - count, county and category metadata

## Update Notes

This repo was split from `MerlinDog1/uk-business-directory` on 2026-06-12 so wayfinding consultancies can be reviewed and grown separately from the broader UK sign/engraving/trophy directory.
