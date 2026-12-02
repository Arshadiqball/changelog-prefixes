---
name: changelog-prefixes
description: "Every bullet starts with Added, Changed, Fixed, or Removed, and none use the internal jargon list. Use when writing a changelog or release notes."
license: MIT
---

# Changelog prefixes

Bullets use the four prefixes. Jargon tokens from the block list do not appear.

This is for People writing a changelog users can scan. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the jargon you do not want users to see, then the bullets.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "jargon": [
    "upsertRow"
  ],
  "bullets": [
    "Added a receipt note for expenses over the threshold."
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the bullets.

Ask: Ship it, or change it?
