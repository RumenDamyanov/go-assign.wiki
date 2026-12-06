# Quick start

Three drivers, three open slots, travel time in seconds. Hungarian returns the assignment whose times add up to the smallest total.

|  | North | Center | South |
| --- | ---: | ---: | ---: |
| Ada | 8 | 4 | 7 |
| Bo | 5 | 9 | 6 |
| Chen | 6 | 3 | 5 |

```go
drivers := []string{"Ada", "Bo", "Chen"}
slots := []string{"North", "Center", "South"}
eta := assign.Ints([][]int64{{8, 4, 7}, {5, 9, 6}, {6, 3, 5}})

assignment, err := assign.Minimize(eta, assign.Hungarian)
if err != nil {
    return err
}
for _, pair := range assignment.Pairs() {
    fmt.Printf("%s -> %s (%ds)\n",
        drivers[pair[0]], slots[pair[1]], *eta[pair[0]][pair[1]])
}
```

| Driver | Slot | Seconds |
| --- | --- | ---: |
| Ada | Center | 4 |
| Bo | North | 5 |
| Chen | South | 5 |
| **Total** |  | **14** |

The pairs are `(row, column)` in the table you passed. Map them back onto your own records.

`Guarantee()` is `optimal` for Hungarian, Jonker–Volgenant, auction, and enumerate. It is `heuristic` for both greedy solvers. The same table with `assign.Greedy` totals 15.

Next: [Solvers](Solvers), [Costs](Costs), [Examples](Examples).
