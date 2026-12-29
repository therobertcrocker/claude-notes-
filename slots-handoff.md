# Slots budget check: hand-off

This file hands a small job to a Claude agent on Robert's machine. Read all of it before you write anything.

## In plain words

- **What** — a small script that answers one question each morning: how much can Robert spend today?
- **Why** — Robert has a spend limit of 1,000 dollars on a rolling 30-day window. Money spent 30 days ago becomes free again. The rule below keeps every normal day paid for and rations the big days.
- **Your job** — recreate the two files below on this machine, prove them with the tests, then ask Robert how to connect the script to his morning check-in.

The guide for people, with the reasoning and the charts, is `slots-budget.md` in the same repo. You do not need it to do this job.

## Rules for this job

- Recreate the files from this document. Do not clone the repo this file came from.
- Copy the code as it is written. Do not rename, restyle or improve it.
- The tests are the proof. If a test fails, your copy is wrong: fix the copy, not the test.
- Do not change the numbers in the rule unless Robert tells you to.
- Paths, the ledger and anything about this machine stay on this machine. Send nothing back to the repo.
- If `python3` is not available, tell Robert and stop. If he asks for another language, port the script and all five tests, and check your port against the table in "Expected results".

## The rule

| Name | Value | Meaning |
|---|---|---|
| Limit | 1,000 dollars | The most that can be spent in any 30 days in a row |
| Window | 30 days | Today and the 29 days before it |
| Slots | 5 | The budget for bigger days in one window |
| Medium from | 35 dollars | A day that costs this much or more is a medium day |
| Heavy from | 70 dollars | A day that costs this much or more is a heavy day |

- A day's cost is the total of all its ledger lines.
- A day's tag comes from its cost. A standard day uses 0 slots, a medium day uses 0.25, a heavy day uses 1.
- **Slots left** is 5 minus the slots used on the 29 days before today.
- **Dollars free** is 1,000 minus the dollars spent on the 29 days before today.
- A planned spend **fits** when its slot cost is not more than slots left and its dollars are not more than dollars free. Both must be true.
- Today's own lines are never counted. The check answers "what is left for today".

Where 5 comes from: a window holds at most 22 workdays. At 30 dollars each, standard days take 660 dollars. The 340 dollars left pay for 5 heavy days, because a heavy day costs about 60 dollars more than a standard day.

## The ledger

A CSV file with a header line and one line per spend. Dates are ISO dates. Several lines on one date are added together.

```csv
date,dollars
2027-01-04,90
2027-01-05,90
2027-01-06,31.50
2027-01-07,22
2027-01-07,26.40
```

## File 1: `slots.py`

