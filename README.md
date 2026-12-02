# pg-no-copy-program

People loading data without shelling out from the database.

The statement does not contain from program.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-no-copy-program
```

Manual:

```bash
cp -r skills/pg-no-copy-program ~/.claude/skills/pg-no-copy-program
```

## Command

```bash
python skills/pg-no-copy-program/scripts/check.py check skills/pg-no-copy-program/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
