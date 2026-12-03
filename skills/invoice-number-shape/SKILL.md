---
name: invoice-number-shape
description: "The number looks like INV-1042. Use when writing this id."
license: MIT
---

# Invoice number

The number looks like INV-1042.

This is for People numbering an invoice. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Write the id in the required shape.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "value": "INV-1042"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the id.

Ask: Ship it, or change it?
