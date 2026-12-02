---
name: pg-no-copy-program
description: "Checks that a COPY statement does not use PROGRAM. Use when writing a COPY or a data load."
license: MIT
---

# No COPY PROGRAM

The statement does not contain from program.

This is for People loading data without shelling out from the database. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "load copy invoices",
  "anchor": "copy invoices",
  "draft": "copy invoices from stdin"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
