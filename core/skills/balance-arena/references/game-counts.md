# How many games

## The margin of error

For a win rate `p` measured over `n` games that include the item, the 95% margin of error is:

```
margin = 1.96 × sqrt( p × (1 − p) / n )
```

Use the fair share for `p` when planning (before you have results), and the measured rate when reporting.

At 4 players (fair share 25%):

| Games with the item | Margin of error |
|---|---|
| 200 | ±6.0 points |
| 500 | ±3.8 points |
| 1,000 | ±2.7 points |
| 2,000 | ±1.9 points |
| 5,000 | ±1.2 points |

## Games needed per item

The arena keeps each margin at most half the band. Solve the formula for `n`:

```
band        = min( 0.20 × fairShare , 0.04 )
targetMargin = band / 2
n_item      = ceil( 1.96² × fairShare × (1 − fairShare) / targetMargin² )
```

Worked values:

| Players | Fair share | Band | Target margin | Games per item |
|---|---|---|---|---|
| 2 | 50% | ±4 pts | ±2 pts | 2,401 |
| 3 | 33.3% | ±4 pts | ±2 pts | 2,135 |
| 4 | 25% | ±4 pts | ±2 pts | 1,801 |
| 5 | 20% | ±4 pts | ±2 pts | 1,537 |
| 6 | 16.7% | ±3.3 pts | ±1.67 pts | 1,921 |

## Total games

An item is not in every game. If each game deals `k` items per player from a pool of `N`, with `P` players, each item appears in about `P × k ÷ N` of the games:

```
total = ceil( n_item × N / (P × k) )
```

Example: 12 powers, 4 players, one power each. Each power is in 4 ÷ 12 = one third of the games, so 1,801 × 3 ≈ 5,400 games in total. (The design doc rounds this to about 6,000 at 2,000 per power.)

Seats are in every game, so seat win rates need only `n_item` games. Factions picked by every player each game behave like seats.

When the brief supports several player counts, run each count the brief cares most about; at least the most common count, plus 2 players if the game must work at 2.

## Reporting

Next to every number, write the games it is based on and its margin: `31.2% ± 2.0 (1,840 games)`. Never round the margin away.

## A note on many comparisons

With twenty items, one may land just outside the band by chance even when all are fine. That is why the flag needs the whole margin outside the band, not just the point estimate. If an item sits right at the edge, rerun with a fresh set of seeds before tuning it.
