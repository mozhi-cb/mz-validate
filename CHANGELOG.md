# Changelog

## 1.0.0 - 2026-12-10

### Added
- Initial release: min_len, max_len, is_uuid, is_email, is_alpha, is_alnum,
  in_range, is_digits, is_hex_str, luhn_check, is_iso_date, is_url_basic,
  starts_with_any.
- Structured error maps for every invalid-argument path (no native aborts).
- Strict ISO date validation with real month/day and leap-year checks.
- Deterministic test suite and runnable example.
