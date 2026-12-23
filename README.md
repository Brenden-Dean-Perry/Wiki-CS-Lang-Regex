# Regex Guide

A regular expression (regex) is a pattern that describes text. Use one to **check**, **find**, **extract**, or **replace** text.

**Pages in this guide**

- **Regex Guide** (this page): the syntax
- [How Regex Engines Work](docs/01-How-Regex-Engines-Work.md): backtracking, slow patterns, and why databases differ
- [Regex in C#](docs/02-Regex-in-CSharp.md): the .NET API, performance, and safety
- [Regex in SQL](docs/03-Regex-in-SQL.md): SQL Server and PostgreSQL
- [Regex Recipes](docs/04-Regex-Recipes.md): patterns to copy and adapt

## New to regex? Start here

### What is it?

You may have searched for files with `*.txt`, where `*` means "anything". Regex is a more powerful version of that idea. Instead of searching for *exact text*, you describe *what the text looks like*.

| Ordinary search | Regex search |
| --- | --- |
| Find `AB-1234` | Find two letters, a hyphen, then four digits |
| Find `2026-12-23` | Find anything shaped like a date |

Regex is a small pattern language, not a full programming language. It is built into C#, many databases, code editors, and command-line tools. The basics are much the same everywhere, but the details vary.

### What problem does it solve?

Suppose you need to find every order number in an email. You know the shape, but not the exact values, so `string.Contains` can't help. Without regex, you have to check each character yourself:

```csharp
string email = "Please refund AB-1234 and CD-5678.";
var orders = new List<string>();

for (int i = 0; i + 7 <= email.Length; i++)
{
    string part = email.Substring(i, 7);

    if (char.IsAsciiLetterUpper(part[0]) && char.IsAsciiLetterUpper(part[1])
        && part[2] == '-'
        && part.Skip(3).All(char.IsAsciiDigit))
    {
        orders.Add(part);
    }
}
// AB-1234, CD-5678
```

With regex, you describe the shape and let the engine do the searching:

```csharp
var orders = Regex.Matches(email, "[A-Z]{2}-[0-9]{4}").Select(m => m.Value).ToList();
// AB-1234, CD-5678
```

If the format changes, you edit one short pattern instead of rewriting the loop.

### Why was it created?

Regex began as mathematics. In the 1950s, the mathematician Stephen Kleene created a notation for describing sets of text patterns, which he called *regular events*. That is where the "regular" in the name comes from.

In the 1960s, Ken Thompson, who later co-created Unix, built the notation into a text editor so that people could search for patterns instead of only fixed words. It then spread through Unix tools such as `grep`, and from there into most programming languages.

The symbols can look cryptic at first, but you only need a handful to get started. The next section reads a pattern piece by piece.

## Your first regex

This checks whether a string looks like an order number, such as `AB-1234`:

```csharp
using System.Text.RegularExpressions;

bool isValid = Regex.IsMatch("AB-1234", @"^[A-Z]{2}-[0-9]{4}\z");
// true
```

The code that runs the pattern is called the **regex engine**. It works through the pattern from left to right:

| Piece | Meaning |
| --- | --- |
| `^` | Start of the string |
| `[A-Z]{2}` | Exactly two uppercase letters |
| `-` | A literal hyphen |
| `[0-9]{4}` | Exactly four digits |
| `\z` | End of the string |

Most characters, such as `-`, are **literals**: they match themselves. Characters with a special meaning, such as `^` and `[`, are **metacharacters**.

> **Tip:** Write patterns as verbatim strings (`@"..."`) so that you can type `\d` instead of `"\\d"`.

## Syntax cheat sheet

### Characters

A **character class** matches *one* character from a set. `[A-Z]` is a class, and `\d` is shorthand for one.

| Pattern | Matches |
| --- | --- |
| `abc` | The exact text `abc` |
| `.` | Any character except a newline (`\n`) |
| `[abc]` | One of `a`, `b`, or `c` |
| `[a-z]` | One character from `a` to `z` |
| `[^abc]` | One character that is *not* `a`, `b`, or `c` |
| `\d` / `\D` | A digit / not a digit |
| `\w` / `\W` | A word character (letter, digit, or underscore) / not one |
| `\s` / `\S` | Whitespace / not whitespace |

### Quantifiers: how many

A **quantifier** says how many times the item just before it can repeat. In `ab+`, the `+` applies only to `b`. To repeat both, group them: `(ab)+`.

| Pattern | Repeats the previous item |
| --- | --- |
| `*` | 0 or more times |
| `+` | 1 or more times |
| `?` | 0 or 1 time (optional) |
| `{3}` | Exactly 3 times |
| `{2,5}` | 2 to 5 times |
| `{2,}` | 2 or more times |

### Anchors: where

An **anchor** matches a *position* between characters, not a character. Think of the cursor in a text editor: it sits between letters and takes up no space. The technical name for this is a **zero-width assertion**.

| Pattern | Position |
| --- | --- |
| `^` | Start of the string |
| `$` | End of the string, or just before a final newline |
| `\z` | The very end of the string |
| `\b` | A word boundary, so `\bcat\b` matches `cat` but not `concat` |

A **word boundary** is a position with a word character (`\w`) on one side and a non-word character, or the edge of the text, on the other. In `concat`, there is no boundary before `cat`, because `n` and `c` are both word characters.

### Groups and alternatives

| Pattern | Meaning |
| --- | --- |
| `cat\|dog` | `cat` or `dog` |
| `(...)` | Group, and capture the matched text |
| `(?<name>...)` | Capture with a name |
| `(?:...)` | Group without capturing |
| `\1` | The same text that group 1 captured |

To **capture** is to remember the matched text so you can use it later. `\1` is called a **backreference**. It matches the captured *text*, not the pattern again: `(\w)\1` matches `aa` but not `ab`.

### Lookarounds: checking nearby text

A **lookaround** checks what comes before or after the current position without including it in the match. Like an anchor, it is zero-width. It is like glancing at the next car in traffic without moving forward.

A **lookahead** checks what follows, and a **lookbehind** checks what came before.

| Pattern | Meaning | Example |
| --- | --- | --- |
| `(?=...)` | Followed by | `\d+(?=px)` finds `12` in `12px` |
| `(?!...)` | Not followed by | `foo(?!bar)` skips `foobar` |
| `(?<=...)` | Preceded by | `(?<=\$)\d+` finds `50` in `$50` |
| `(?<!...)` | Not preceded by | `(?<!un)happy` skips `unhappy` |

### Escaping

These characters have special meanings: `. $ ^ { [ ( | ) * + ? \`

To match one literally, put a backslash before it. For example, `\.` matches a period.

## Extracting text with groups

Named groups let you pull out parts of a match by name:

```csharp
Match match = Regex.Match("Released 2026-12-23", @"(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})");

if (match.Success)
{
    Console.WriteLine(match.Groups["year"].Value);  // 2026
    Console.WriteLine(match.Groups["month"].Value); // 12
}
```

## Greedy and lazy matching

Quantifiers are **greedy** by default: they take as much text as they can, then give some back if the rest of the pattern needs it. Add `?` to make one **lazy**: it takes as little as it can, then takes more only if it must.

```csharp
string text = "<b>one</b> <b>two</b>";

Regex.Match(text, "<b>.*</b>").Value;  // <b>one</b> <b>two</b>
Regex.Match(text, "<b>.*?</b>").Value; // <b>one</b>
```

Here is why the results differ:

- **Greedy `.*`** runs to the end of the text, then steps back until `</b>` fits. The first `</b>` it meets on the way back is the *last* one in the text.
- **Lazy `.*?`** starts with nothing and adds one character at a time. The first `</b>` it meets is the *nearest* one.

Lazy doesn't mean "shortest match anywhere". The engine still starts at the leftmost possible position. Lazy only affects how far the match extends from there.

This stepping back is called **backtracking**. It is usually harmless, but it can make some patterns extremely slow. [How Regex Engines Work](docs/01-How-Regex-Engines-Work.md) explains why.

## Common mistakes

- **Forgetting anchors when validating.** A regex looks for a match *anywhere* in the text, so `\d{4}` matches part of `123456`. Use `^\d{4}\z` to check the whole string.
- **Using `$` when you mean the very end.** In .NET, `$` also matches just before a final newline, so `^\d{4}$` accepts `"1234\n"`. `\z` doesn't.
- **Forgetting to escape a period.** An unescaped `.` matches any character, so `file.txt` also matches `fileXtxt`. Use `file\.txt`.
- **Mixing alternatives and anchors.** `|` has the lowest **precedence** of any regex operator, meaning it is applied last, much as `+` is applied after `×` in arithmetic. So `^cat|dog\z` is read as `(^cat)|(dog\z)`, which matches `catalog`. Use `^(?:cat|dog)\z`.
- **Assuming `\d` means only 0–9.** .NET follows **Unicode**, the standard that covers the world's writing systems, so `\d` also matches digits from other scripts, such as the Arabic-Indic `٣`. Use `[0-9]` if later code expects plain digits.

## When not to use regex

| Task | Use instead |
| --- | --- |
| Find or replace fixed text | `string.Contains`, `string.Replace` |
| Parse JSON | `System.Text.Json` |
| Parse HTML, XML, or other nested text | An HTML parser such as AngleSharp, or `XDocument` for XML |
| Validate dates, numbers, or URLs | `DateOnly.TryParseExact`, `int.TryParse`, `Uri.TryCreate` |

**Why not nested text?** In HTML, tags can contain other tags to any depth. Matching each opening tag to its own closing tag means keeping count of how deep you are, and regular expressions in the original sense can't count without a limit. .NET has an extension for this (balancing groups), but a parser is easier to read and handles cases such as comments and missing tags.

## Learn more

- [.NET regex quick reference](https://learn.microsoft.com/dotnet/standard/base-types/regular-expression-language-quick-reference)
- [regex101](https://regex101.com): test patterns in the browser (choose the .NET flavor)

**Next:** [How Regex Engines Work](docs/01-How-Regex-Engines-Work.md)
