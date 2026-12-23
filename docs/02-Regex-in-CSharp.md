# Regex in C#

[← Regex Guide](../README.md) | [How Regex Engines Work](01-How-Regex-Engines-Work.md) | [Regex in SQL →](03-Regex-in-SQL.md)

Everything here is in the `System.Text.RegularExpressions` namespace.

## Which method do I need?

| Goal | Method |
| --- | --- |
| Check whether text matches | `Regex.IsMatch` |
| Get the first match | `Regex.Match` |
| Get every match | `Regex.Matches` |
| Replace matches | `Regex.Replace` |
| Split text at matches | `Regex.Split` |

### Find every match

```csharp
foreach (Match match in Regex.Matches("Fixes #12 and #48", @"#(\d+)"))
{
    Console.WriteLine(match.Groups[1].Value);
}
// 12
// 48
```

`Groups[0]` is the whole match. Your own groups start at `Groups[1]`.

### Replace

Use `$1` or `${name}` to insert a captured group:

```csharp
string result = Regex.Replace("Lovelace, Ada", @"(?<last>\w+), (?<first>\w+)", "${first} ${last}");
// Ada Lovelace
```

Pass a function when the replacement needs logic. .NET calls it once per match and inserts whatever it returns. This is called a **match evaluator**.

```csharp
string doubled = Regex.Replace("3 apples, 5 pears", @"\d+", m => (int.Parse(m.Value) * 2).ToString());
// 6 apples, 10 pears
```

### Split

```csharp
string[] parts = Regex.Split("red, green;blue", @"[,;]\s*");
// ["red", "green", "blue"]
```

If the pattern contains a capturing group, the captured text is included in the results:

```csharp
Regex.Split("1+2-3", "[+-]");   // ["1", "2", "3"]
Regex.Split("1+2-3", "([+-])"); // ["1", "+", "2", "-", "3"]
```

Use `(?:...)` if you need a group but don't want its text.

## Options

Combine options with `|`, for example `RegexOptions.IgnoreCase | RegexOptions.Multiline`.

| Option | Effect |
| --- | --- |
| `IgnoreCase` | Ignores upper and lower case |
| `Multiline` | `^` and `$` match at the start and end of every line |
| `Singleline` | `.` also matches newlines |
| `IgnorePatternWhitespace` | Allows spaces and `#` comments in the pattern |
| `CultureInvariant` | Ignores the current culture when used with `IgnoreCase` |
| `NonBacktracking` | Uses an engine with linear matching time (.NET 7+) |

`Multiline` and `Singleline` sound like opposites, but they affect different things. `Multiline` changes `^` and `$`. `Singleline` changes `.`. You can use both together.

### Why `CultureInvariant` matters

A **culture** is .NET's set of regional rules, including how letters change case. In Turkish, the uppercase of `i` is `İ`, not `I`. As a result, this check depends on the settings of the machine it runs on:

```csharp
Regex.IsMatch("FILE", "file", RegexOptions.IgnoreCase);
// true in English, false in Turkish

Regex.IsMatch("FILE", "file", RegexOptions.IgnoreCase | RegexOptions.CultureInvariant);
// true everywhere
```

Add `CultureInvariant` when you match text meant for computers, such as file names, keywords, or codes.

## Reusing a pattern

Before it can match anything, .NET must **parse** the pattern and turn it into instructions for the engine. That costs far more than a typical short match, so do it once and reuse the result. It is like translating a recipe once and keeping the copy, instead of translating it again for every meal.

| Approach | When the work happens | Use it when |
| --- | --- | --- |
| `[GeneratedRegex]` | When you build the project | The pattern is fixed and you use .NET 7+ |
| `static readonly Regex` | Once, at run time | You use an older version, or the pattern is known only at run time |
| `Regex.IsMatch(...)` and other static methods | At run time, with a small cache of recent patterns | Occasional use |
| `new Regex(...)` in a loop | Every time | Avoid |

`[GeneratedRegex]` uses a **source generator**, a compiler feature that writes C# code during the build. It turns your pattern into ordinary C# matching code. This makes startup faster, lets you step through the matching in a debugger, and turns an invalid pattern into a build error instead of a run-time exception.

```csharp
public static partial class OrderNumber
{
    [GeneratedRegex(@"^[A-Z]{2}-[0-9]{4}\z")]
    private static partial Regex Pattern();

    public static bool IsValid(string value) => Pattern().IsMatch(value);
}
```

The class and the method must both be `partial`, because you write one part and the generator writes the other.

## Staying safe

.NET's default engine uses **backtracking**: when a match attempt fails, it returns to an earlier choice and tries another. With a pattern such as `^(a+)+$`, the number of choices doubles with each character. In our test, 26 `a` characters followed by `!` took over 4 seconds to fail. See [Catastrophic backtracking](01-How-Regex-Engines-Work.md#catastrophic-backtracking) for the full explanation.

An attacker can exploit this by sending a short string that keeps a CPU core busy. This is called **ReDoS** (regular expression denial of service). It needs very little traffic, because the cost comes from the text's shape rather than its size.

When the input comes from users, use these defenses:

1. **Fix the pattern.** Remove nested quantifiers and other ambiguity. See [How to fix a pattern](01-How-Regex-Engines-Work.md#how-to-fix-a-pattern).

2. **Set a timeout.** By default, .NET has none. A timeout doesn't make the pattern faster, but it limits the damage.

   ```csharp
   try
   {
       bool ok = Regex.IsMatch(input, pattern, RegexOptions.None, TimeSpan.FromMilliseconds(250));
   }
   catch (RegexMatchTimeoutException)
   {
       // Treat the input as invalid
   }
   ```

   With `[GeneratedRegex]`, set `matchTimeoutMilliseconds` in the attribute.

3. **Consider `RegexOptions.NonBacktracking`.** It follows all the options at once instead of trying them in turn, so matching time grows linearly with the text length. In exchange, it doesn't support lookarounds, backreferences, or atomic groups. .NET throws a `NotSupportedException` if you use one.

4. **Escape user text** before you put it in a pattern. Otherwise its metacharacters become part of your pattern, in the same way that unescaped text causes SQL injection.

   ```csharp
   string pattern = @"\b" + Regex.Escape(userText) + @"\b";
   ```

   `\b` only works as expected here if the text starts and ends with a word character.

5. **Don't run patterns written by users** unless you have to. If you must, use both `NonBacktracking` and a timeout.

**Next:** [Regex in SQL](03-Regex-in-SQL.md)
