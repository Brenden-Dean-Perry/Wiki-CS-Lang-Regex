# Regex in SQL Server and PostgreSQL

[← Regex Guide](../README.md) | [How Regex Engines Work](01-How-Regex-Engines-Work.md) | [Regex in C#](02-Regex-in-CSharp.md) | [Regex Recipes](04-Regex-Recipes.md)

Both databases support regex, but **each uses a different engine from .NET**. There is no single regex standard that every engine follows. Think of dialects of one language: the basics are shared, but some words are missing or mean something else. Test a C# pattern again before you use it in SQL.

## Version requirements

| Database | What you need |
| --- | --- |
| SQL Server | SQL Server 2025 or Azure SQL. Not available in SQL Server 2022 or earlier. |
| PostgreSQL | The `~` operators work in every supported version. `regexp_like`, `regexp_count`, `regexp_instr`, and `regexp_substr` need version 15 or later. |

In SQL Server, `REGEXP_LIKE`, `REGEXP_MATCHES`, and `REGEXP_SPLIT_TO_TABLE` also need database compatibility level 170. The **compatibility level** is a setting that makes a database keep the behavior of a particular SQL Server version. A database upgraded from an older server can keep its old level, so these functions may be missing even on SQL Server 2025.

```sql
-- Check the current level
SELECT name, compatibility_level FROM sys.databases WHERE name = DB_NAME();

-- Change it (test first, because this can affect query plans)
ALTER DATABASE [YourDatabase] SET COMPATIBILITY_LEVEL = 170;
```

## Which function do I need?

| Goal | C# | SQL Server | PostgreSQL |
| --- | --- | --- | --- |
| Check for a match | `Regex.IsMatch` | `REGEXP_LIKE` | `~` or `regexp_like` |
| Get the first match | `Regex.Match` | `REGEXP_SUBSTR` | `regexp_substr` or `regexp_match` |
| Get every match | `Regex.Matches` | `REGEXP_MATCHES` | `regexp_matches` with `'g'` |
| Count matches | `Regex.Count` | `REGEXP_COUNT` | `regexp_count` |
| Replace | `Regex.Replace` | `REGEXP_REPLACE` | `regexp_replace` |
| Split into rows | `Regex.Split` | `REGEXP_SPLIT_TO_TABLE` | `regexp_split_to_table` |

## SQL Server

```sql
-- Filter rows
SELECT * FROM Orders
WHERE REGEXP_LIKE(OrderNumber, '^[A-Z]{2}-[0-9]{4}$');

-- Ignore case with the 'i' flag
SELECT * FROM Orders
WHERE REGEXP_LIKE(OrderNumber, '^ab-', 'i');

-- Extract group 1: start at character 1, take match 1, case-sensitive
SELECT REGEXP_SUBSTR('Fixes #12 and #48', '#([0-9]+)', 1, 1, 'c', 1);
-- 12

-- Replace every match (the default)
SELECT REGEXP_REPLACE('Lovelace, Ada', '(\w+), (\w+)', '\2 \1');
-- Ada Lovelace

-- Return one row per match
SELECT match_value FROM REGEXP_MATCHES('Fixes #12 and #48', '#[0-9]+');
-- #12
-- #48

-- Validate a column
ALTER TABLE Orders ADD CONSTRAINT CK_Orders_OrderNumber
CHECK (REGEXP_LIKE(OrderNumber, '^[A-Z]{2}-[0-9]{4}$'));
```

`REGEXP_LIKE` is a **predicate**: an expression that is true or false, like `x > 5`. Use it directly in `WHERE` or `CHECK`, and don't add `= 1` after it.

`REGEXP_MATCHES` and `REGEXP_SPLIT_TO_TABLE` are **table-valued functions**. They return rows, so they go in the `FROM` clause like a table.

**On SQL Server 2022 or earlier**, `LIKE` handles simple shapes:

```sql
SELECT * FROM Orders
WHERE OrderNumber LIKE '[A-Z][A-Z]-[0-9][0-9][0-9][0-9]';
```

`LIKE` follows the column's **collation**, the rules for comparing and sorting its text. Many collations ignore case, so this query may also match `ab-1234`. The regex functions don't follow collation and are case-sensitive unless you pass `'i'`.

## PostgreSQL

| Operator | Meaning |
| --- | --- |
| `~` | Matches |
| `~*` | Matches, ignoring case |
| `!~` | Doesn't match |
| `!~*` | Doesn't match, ignoring case |

```sql
-- Filter rows
SELECT * FROM orders
WHERE order_number ~ '^[A-Z]{2}-[0-9]{4}$';

-- Extract group 1 (regexp_match returns an array)
SELECT (regexp_match('Fixes #12 and #48', '#([0-9]+)'))[1];
-- 12

-- Replace every match: you need the 'g' flag
SELECT regexp_replace('too   many    spaces', '\s+', ' ', 'g');
-- too many spaces

-- Return one row per match
SELECT m[1] FROM regexp_matches('Fixes #12 and #48', '#([0-9]+)', 'g') AS m;
-- 12
-- 48

-- Validate a column
ALTER TABLE orders ADD CONSTRAINT ck_orders_order_number
CHECK (order_number ~ '^[A-Z]{2}-[0-9]{4}$');
```

> **Watch out:** Without `'g'`, `regexp_replace` changes only the *first* match. C# and SQL Server replace them all by default.

## What changes between engines

| Feature | C# | SQL Server | PostgreSQL |
| --- | --- | --- | --- |
| Lookarounds, such as `(?=...)` | Yes | **No** | Yes |
| Backreferences in a pattern, such as `(\w)\1` | Yes | **No** | Yes |
| Get a group by name | Yes | **No**, use its number | **No**, use its number |
| Word boundary | `\b` | `\b` | **`\y`** |
| Very end of the string | `\z` | `$` or `\z` | `$` or `\Z` |
| `.` matches a newline by default | No | No | **Yes** |
| Group in replacement text | `$1` | `\1` | `\1` |

### Why SQL Server has fewer features

SQL Server uses Google's **RE2**, an automaton engine. It reads the text once and tracks every possible match at the same time, instead of trying options and backtracking. That keeps matching time linear, so one bad pattern can't tie up a shared server through exponential backtracking.

The price is that it can't support features that depend on remembering captured text or on checking the same position twice. [How Regex Engines Work](01-How-Regex-Engines-Work.md#automaton-engines) explains this in detail.

You can often replace a lookaround with a capturing group. To get the number before `px`:

```sql
-- C# and PostgreSQL: [0-9]+(?=px)
-- SQL Server: match "px" too, but return only group 1
SELECT REGEXP_SUBSTR('width: 12px', '([0-9]+)px', 1, 1, 'c', 1);
-- 12
```

### Greedy and lazy in PostgreSQL

In C#, each quantifier is greedy or lazy on its own. In PostgreSQL, the first quantifier usually sets the preference for the *whole* pattern:

```sql
SELECT substring('XY1234Z', 'Y*([0-9]{1,3})');  -- 123
SELECT substring('XY1234Z', 'Y*?([0-9]{1,3})'); -- 1
```

In the second query, the lazy `Y*?` comes first, so the whole match is as short as possible, and `{1,3}` takes only one digit. In C#, the same pattern captures `123`. Avoid mixing greedy and lazy quantifiers in PostgreSQL. A negated class, such as `[^"]*`, is a clearer way to stop at a certain character.

## Performance

An **index** works like the index of a book: entries are sorted, so the database can jump to the right place. That only helps if you know how the text *starts*. You can quickly look up words beginning with "reg", but to find words *containing* "reg" you must read every entry.

The same applies to regex:

| Pattern | What the database can do |
| --- | --- |
| `^AB-[0-9]+` | Every match starts with `AB-`, so it may jump to that part of the index (an **index seek**) |
| `[0-9]+$` | The start is unknown, so it must check every row (a **scan**) |

A condition that can use an index seek is called **SARGable**, from "search argument".

- **SQL Server:** `REGEXP_LIKE` is SARGable only if the pattern starts with `^`.
- **PostgreSQL:** a pattern that starts with `^` and fixed text can sometimes use an ordinary index, depending on its collation or operator class.

Other ways to keep queries fast:

- **Filter with cheaper conditions too**, such as a date range on an indexed column, so that fewer rows reach the regex.
- **Prefer `LIKE` for simple prefixes**, such as `LIKE 'AB-%'`.
- **Use a trigram index for searches in the middle of text in PostgreSQL.** A **trigram** is a group of three characters: `regex` contains `reg`, `ege`, and `gex`. The `pg_trgm` extension indexes these groups, so the database can skip rows that lack the ones your pattern needs.

  ```sql
  CREATE EXTENSION IF NOT EXISTS pg_trgm;
  CREATE INDEX ix_orders_number_trgm ON orders USING gin (order_number gin_trgm_ops);
  ```

- **Don't run patterns written by users.** If you must in PostgreSQL, set a `statement_timeout`.

## Learn more

- [SQL Server regex functions](https://learn.microsoft.com/sql/t-sql/functions/regular-expressions-functions-transact-sql)
- [PostgreSQL pattern matching](https://www.postgresql.org/docs/current/functions-matching.html)
- [RE2 syntax](https://github.com/google/re2/wiki/Syntax), used by SQL Server

**Next:** [Regex Recipes](04-Regex-Recipes.md)
