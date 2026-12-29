# Slots: the 30-day budget rule

A way to plan spend against a \$1,000 limit on a rolling 30-day window, where money spent 30 days ago becomes free again. Standard days are paid for first. Bigger days draw on a small number of slots.

## Where the 5 slots come from

```mermaid
flowchart TD
    limit["$1,000 per rolling 30 days"]
    standard["Standard days: $660<br/>22 workdays at $30, set aside first"]
    flex["Flex: $340<br/>for bigger days"]
    slots["5 heavy slots<br/>$60 each above standard"]
    spare["$40 spare"]

    limit --> standard
    limit --> flex
    flex --> slots
    flex --> spare
```

Standard days are paid for before anything else, so a slot is only the extra that a heavy day costs. A medium day costs \$15 above standard, which is a quarter of a slot.

## What each day costs

A day's tag comes from what it actually cost, not from what was planned.

| Tag | Day's spend | Slots used |
| --- | --- | --- |
| Standard | under \$35 | 0 |
| Medium | \$35 to \$70 | ¼ |
| Heavy | \$70 or more | 1 |

The budget is **5 slots in any rolling 30 days**: today plus the 29 days before it. A slot comes back 30 days after the day that used it. If heavy days regularly run near \$100, budget 4 slots.

## The morning check

```mermaid
flowchart TD
    ledger["Read the ledger<br/>last 29 days: slots used, dollars spent"]
    tag["Tag today<br/>standard, medium or heavy"]
    slots{"Enough slots?"}
    dollars{"Enough dollars?"}
    drop["Drop one tag"]
    free["Spend only what is free"]
    go["Go<br/>spend up to the tag"]

    ledger --> tag
    tag --> slots
    slots -- no --> drop
    drop --> tag
    slots -- yes --> dollars
    dollars -- no --> free
    dollars -- yes --> go
```

A standard day uses no slots, so it always passes the first check. Dollars free is \$1,000 minus the last 29 days of spend. In testing it overruled the slot count about three times in 90 days, so it has the final say.

## The ledger and a worked example

Record one line per workday: the date and the dollars spent. The tag and the slot cost follow from the dollars.

Five weeks of a ledger, with `H` for a heavy day, `M` for a medium day and `·` for a standard day. Slots used is counted each Friday.

| Week | Mon | Tue | Wed | Thu | Fri | Slots used |
| --- | :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | **H** | **H** | **H** | **H** | · | 4 |
| 2 | · | M | · | M | · | 4½ |
| 3 | · | · | M | · | M | 5 |
| 4 | · | · | · | · | · | 5 |
| 5 | · | · | **H** | **H** | **H** | 5 |

Weeks 3 to 5 sit at the 5-slot cap, so no heavy day fits in week 4, or on the Monday and Tuesday of week 5. A slot returns 30 days after it was used, which lands two weekdays later: the slot from Monday of week 1 comes back on Wednesday of week 5.

## The rule as code

The whole rule is two sums over the last 29 days of the ledger. Dates are whole days.

```go
const (
	Limit      = 1000.0
	Slots      = 5.0
	MediumFrom = 35.0
	HeavyFrom  = 70.0
)

type Day struct {
	Date  time.Time
	Spent float64
}

func slotCost(dollars float64) float64 {
	switch {
	case dollars >= HeavyFrom:
		return 1
	case dollars >= MediumFrom:
		return 0.25
	}
	return 0
}

func Check(ledger []Day, today time.Time) (slotsLeft, dollarsFree float64) {
	windowStart := today.AddDate(0, 0, -29)
	slotsLeft, dollarsFree = Slots, Limit
	for _, day := range ledger {
		if !day.Date.Before(windowStart) && day.Date.Before(today) {
			slotsLeft -= slotCost(day.Spent)
			dollarsFree -= day.Spent
		}
	}
	return slotsLeft, dollarsFree
}

func Fits(plan, slotsLeft, dollarsFree float64) bool {
	return slotCost(plan) <= slotsLeft && plan <= dollarsFree
}
```

`Check` returns what is left for today, before today's spend. `Fits` reports whether a planned spend is allowed.

## Changing the numbers

The slot count follows from the day costs, so cheaper days mean more slots. Round the result down.

```math
\text{slots} = \frac{1000 - 22 \times \text{standard}}{\text{heavy} - \text{standard}}
\qquad
\text{medium cost} = \frac{\text{medium} - \text{standard}}{\text{heavy} - \text{standard}}
```

| Standard / medium / heavy | Slots | A medium day uses |
| --- | --- | --- |
| \$30 / \$45 / \$90 | 5 | ¼ |
| \$25 / \$40 / \$80 | 8 | ¼ |
| \$20 / \$35 / \$70 | 11 | ⅓ |

The 22 is the most workdays a 30-day window can hold. Move the medium and heavy cut-offs with the costs: each sits about halfway between the tags on either side.
