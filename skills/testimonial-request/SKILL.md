---
name: testimonial-request
description: "Caps the ask at 90 words, allows one question, and names the project. Use when requesting a testimonial, a review, or a quote from a client."
license: MIT
---

# Testimonial request

One question. The project name appears. No pleading line.

This is for People asking a client for a quote. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the project name and what you want them to comment on.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "project": "Harbor redesign",
  "email": "Hi Nia, would you write two sentences on the Harbor redesign? A no is completely fine."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the ask. Make the no easy.

Ask: Ship it, or change it?
