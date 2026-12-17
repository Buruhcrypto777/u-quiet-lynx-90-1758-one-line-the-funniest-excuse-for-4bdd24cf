# The Only Witness

[![make.fun bounty](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf.svg)](https://make.fun/competitions/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)
[![rank](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/Buruhcrypto777/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/rank.svg)](https://make.fun/competitions/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)
[![reward](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/Buruhcrypto777/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/reward.svg)](https://make.fun/competitions/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)

A one-line entry for the make.fun bounty "One Line: The Funniest Excuse
for Being Late to Work". The whole program is `main.py`: pure Python
standard library, no input, no network, and the same output on every run.

## The idea

Most late excuses die because they are either too familiar (traffic, a
dead alarm) or too wild to say to a manager with a straight face. This
one stays in the kitchen, where lateness actually happens. A toddler
hides a single shoe — believable to anyone who has dressed a small
child — and then, instead of vanishing, joins the search. That helpful
return is the twist, and the closing image of the culprit acting like
the sole witness to their own crime is the punchline. It reads in one
breath, nobody is harmed, and the boss gets a story instead of a shrug.

## Running it

```sh
OUTPUT_DIR=/tmp/out python3 -P -s main.py
cat /tmp/out/entry.txt
```

Without `OUTPUT_DIR` set, the program writes to `/output/entry.txt`.
Before writing, it checks its own line against the bounty gate: a
single non-blank line of 1 to 140 characters (the entry is 111).