```python
#!/usr/bin/env python3
"""Slots: the morning budget check for a rolling 30-day spend limit.

Usage:
    python3 slots.py LEDGER.csv [--today YYYY-MM-DD] [--plan DOLLARS]
"""
import argparse
import csv
from datetime import date, timedelta

LIMIT = 1000.0
SLOTS = 5.0
MEDIUM_FROM = 35.0
HEAVY_FROM = 70.0
MEDIUM_COST = 0.25
WINDOW_DAYS = 30


def slot_cost(dollars):
    if dollars >= HEAVY_FROM:
        return 1.0
    if dollars >= MEDIUM_FROM:
        return MEDIUM_COST
    return 0.0


def tag(dollars):
    if dollars >= HEAVY_FROM:
        return "heavy"
    if dollars >= MEDIUM_FROM:
        return "medium"
    return "standard"


def daily_totals(entries):
    totals = {}
    for day, dollars in entries:
        totals[day] = totals.get(day, 0.0) + dollars
    return totals


def check(entries, today):
    """Return (slots_left, dollars_free) for today, before today's spend."""
    window_start = today - timedelta(days=WINDOW_DAYS - 1)
    slots_left, dollars_free = SLOTS, LIMIT
    for day, dollars in daily_totals(entries).items():
        if window_start <= day < today:
            slots_left -= slot_cost(dollars)
            dollars_free -= dollars
    return slots_left, dollars_free


def fits(plan, slots_left, dollars_free):
    return slot_cost(plan) <= slots_left and plan <= dollars_free


def largest_tag(slots_left):
    if slots_left >= 1.0:
        return "heavy"
    if slots_left >= MEDIUM_COST:
        return "medium"
    return "standard"


def read_ledger(path):
    with open(path, newline="") as handle:
        return [
            (date.fromisoformat(row["date"].strip()), float(row["dollars"]))
            for row in csv.DictReader(handle)
        ]


def main():
    parser = argparse.ArgumentParser(description="Morning budget check.")
    parser.add_argument("ledger", help="CSV file with the columns date,dollars")
    parser.add_argument("--today", type=date.fromisoformat, default=date.today())
    parser.add_argument("--plan", type=float, help="dollars you plan to spend today")
    arguments = parser.parse_args()

    slots_left, dollars_free = check(read_ledger(arguments.ledger), arguments.today)
    print(f"date          {arguments.today.isoformat()}")
    print(f"slots left    {slots_left:.2f} of {SLOTS:.0f}")
    print(f"dollars free  {dollars_free:.2f} of {LIMIT:.2f}")
    print(f"largest tag   {largest_tag(slots_left)}")
    if arguments.plan is not None:
        verdict = "fits" if fits(arguments.plan, slots_left, dollars_free) else "does not fit"
        print(f"plan          {arguments.plan:.2f} ({tag(arguments.plan)}) {verdict}")


if __name__ == "__main__":
    main()
```

## File 2: `test_slots.py`

```python
import unittest
from datetime import date, timedelta

import slots

MONDAY = date(2027, 1, 4)
COST = {"S": 30.0, "M": 45.0, "H": 90.0}
WEEKS = ["HHHHS", "SMSMS", "SSMSM", "SSSSS", "SSHHH"]


def five_weeks():
    return [
        (MONDAY + timedelta(days=7 * week + weekday), COST[letter])
        for week, letters in enumerate(WEEKS)
        for weekday, letter in enumerate(letters)
    ]


def slots_used_through(entries, day):
    slots_left, _ = slots.check(entries, day)
    spent_that_day = slots.daily_totals(entries).get(day, 0.0)
    return slots.SLOTS - slots_left + slots.slot_cost(spent_that_day)


class SlotsTest(unittest.TestCase):
    def test_five_week_example(self):
        entries = five_weeks()
        fridays = [MONDAY + timedelta(days=7 * week + 4) for week in range(5)]
        self.assertEqual(
            [slots_used_through(entries, friday) for friday in fridays],
            [4.0, 4.5, 5.0, 5.0, 5.0],
        )

        def heavy_fits(week, weekday):
            day = MONDAY + timedelta(days=7 * week + weekday)
            earlier = [entry for entry in entries if entry[0] < day]
            return slots.fits(COST["H"], *slots.check(earlier, day))

        self.assertFalse(heavy_fits(3, 0))
        self.assertFalse(heavy_fits(4, 0))
        self.assertFalse(heavy_fits(4, 1))
        self.assertTrue(heavy_fits(4, 2))

    def test_window_edge(self):
        today = date(2027, 3, 1)
        inside = [(today - timedelta(days=29), 90.0)]
        outside = [(today - timedelta(days=30), 90.0)]
        self.assertEqual(slots.check(inside, today), (4.0, 910.0))
        self.assertEqual(slots.check(outside, today), (5.0, 1000.0))
        self.assertEqual(slots.check([(today, 90.0)], today), (5.0, 1000.0))

    def test_cut_offs(self):
        self.assertEqual(slots.slot_cost(34.99), 0.0)
        self.assertEqual(slots.slot_cost(35.0), 0.25)
        self.assertEqual(slots.slot_cost(69.99), 0.25)
        self.assertEqual(slots.slot_cost(70.0), 1.0)

    def test_dollars_have_the_final_say(self):
        today = date(2027, 3, 1)
        entries = [(today - timedelta(days=offset), 69.0) for offset in range(1, 15)]
        slots_left, dollars_free = slots.check(entries, today)
        self.assertEqual((slots_left, dollars_free), (1.5, 34.0))
        self.assertFalse(slots.fits(90.0, slots_left, dollars_free))
        self.assertTrue(slots.fits(30.0, slots_left, dollars_free))

    def test_lines_on_one_day_add_up(self):
        today = date(2027, 3, 1)
        yesterday = today - timedelta(days=1)
        entries = [(yesterday, 40.0), (yesterday, 40.0)]
        self.assertEqual(slots.check(entries, today), (4.0, 920.0))


if __name__ == "__main__":
    unittest.main()
```

