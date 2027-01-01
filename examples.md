# Examples — Thumbnail A/B Test Planner

## Example 1: shipped scores

```sh
nadi run main.nadi
```

```text
contrast=91
face=68
text=84
curiosity=89
total=332 average=83 grade=strong
strong metrics=[91, 89]
```

## Example 2: tests

```sh
nadi test main.nadi
```

```text
test "total is exact" ... ok
test "grade matches average" ... ok
2 passed, 0 failed
```

## Example 3: your own scores

Edit `let scores = [...]` in `main.nadi`, update the two `test` blocks with
your expected total/grade, then run `nadi test main.nadi` before trusting
the report. A metric under 50 prints `watch: <score>`.
