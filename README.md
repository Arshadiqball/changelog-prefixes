# changelog-prefixes

People writing a changelog users can scan.

Bullets use the four prefixes. Jargon tokens from the block list do not appear.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/changelog-prefixes
```

Manual:

```bash
cp -r skills/changelog-prefixes ~/.claude/skills/changelog-prefixes
```

## Command

```bash
python skills/changelog-prefixes/scripts/check.py check skills/changelog-prefixes/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