## Expected results

The tests above check every row of this table. It is here for a port to another language.

| Case | Input | Expected |
|---|---|---|
| Cut-offs | A day that costs 34.99, 35, 69.99, 70 | Slot cost 0, 0.25, 0.25, 1 |
| Window edge, inside | One 90-dollar day, 29 days before today | Slots left 4, dollars free 910 |
| Window edge, outside | One 90-dollar day, 30 days before today | Slots left 5, dollars free 1000 |
| Today is not counted | One 90-dollar day, today | Slots left 5, dollars free 1000 |
| Lines on one day add up | 40 and 40 dollars, both yesterday | Slots left 4, dollars free 920 |
| Dollars have the final say | 69 dollars on each of the 14 days before today | Slots left 1.5, dollars free 34. A 90-dollar plan does not fit. A 30-dollar plan fits |
| Five weeks | See below | See below |

The five-week case: start on Monday 2027-01-04 and spend on Monday to Friday only. `S` is 30 dollars, `M` is 45, `H` is 90. The five weeks are `HHHHS`, `SMSMS`, `SSMSM`, `SSSSS`, `SSHHH`.

- Slots used through each Friday are 4, 4.5, 5, 5, 5. "Through a day" means that day and the 29 days before it.
- A 90-dollar plan does not fit on Monday of week 4, Monday of week 5, or Tuesday of week 5.
- A 90-dollar plan fits on Wednesday of week 5, because the slot from Monday of week 1 has come back.

### Sample run

With the ledger from "The ledger" saved as `ledger.csv`:

```
$ python3 slots.py ledger.csv --today 2027-01-08 --plan 90
date          2027-01-08
slots left    2.75 of 5
dollars free  740.10 of 1000.00
largest tag   heavy
plan          90.00 (heavy) fits
```

## Steps

1. Ask Robert the questions in "Ask Robert". Wait for his answers.
2. Create `slots.py` and `test_slots.py` in the folder he names.
3. Run `python3 -m unittest -v` in that folder. All five tests must pass.
4. Save the sample ledger as a scratch file and run the sample command. The output must match "Sample run" line for line. Then delete the scratch file.
5. Create the real ledger, with the header line only, at the path Robert gave.
6. Show Robert the test result and the sample output. Stop here until he says how to connect the script to his morning check-in.

## Ask Robert

1. Which folder do the two files go in?
2. Where does the ledger live, and who adds a line each day: Robert or the check-in?
3. Where do the daily spend numbers come from?
4. What does the morning check-in do with the answer?

## Daily use

- Add yesterday's spend to the ledger first. A missing day makes the answer too generous.
- Run `python3 slots.py <ledger>`. Add `--plan <dollars>` when Robert names a spend for the day.
- Tell Robert the slots left and the dollars free, in plain words.
- When a plan does not fit, say so and name the largest tag that fits.
- The script advises. It never blocks work. Robert decides.

## Changing the numbers

Only on Robert's word. The slot count follows from the day costs:

```
slots       = floor((limit - 22 * standard) / (heavy - standard))
medium cost = (medium - standard) / (heavy - standard)
```

| Standard, medium, heavy (dollars) | Slots | A medium day uses |
|---|---|---|
| 30, 45, 90 | 5 | 0.25 |
| 25, 40, 80 | 8 | 0.27 |
| 20, 35, 70 | 11 | 0.30 |

Put each cut-off about halfway between the two tags it separates. After any change, update the constants at the top of `slots.py` and the numbers in the tests, then run the tests again.
