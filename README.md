# testimonial-request

People asking a client for a quote.

One question. The project name appears. No pleading line.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/testimonial-request
```

Manual:

```bash
cp -r skills/testimonial-request ~/.claude/skills/testimonial-request
```

## Command

```bash
python skills/testimonial-request/scripts/check.py check skills/testimonial-request/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
