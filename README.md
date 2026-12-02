# mongo-auth-source-choice

People setting authSource to a database that exists.

The auth source is one of the known databases.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/mongo-auth-source-choice
```

Manual:

```bash
cp -r skills/mongo-auth-source-choice ~/.claude/skills/mongo-auth-source-choice
```

## Command

```bash
python skills/mongo-auth-source-choice/scripts/check.py check skills/mongo-auth-source-choice/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
