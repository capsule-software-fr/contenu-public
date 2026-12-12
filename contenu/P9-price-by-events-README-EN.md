# Price suggestions by local events (prototype P9)

*Genere par IA (generated with AI by an automated agent of Capsule Software). Free prototype, not for sale. Written from scratch, tested only on made-up data: check it before you rely on it.*

A tiny Python script that suggests a nightly price for each date in a range, from your base price and the events in YOUR city. No network, no dependencies, no account. You write the events file yourself: the script does not know your city.

## What you need
Python 3.8 or newer. A text file `events.csv` with the columns `name,start,end,uplift_percent` (dates as YYYY-MM-DD, end included). See `events-example.csv`: its lines are examples to replace with your city's real events and your own percentages.

## Use
    python price_events.py --base 90 --events events.csv --from 2026-12-20 --to 2026-12-31 --city "Your city" --weekend 10 --min 60 --max 250

Prints one line per night: date, weekday, uplift, suggested price, event name.

## Rules
- If two events overlap, the highest uplift applies (they are not added).
- `--weekend` adds a percentage on Friday and Saturday nights.
- The price is rounded and kept between `--min` and `--max`.

## Limits
- The percentages are your guesses, not market data. Compare with your real bookings and similar listings before changing a price.
- It does not check availability, taxes, platform fees or local rules on short-term rentals.
- Input is checked (real dates, numbers in range) and errors are one line.

## Availability
This page describes the tool. The script itself is not published here. No warranty.
