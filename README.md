# mz_validate

Validation helpers for common string formats in Mozhi: emails, URLs, hex,
digits, letters, numeric ranges, lengths, ISO dates, UUIDs, Luhn checksums
and prefix matching. Every public function validates its arguments first and
returns a structured `{ok: false, error: "..."}` map instead of aborting the
interpreter on bad input; valid-typed input always gets a plain boolean
answer.

## Install

```
mz i github:mozhi-cb/mz-validate@v1.0.0
```

## Quick start

```mozhi
import mz_validate

echo(mz_validate.is_email("user@example.com"))              # true
echo(mz_validate.is_url_basic("https://example.com/docs"))  # true
echo(mz_validate.is_iso_date("2026-12-10"))                 # true
echo(mz_validate.is_iso_date("2023-02-29"))                 # false
echo(mz_validate.luhn_check("4111111111111111"))            # true
echo(mz_validate.in_range(5, 1, 10))                        # true
echo(mz_validate.is_uuid("123e4567-e89b-12d3-a456-426614174000"))  # true
```

## API

### is_email(s) → boolean
Basic structural email check: no whitespace, exactly one `@`, non-empty local
part without leading/trailing/consecutive dots, and a domain containing at
least one dot with clean dot placement. Not a full RFC check. Errors when `s`
is not a string. Example: `is_email("user@example.com")` → `true`.

### is_url_basic(s) → boolean
True when `s` looks like `scheme://host`: non-empty scheme whose first
character is a letter (remaining chars letters/digits/`+`/`-`/`.`), non-empty
host, no whitespace anywhere. An optional path/query/fragment after the host
is allowed. Errors when `s` is not a string.
Example: `is_url_basic("https://example.com/docs")` → `true`.

### is_hex_str(s) → boolean
True when `s` is non-empty and every character is a hex digit (0-9, a-f,
A-F). No `0x` prefix is accepted. Errors when `s` is not a string.
Example: `is_hex_str("deadBEEF")` → `true`.

### is_digits(s) → boolean
True when `s` is non-empty and every character is an ASCII digit 0-9.
Errors when `s` is not a string. Example: `is_digits("12345")` → `true`.

### is_alpha(s) → boolean
True when `s` is non-empty and every character is an ASCII letter (a-z, A-Z).
Errors when `s` is not a string. Example: `is_alpha("Hello")` → `true`.

### is_alnum(s) → boolean
True when `s` is non-empty and every character is an ASCII letter or digit.
Errors when `s` is not a string. Example: `is_alnum("a1B2")` → `true`.

### in_range(n, lo, hi) → boolean
True when `lo <= n <= hi` (both bounds inclusive). `n`, `lo`, `hi` may be ints
or floats. Errors when any argument is not a number or when `lo > hi`.
Example: `in_range(5, 1, 10)` → `true`.

### min_len(s, n) → boolean
True when `len(s) >= n`. Errors when `s` is not a string or `n` is not a
non-negative int. Example: `min_len("abc", 3)` → `true`.

### max_len(s, n) → boolean
True when `len(s) <= n`. Errors when `s` is not a string or `n` is not a
non-negative int. Example: `max_len("abcd", 3)` → `false`.

### is_iso_date(s) → boolean
True when `s` is a strict `YYYY-MM-DD` date: exactly 10 characters, hyphens
at positions 4 and 7, digits elsewhere, month 01-12 and a real day for that
month (leap-year aware for February). Errors when `s` is not a string.
Example: `is_iso_date("2024-02-29")` → `true`, `is_iso_date("2023-02-29")`
→ `false`.

### is_uuid(s) → boolean
True when `s` is a canonical UUID: 8-4-4-4-12 hex groups separated by
hyphens (36 characters total, either hex case). Errors when `s` is not a
string. Example: `is_uuid("123e4567-e89b-12d3-a456-426614174000")` → `true`.

### luhn_check(s) → boolean
True when `s` is a non-empty all-digit string that passes the Luhn checksum
(credit-card style validation). Non-digit characters make the number invalid,
so they return `false` rather than an error. Errors when `s` is not a string.
Example: `luhn_check("79927398713")` → `true`.

### starts_with_any(s, arr) → boolean
True when `s` starts with at least one of the prefix strings in `arr`; an
empty array yields `false`. Errors when `s` is not a string or `arr` is not
an array of strings. Example: `starts_with_any("bot-7", ["bot-", "usr-"])`
→ `true`.

## Testing

```
cd mz_validate && mz test
```

The suite covers every function including invalid-argument error maps and is
fully deterministic (no randomness, network or time dependence).

## License

MIT — Copyright (c) 2026 mozhi-cb. See LICENSE.
