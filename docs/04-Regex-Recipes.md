# Regex Recipes

[← Regex Guide](../README.md) | [How Regex Engines Work](01-How-Regex-Engines-Work.md) | [Regex in C#](02-Regex-in-CSharp.md) | [Regex in SQL](03-Regex-in-SQL.md)

Copy these and adapt them. They check the *shape* of text, not whether it is real or correct.

The patterns are written for C#. For databases, check [what changes between engines](03-Regex-in-SQL.md#what-changes-between-engines) first.

## Validate a whole string

Use these with `Regex.IsMatch`.

| What | Pattern | Matches | Doesn't match |
| --- | --- | --- | --- |
| Whole number | `^-?[0-9]+\z` | `-42` | `4.2` |
| Decimal number | `^-?[0-9]+(?:\.[0-9]+)?\z` | `3.14` | `3.` |
| ISO date shape | `^[0-9]{4}-[0-9]{2}-[0-9]{2}\z` | `2026-12-23` | `23/12/2026` |
| 24-hour time | `^(?:[01][0-9]\|2[0-3]):[0-5][0-9]\z` | `23:59` | `24:00` |
| Hex color | `^#(?:[0-9a-fA-F]{3}\|[0-9a-fA-F]{6})\z` | `#1e90ff` | `#12345` |
| Slug | `^[a-z0-9]+(?:-[a-z0-9]+)*\z` | `my-post-2` | `my--post` |
| Simple version | `^[0-9]+\.[0-9]+\.[0-9]+\z` | `1.4.0` | `1.4` |
| Basic email shape | `^[^@\s]+@[^@\s]+\.[^@\s]+\z` | `ada@example.com` | `ada@example` |

> **Note:** The date pattern accepts impossible dates such as `2026-99-99`. Use `DateOnly.TryParseExact` to check for a real date. To confirm an email address, send a message to it.

### How the trickier ones work

**24-hour time:** `(?:[01][0-9]|2[0-3])`

A regex compares characters, not numbers, so it can't check "less than 24". Instead, you list the allowed shapes: `0` or `1` followed by any digit (00–19), or `2` followed by `0` to `3` (20–23).

**Slug:** `[a-z0-9]+(?:-[a-z0-9]+)*`

This is one word, followed by any number of "hyphen plus word" pairs. Every hyphen must have a word after it, so `my--post` and `my-post-` both fail. This "item, then separator plus item" shape works for any separated list. It also avoids [catastrophic backtracking](01-How-Regex-Engines-Work.md#catastrophic-backtracking), because each hyphen marks exactly where one word ends.

## Find text

Use these with `Regex.Matches`.

| What | Pattern | Example |
| --- | --- | --- |
| Issue number | `#([0-9]+)` | `#12` in `Fixes #12` |
| Text in double quotes | `"([^"]*)"` | `"hi"` in `Say "hi" now` |
| Repeated word | `\b(\w+)\s+\1\b` | `the the` in `Fix the the typo` |

The repeated word pattern uses a **backreference**. `(\w+)` captures a word, and `\1` then requires that same text again. The `\b` on each side stops it from matching parts of words, such as the `is is` in `this is`.

In a verbatim C# string, write each `"` as `""`. On C# 11 and later, you can use a raw string instead:

```csharp
Regex quoted = new("""
    "([^"]*)"
    """);
```

## Clean up text

```csharp
// Collapse repeated whitespace
Regex.Replace("too   many    spaces", @"\s+", " ");
// too many spaces

// Split PascalCase into words
Regex.Replace("OrderLineItem", "(?<=[a-z])(?=[A-Z])", " ");
// Order Line Item

// Hide all but the last four digits
Regex.Replace("1234567890", @"[0-9](?=[0-9]{4})", "*");
// ******7890
```

### How the lookarounds work

**PascalCase:** `(?<=[a-z])(?=[A-Z])` contains only lookarounds, so it matches a position and no characters. It finds each place with a lowercase letter before it and an uppercase letter after it. Replacing an empty match inserts text without removing any:

```
Order|Line|Item     (| marks each match)
```

**Hiding digits:** `[0-9](?=[0-9]{4})` matches a digit only if at least four more digits follow. The last four digits never have four after them, so they stay visible. The lookahead only checks those digits and doesn't use them up, so each one can still be tested on its own.

Neither pattern works in SQL Server, which doesn't support lookarounds.

## Parse a log line

`IgnorePatternWhitespace` lets you spread a long pattern over several lines and add comments. Use `\s` or `[ ]` to match a real space.

Notice `[^\]]+` for the timestamp: "one or more characters that aren't `]`". It can't run past the closing bracket, so it is more precise than `.+`.

```csharp
Regex logLine = new(@"
    ^\[(?<time>[^\]]+)\]   # [timestamp]
    \s+(?<level>[A-Z]+)    # level
    \s+(?<message>.+)$     # everything else
    ", RegexOptions.IgnorePatternWhitespace);

Match match = logLine.Match("[2026-12-23 09:15:00] ERROR Disk is full");

Console.WriteLine(match.Groups["level"].Value);   // ERROR
Console.WriteLine(match.Groups["message"].Value); // Disk is full
```
