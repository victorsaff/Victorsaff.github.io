# Bot Network status page

Mobile-first status board for Victor's AI bots, served at `/bots/`.

The page is static HTML/CSS/JS. It loads live data from `status.json` (cache-busted on each fetch). To update statuses, edit only `status.json`.

## `status.json` schema

```json
{
  "updated": "ISO-8601 timestamp with offset",
  "command_center_url": "",
  "usage": {
    "percent": 0,
    "resets": "human-readable reset time in ET"
  },
  "bots": [
    {
      "name": "Display name",
      "id": "bot UUID",
      "status": "Working",
      "note": "One-line public status note"
    }
  ]
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `updated` | string | When this snapshot was written. Shown on the page in Eastern Time. |
| `command_center_url` | string | Optional. URL for the private Command Center dashboard. The **Open Command Center** button is shown only when this field is a non-empty string. Leave it empty or omit it to hide the button. |
| `usage.percent` | number | Weekly usage used, 0–100. |
| `usage.resets` | string | When the weekly usage window resets. |
| `bots[].name` | string | Card title. |
| `bots[].id` | string | Bot id used in the `grokbot://app/v1/agent?id=` deep link. |
| `bots[].status` | string | One of the allowed status values below. |
| `bots[].note` | string | One-line note on the card. Keep this public: no guest names, addresses, door codes, order numbers, or secrets. |

## Allowed `status` values

| Status | Badge | Needs Victor |
| --- | --- | --- |
| `Working` | green | no |
| `Waiting approval` | amber | yes |
| `Waiting on you` | amber | yes |
| `Standstill` | gray | no |
| `Login issue` | red | yes |
| `Idle` | blue | no |

The page sorts cards so bots that need Victor appear first: `Waiting on you`, then `Waiting approval`, then `Login issue`, then the remaining statuses.

Filters:

- **All** — every bot
- **Needs you** — `Waiting on you`, `Waiting approval`, and `Login issue`
- **Working** — `Working`
- **Standstill** — `Standstill`

If `status.json` fails to load, the page shows an error message instead of cards.
