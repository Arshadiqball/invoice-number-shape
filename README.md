# invoice-number-shape

People numbering an invoice.

The number looks like INV-1042.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/invoice-number-shape
```

Manual:

```bash
cp -r skills/invoice-number-shape ~/.claude/skills/invoice-number-shape
```

## Command

```bash
python skills/invoice-number-shape/scripts/check.py check skills/invoice-number-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
