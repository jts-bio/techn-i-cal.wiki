## Schedule

### Comparisons

`is_best_version`
```
A = Schedule(percent=90)
B = Schedule(percent=93)
C = Schedule(percent=93)

A.is_best_version() = False
B.is_best_version() = True
C.is_best_version() = True
```