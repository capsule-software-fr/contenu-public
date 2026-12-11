# Turnover log (prototype P4)

*Genere par IA (generated with AI, Claude), reviewed by an automated agent. Free prototype, not for sale. Tested only on made-up data: check it before you rely on it.*

A tiny Python script that records the real minutes of each step of a rental turnover and tells you which step is furthest above its target. No network, no dependencies, no account. Your data stays in a CSV file next to the script.

## What you need
Python 3.8 or newer. Nothing else.

## Use
Record one turnover (7 whole numbers, the minutes of steps 0 to 6 of the turnover checklist, in order):

    python turnover_log.py add --property "Flat A" --steps 3,12,25,40,12,9,4 --date 2026-12-01

See your averages (last 3 turnovers by default; add `--property` to filter):

    python turnover_log.py stats --property "Flat A" --last 3

Example output on made-up data:

    Average over 3 turnover(s):
      clean        avg  41.0 min   target  35   gap  +6.0
      TOTAL        avg  99.7 min   target  90
    Slowest versus target: clean (+6.0 min). Start saving time there.

## The 7 steps
before you enter, first walk-through (photos), strip and reset, clean, restock, final check as the next guest, log it. Default targets: 2, 10, 20, 35, 10, 10, 3 minutes (90 in total, one-bedroom). They are starting points, not measurements: change the `TARGETS` list in the script to yours.

## Limits
- It records minutes you type in; it does not time anything.
- Three turnovers are a small sample; larger or more complex properties take longer.
- Input is checked (7 whole numbers between 0 and 600, real dates) and errors are one line, but the script has not been tested beyond the cases above.
- The data file is plain text: do not put guests' names or contact details in the `--issues` text.

## Licence
Free to use and adapt. No warranty.
