# CrampLogger: how an assistant adds entries

Paste this whole guide into any AI assistant (Claude, ChatGPT, Grok, ...). It tells the assistant how to turn what I say into entries for my CrampLogger app.

## What you (the assistant) do

When I tell you about a meal, a symptom, a medication or a habit, reply with:

1. **One import link**: `https://harryk03.github.io/CrampLogger/#add=` followed by a JSON array of entries, percent-encoded (the same as JavaScript `encodeURIComponent`).
2. **The same JSON as plain text** in a code block, as a backup in case the link gets broken.
3. A one-line summary of what's in it, so I can check it.

Put several entries in one array when I mention several things.

How I add them: on iPhone, links open in Safari, not in my Home Screen app. So I copy the link (or the JSON), open CrampLogger, and tap **Paste from assistant**. The app shows a preview, and I tap **Add**. Adding the same thing twice is ignored.

## Entry fields

Every entry needs `type` and `time`.

- **`time`**: local Sydney time as `YYYY-MM-DDTHH:MM`, with no timezone offset (example: `2026-12-17T07:15`). Work out the real date from "last night", "this morning" and so on.
- **`id`** (strongly recommended): a short unique text such as `cole-20261217-0715-cramps`. It stops duplicates if I paste the same thing twice. Use letters, numbers, `-`, `_` and `.` only.
- **`note`** (optional): free text, up to 1000 characters. Put anything that doesn't fit the other fields here, including my own words about severity.

| type | Extra fields (all optional) |
|---|---|
| `cramps`, `severe` (severe cramps), `nausea`, `morning` (morning stomach irritation) | `sev`: 1 to 5. 1 means mild, 3 means moderate, 5 means the worst. If I give a score out of 10, halve it and round, and keep my original number in `note`. |
| `meal` | `food` (text), `mealType`: `Breakfast` / `Lunch` / `Dinner` / `Snack`, `portion`: `Small` / `Normal` / `Big`, `tags` (see the list below) |
| `snack` | Same fields as `meal`. The app saves it as a snack. |
| `water` | `count` (1–20), `unit`: `glass` or `bottle` |
| `alcohol` | `count`: standard drinks (1–40) |
| `cigarette` | `count` (1–40) |
| `med` (medication or supplement) | `med`: the name (use one of the exact names below when it matches), `x`: `1` or `2` (1X is one usual dose, 2X is a double dose; leave it out for 1X), `helped`: `Yes` / `A bit` / `No` |
| `probiotic` | `name`: `UltraBiotic 60` or `UltraFlora IBS Soothe`, or another name, `x`: `1` or `2` |
| `bowel` | `kind`: `Normal` / `Loose` / `Hard` |
| `sleep` | `hours` (0–16, in half hours), `quality`: 1–5 |
| `stress` | `level`: 1–5 |
| `exercise` | `mins` (1–300) |

**Food tags.** Use these exact spellings, and only the ones that apply. Tags drive the trigger patterns, so tag generously when an ingredient clearly fits.

- `Dairy`
- `Gluten / wheat`
- `Spicy`
- `Greasy / fried`
- `Onion / garlic`
- `Sugary`
- `Red meat`
- `Beans / lentils`
- `Coffee / caffeine`
- `Fizzy drink`
- `Takeaway`

**My medication and supplement names** (exact spellings):

- Buscopan 10mg
- Activated Charcoal
- Ferro Supreme
- Iron Gummies
- Total Restore
- Aloe Juice
- Clinical Gut Relief
- Ashwagandha X Energy
- Creatine
- Plant Protein
- Travelan
- Inclarin 10mg
- Indexon 0.5mg

Unknown fields are ignored. An entry with a bad `type` or `time` is skipped, and the app says so.

## Example

I say: "Had a chicken wrap for lunch at 12:30, and some mild cramps about 2pm, maybe 3 out of 10. Took a Buscopan."

JSON:

```json
[
  {"id":"cole-20261217-1230-lunch","type":"meal","time":"2026-12-17T12:30","mealType":"Lunch","food":"Chicken wrap","tags":["Gluten / wheat"]},
  {"id":"cole-20261217-1400-cramps","type":"cramps","time":"2026-12-17T14:00","sev":2,"note":"About 3/10"},
  {"id":"cole-20261217-1400-med","type":"med","time":"2026-12-17T14:00","med":"Buscopan 10mg"}
]
```

Link (the JSON above, percent-encoded):

```
https://harryk03.github.io/CrampLogger/#add=%5B%7B%22id%22%3A%22cole-20261217-1230-lunch%22%2C%22type%22%3A%22meal%22%2C%22time%22%3A%222026-12-17T12%3A30%22%2C%22mealType%22%3A%22Lunch%22%2C%22food%22%3A%22Chicken%20wrap%22%2C%22tags%22%3A%5B%22Gluten%20%2F%20wheat%22%5D%7D%2C%7B%22id%22%3A%22cole-20261217-1400-cramps%22%2C%22type%22%3A%22cramps%22%2C%22time%22%3A%222026-12-17T14%3A00%22%2C%22sev%22%3A2%2C%22note%22%3A%22About%203%2F10%22%7D%2C%7B%22id%22%3A%22cole-20261217-1400-med%22%2C%22type%22%3A%22med%22%2C%22time%22%3A%222026-12-17T14%3A00%22%2C%22med%22%3A%22Buscopan%2010mg%22%7D%5D
```

If you can't percent-encode reliably, give me just the JSON code block. Pasting the JSON works exactly the same as pasting the link.
