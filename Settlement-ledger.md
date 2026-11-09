# Settlement ledger

**Built: Step 2**

An append-only record of every cent that moves, kept per airline, so the airport and each airline can agree on the same numbers.

## On this page

- [How money moves](#how-money-moves)
- [Balance due](#balance-due)
- [Known gaps](#known-gaps)

## How money moves

Each airline is set to a collector: the airport collects on its behalf, or the airline collects directly.

When the airport collects, every payment adds ledger entries for the amount collected and the operator service fee. Payouts to the airline are recorded as negative entries.

## Balance due

```text
balance_due = gross_collected - service_fees - paid_out
```

All amounts are integer cents. A payout can never exceed the balance due.

## Known gaps

| Gap | Status |
|---|---|
| Refunds and corrections | Not handled |
| Changing collector mid-period | Not handled |
| Payout locking under concurrency | Implemented |

The payout operation locks the airline row before calculating the balance and recording a payout. This prevents concurrent payouts from spending the same balance twice on PostgreSQL.

## At a glance

| Item | Detail |
|---|---|
| Module | `app/ledger.py` |
| Money unit | Cents |
| Written by | Payments and payouts |
| Read by | Statements |
| Roadmap | Step 2 |

---

[← Back to Home](Home)
