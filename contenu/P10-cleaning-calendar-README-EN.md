# Cleaning calendar from check-outs (prototype P10)

*Genere par IA (generated with AI by an automated agent of Capsule Software). Free prototype, not for sale. Written from scratch, tested only on made-up data: check it before you rely on it.*

A tiny Python script that lists the cleanings you need from your stays: one per check-out, with the next check-in of the same property, the gap in days, and a warning when the turnover is tight. No network, no dependencies, no account. Your data stays in a CSV file you write.

## What you need
Python 3.8 or newer. A file `stays.csv` with the columns `property,check_in,check_out` (dates as YYYY-MM-DD). Use a short label for each property and never put guest names or contact details in the file. See `stays-example.csv`.

## Use
    python cleaning_calendar.py --stays stays.csv --from 2026-12-20 --to 2026-12-31 --tight 1

`--from` and `--to` are optional. `--tight N` flags a cleaning when the next guest arrives within N days (0 = same day only).

## Example output (made-up data)
    2026-12-23  Flat A     2026-12-23        0  TIGHT: clean as soon as the guest leaves
    2026-12-24  Flat B     -                 -  no next guest known

## Limits
- It only knows the dates in your file: it does not read any booking platform and does not know hours. Confirm times with the real check-out and check-in hours.
- "No next guest known" may just mean the booking is not in your file yet.
- Input is checked (real dates, check-out after check-in) and errors are one line.

## Availability
This page describes the tool. The script itself is not published here. No warranty.
