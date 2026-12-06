## go-assign

Pair each row of a cost table with at most one column and return the total. You choose the solver. Your program decides what a row and a column are.

| | |
| --- | --- |
| Repository | [RumenDamyanov/go-assign](https://github.com/RumenDamyanov/go-assign) |
| Module | `go.rumenx.com/assign` |
| Same totals | [rust-assign](https://github.com/RumenDamyanov/rust-assign), [php-assign](https://github.com/RumenDamyanov/php-assign) |

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Solvers](Solvers)
- [Costs](Costs)
- [Examples](Examples)
- [Development](Development)

### One batch

A driver-balancing cycle, a dispatch wave, or a roster build is one call. Build the table, read `Pairs()`, and apply them. The module keeps no memory of the previous call.

`assign.Minimize` with `assign.Hungarian` is the exact default. `assign.Greedy` and `assign.GreedyByRow` are explicit cheaper rules. The numbers are on [Examples](Examples).
