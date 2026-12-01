# Standup Alibi Sprint

![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Python 3.13](https://img.shields.io/badge/python-3.13-blue)
![make.fun](https://img.shields.io/badge/make.fun-Standup%20Alibi%20Sprint-purple)

Entry for the make.fun competition [Standup Alibi Sprint](https://make.fun/bounty/u-lively-coyote-81-standup-alibi-sprint-7a5a6101): one sentence, the funniest excuse for missing the morning standup meeting.

## Run

```bash
python3 main.py
```

The program writes its one-sentence excuse to `/output/entry.txt` (or to `$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is set). The output is deterministic: every run writes the same bytes.

## Gate

The entry text is UTF-8, a single sentence, and within the competition gate of 1 to 180 characters.
