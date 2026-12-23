# How Regex Engines Work

[← Regex Guide](../README.md) | [Regex in C# →](02-Regex-in-CSharp.md)

A **regex engine** is the code that takes your pattern and some text, and decides whether they match. You can write simple patterns without knowing how it works. You need this page to understand why some patterns are dangerously slow, and why a pattern that works in C# can be rejected by SQL Server.

There are two main designs:

| | Backtracking engine | Automaton engine |
| --- | --- | --- |
| How it searches | Tries one option at a time, and goes back if it fails | Follows every option at the same time |
| Worst-case time | Exponential in the text length | Linear in the text length |
| Lookarounds and backreferences | Yes | Usually no |
| Used by | .NET by default | .NET with `NonBacktracking`, and SQL Server (RE2) |

PostgreSQL uses a hybrid: mostly an automaton, with extra work for features such as backreferences.

## Backtracking engines

A **backtracking** engine makes a choice, continues, and returns to its most recent choice if it gets stuck. It is like exploring a maze: at a dead end, you walk back to the last fork and take another path.

Forks come from **quantifiers** (`*`, `+`, `?`, `{n,m}`), which can take more or fewer characters, and from **alternation** (`|`), which offers several branches.

### A step-by-step trace

Match `^a+ab\z` against `aaab`:

| Step | `a+` holds | What happens next |
| --- | --- | --- |
| 1 | `aaa` | `a+` is greedy, so it takes every `a` |
| 2 | `aaa` | The pattern now needs an `a`, but the next character is `b`. Dead end. |
| 3 | `aa` | **Backtrack:** `a+` gives back one `a` |
| 4 | `aa` | The pattern's `a` matches the returned `a`, then `b` matches `b`. Success. |

Backtracking isn't a fault. It is how this pattern finds its match. The trouble starts when there are too many forks.

### Catastrophic backtracking

`^(a+)+$` has **nested quantifiers**: a repeat inside a repeat. Both can take the same characters, so there are many ways to divide the same text. For `aaa`, there are four:

```
(aaa)    (aa)(a)    (a)(aa)    (a)(a)(a)
```

Each extra `a` doubles the count, so *n* characters can be divided in 2ⁿ⁻¹ ways. If the text ends in `!`, no division can succeed, but the engine doesn't know that until it has tried them all.

We timed this in .NET 8, using a run of `a` characters followed by `!`:

| Number of `a` characters | Ways to divide them | Time to fail |
| --- | --- | --- |
| 20 | 524,288 | 76 ms |
| 22 | 2,097,152 | 244 ms |
| 24 | 8,388,608 | 933 ms |
| 26 | 33,554,432 | 4,141 ms |

Your times will differ, but the growth won't: two more characters take about four times as long. This is **exponential** growth. At that rate, 40 characters would take most of a day.

Notice that matching text returns quickly, because the first attempt succeeds. The problem appears only on text that *almost* matches, which is why ordinary tests often miss it.

### How to fix a pattern

Remove the ambiguity, so that there is only one way to match any given text.

| Technique | Before | After |
| --- | --- | --- |
| Remove the nested repeat | `^(a+)+$` | `^a+$` |
| Make repeated parts start with a required separator | `^(\w+-?)+$` | `^\w+(-\w+)*$` |
| Say exactly what to exclude, instead of using `.` | `".*?"` | `"[^"]*"` |

The second fix is slightly stricter: it no longer accepts a hyphen at the end.

You can also use an **atomic group**, `(?>...)`, which discards its forks once it has matched. It never gives characters back. That makes failure faster, but it can also change the result: `^(?>a+)ab\z` does *not* match `aaab`, because step 3 in the trace above can't happen.

## Automaton engines

An **automaton** (short for *finite automaton*) is a machine with a fixed set of **states**. It reads the text once, moving between states as it goes. This is the machine for `^ab+c$`:

```mermaid
flowchart LR
    S((Start)) -- a --> A((1))
    A -- b --> B((2))
    B -- b --> B
    B -- c --> D(((Match)))
```

Reading `abbc` moves through Start → 1 → 2 → 2 → Match. If no arrow fits the next character, the match fails immediately.

When a pattern allows several options, the engine tracks *all* the states it could be in, rather than guessing one. Think of sending a friend down every path of the maze at once. If two friends reach the same spot, only one needs to continue, so the group never gets larger than the number of spots.

That merging is what prevents the explosion. For `^(a+)+$`, all the ways to divide the text lead to the same few states. The engine does a limited amount of work per character, so the time is **linear**: twice the text takes about twice as long.

### The cost: missing features

An automaton remembers only which states it is in, not how it got there. That rules out some features:

- **Backreferences**, such as `(\w+) \1`, need the exact text that was captured earlier. That text can be any length, and a fixed set of states can't store it.
- **Lookarounds**, such as `(?=...)`, run a separate check at a position and then return to it. RE2 leaves them out because it accepts only features it can run in linear time.

This is a trade: fewer features in exchange for predictable speed.

## Which should I use?

| Situation | Choice in C# |
| --- | --- |
| You control the pattern and the text | The default engine |
| The text comes from users | The default engine with a timeout, or `NonBacktracking` |
| You need lookarounds or backreferences | The default engine with a timeout |
| The pattern itself comes from users | `NonBacktracking` *and* a timeout |

[Staying safe](02-Regex-in-CSharp.md#staying-safe) shows the code.

**Next:** [Regex in C#](02-Regex-in-CSharp.md)
