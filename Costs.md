# Costs

A cost table has one row per agent and one column per task. The number in a cell is whatever you want optimized: seconds, cents, a preference point, a setup charge. The solver adds those numbers. It does not convert units.

## Integers

Cells are `*int64`. A nil pointer forbids the pair. `assign.Ints` wraps a `[][]int64` so every cell is allowed.

Scale before the call.

- Travel time: milliseconds, or whole seconds.
- Money: cents.
- Preferences: points, already rounded.
- A floating ETA: multiply by 1000 and round to an `int64` in your code.

If a sum does not fit in `int64`, the error reason is `total_overflow`. A single cost near `math.MaxInt64` is `cost_out_of_range`.

## Shape

```go
eta := assign.Ints([][]int64{{8, 4, 7}, {5, 9, 6}, {6, 3, 5}})

noodles := int64(10)
orders := [][]*int64{{&noodles, nil, &pharmacy}}
```

Rows of different lengths return reason `ragged`.

Build the table yourself when the cost comes from coordinates. See [the coordinate example](Examples#a-cost-computed-from-coordinates).

## Rectangular tables

Two taxis and three requests is a 2×3 table. Both taxis are assigned and one request stays in `UnassignedCols()`. Three doctors and two rooms leave one doctor in `UnassignedRows()`.

## Objective

`Minimize` is the small total: travel time, setup cost, overtime.

`Maximize` is the large total: preference points, a fit score. `Total()` is still the sum of your original cells.

## Limits

A side longer than 2048 is reason `too_large`. Enumerate refuses a longer side above 10 with reason `enumerate_limit`.

## Reading the result

| Method | What you get |
| --- | --- |
| `Pairs()` | `(row, column)` pairs, sorted by row |
| `Total()` | Sum of the original costs of those pairs |
| `ColumnFor(row)` | The column and `true`, or `false` |
| `RowFor(column)` | The row and `true`, or `false` |
| `UnassignedRows()` | Indexes still waiting |
| `UnassignedCols()` | Indexes still waiting |
| `Guarantee()` | `optimal` or `heuristic` |
| `Solver()` | The rule that produced the result |
| `Len()` | Number of pairs |

Keep `[]Driver` and `[]Slot` next to the table, and index them with the pairs.
