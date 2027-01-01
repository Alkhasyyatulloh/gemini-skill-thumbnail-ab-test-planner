![Thumbnail A/B Test Planner banner](assets/banner.png)

# Thumbnail A/B Test Planner in Nadi Gen 2

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Nadi](https://img.shields.io/badge/nadi-0.2.0-violet.svg)](https://github.com/Alkhasyyatulloh/nadi-gen2)
[![Platform](https://img.shields.io/badge/platform-Gemini-blue.svg)](#)
[![Tests](https://img.shields.io/badge/tests-2%20passed-brightgreen.svg)](#verified-results)

Plan thumbnail A/B tests and score variants in Nadi Gen 2. This is a real, runnable program in **Nadi Gen 2 (0.2.0)** — Al's
agent-first "pulse" language with typed effects, `requires`/`ensures`
contracts, first-class closures, pipes, ranges, `for` loops, match guards
and a higher-order list/text stdlib — paired with a Gemini instruction
file (`GEM.md`) so an AI assistant can apply the same workflow.

![Animated demo](demo.gif)

> **Honest scope:** Nadi Gen 2 is a small tree-walking interpreter experiment,
> not a Rust/Blood replacement. It has no native compilation, generics,
> modules or package ecosystem yet. This repo proves the workflow end-to-end
> in the language; it does not claim production scale.

## Features

- Scored thumbnail A/B test planner workflow over 4 metrics: contrast, face, text, curiosity
- Typed effect declaration: `main() needs { io }` — effects are checked
- Contract-guarded total (`ensures result >= 0`), violations are errors, not panics
- Closure pipeline: `scores |> fold(...)`, `filter(...)` with capture-by-value
- Algebraic `Grade` type with exhaustive, guarded pattern matching
- Built-in tests in the same file (`nadi test main.nadi`)
- Gemini instruction file included: `GEM.md`

## Install

You need the Nadi Gen 2 interpreter (Rust, standard library only):

```sh
git clone https://github.com/Alkhasyyatulloh/nadi-gen2
cd nadi-gen2 && cargo build --release
./target/release/nadi --version   # nadi 0.2.0
```

Then clone this repo:

```sh
git clone https://github.com/Alkhasyyatulloh/gemini-skill-thumbnail-ab-test-planner
cd gemini-skill-thumbnail-ab-test-planner
```

![Visual guide](assets/guide.png)

## Usage

```sh
/path/to/nadi-gen2/target/release/nadi run main.nadi
/path/to/nadi-gen2/target/release/nadi test main.nadi
/path/to/nadi-gen2/target/release/nadi check main.nadi
```

Edit the `scores` list in `main.nadi` with your own numbers, then re-run.
Grades: average ≥ 85 `excellent`, ≥ 70 `strong`, otherwise `growing`.
Metrics below 50 print a `watch:` line.

## Examples

Verified output of `nadi run main.nadi` with the shipped scores:

```text
contrast=91
face=68
text=84
curiosity=89
total=332 average=83 grade=strong
strong metrics=[91, 89]
```

More worked examples: [examples.md](examples.md).

## Architecture

![Architecture diagram](assets/architecture.png)

| Metric | Shipped score |
|---|---|
| contrast | 91 points |
| face | 68 points |
| text | 84 points |
| curiosity | 89 points |
| **Total** | **332 points** |
| **Average** | **83 points** |
| **Grade** | **strong** |

## Project structure

| Path | What it is |
|---|---|
| `main.nadi` | The runnable Nadi Gen 2 program + built-in tests |
| `GEM.md` | Gemini instruction file for this workflow |
| `examples.md` | Worked examples with expected output |
| `demo.gif` | Animated terminal demo (real output) |
| `assets/banner.png` | Repository banner |
| `assets/architecture.png` | Architecture diagram |
| `assets/guide.png` | Visual install/run guide |
| `LICENSE` | MIT license |

## Verified results

Run on the build machine, 1 January 2027, with `nadi 0.2.0`:

```text
$ nadi test main.nadi
test "total is exact" ... ok
test "grade matches average" ... ok
2 passed, 0 failed
```

## Roadmap

- [ ] Accept scores from a data file instead of editing `main.nadi`
- [ ] Port to the next Nadi generation when it ships
- [ ] JSON report output for agent pipelines

## FAQ

**Why Nadi instead of Python/Rust?**
This repo is part of a daily language-evolution series: every new repo uses
the newest generation of Al's language, so the language is proven on real
workflows. For production speed today, use Rust.

**Is this an official Gemini product?**
No. It is an independent, original workflow file. No affiliation is claimed.

**Can I change the metrics?**
Yes — rename the labels and scores in `main.nadi`; keep the tests updated.

## Donate

If this helped you, you can support Al via PayPal:
**alkhasyatulloh14@gmail.com**

## Attribution

Original work by Al Kh. Built with Nadi Gen 2
(https://github.com/Alkhasyyatulloh/nadi-gen2), evolving from Nadi Gen 1
(https://github.com/Alkhasyyatulloh/nadi-lang). Workflow themes are original;
no third-party code or text is copied.

## License

MIT — see [LICENSE](LICENSE).
