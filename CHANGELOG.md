# Changelog

All notable changes to `mediatype` (`Blood-Libs/mediatype`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **256-Byte LUTs & SIMD Fast Paths (`tables.blood`):** Comptime-generated
  `RESTRICTED_CHAR_LUT` (74 bytes), `RESTRICTED_FIRST_LUT` (63 bytes), `OWS_LUT`,
  `ASCII_LOWER_LUT`, exact 16+16-byte SIMD nibble LUTs (`RESTRICTED_NIBBLE_LO`,
  `QUOTE_STOP_NIBBLE_LO`, `ASCII_NIBBLE_HI`) for `std.bytes.find_stop_nibble_not` /
  `find_stop_nibble`, and `u8x16` SIMD ASCII lowercasing & case-insensitive equality.
- **Zero-Allocation Core Types & Parser (`types.blood`, `parse.blood`):**
  - `MediaTypeError` (6 variants matching `mediatype 0.23.0`) and `FormatError`.
  - Compact 24-byte `@derive(Copy)` `MediaTypeView` (`parse_bytes`, `parse_bytes_range`),
    `ParamSpan`, `ParamSpanIter`, and `MediaTypeListBytes`.
  - Zero-allocation borrowed `Name`, `Value`, `Param`, `MediaType`, `ParamsIter`, and
    `MediaTypeList` (`Accept` header scanner honoring quoted commas and `\"` escapes) with
    RFC 7230 / RFC 9110 CRLF-injection defense (`\r`/`\n` rejected in quoted strings).
  - Zero-allocation `Value.unquoted_into`, `Value.unquoted_view`, `Value.unquoted`,
    `Value.quote_into`, and `Value.quote`.
  - Zero-allocation case-insensitive, order-independent, last-value-wins `Eq`, `Hash`, and
    HashDoS-resistant `std.SipHash` across `Name`, `Value`, `MediaType`, and `MediaTypeBuf`.
- **Zero-Allocation Formatters & Canonicalizer (`format.blood`):** `format_into`,
  `canonicalize_into`, and `essence_into` on `MediaTypeView` and `MediaType`, plus owned
  `to_str`, `canonicalize_str`, and `std.Show`.
- **Owned Ergonomic API (`owned.blood`):** `MediaTypeBuf` (`parse`, `new`, `from_parts`,
  `from_media_type`, `ty`, `subty`, `suffix`, `as_str`, `essence`, `canonicalize`, `to_ref`,
  `params`, `get_param`, `set_param`, `remove_params`, `clear_params`, `set_ty`, `set_subty`,
  `set_suffix`) usable as `Map`, `Set`, and `std.SecureMap` keys.
- **Predefined IANA Constants (`names.blood`, `names_vnd.blood`, `names_x.blood`,
  `values.blood`, `consts.blood`):** All 29 `mediatype.values.*` constants, curated IANA
  `mediatype.names.*` / `vnd.*` / `x_.*` constants, and common `MediaType` constants and
  zero-allocation constructors.
- **Verification Suite:** 38 VM tests across `mediatype_tests.blood` (full upstream
  `mediatype 0.23.0` parity, SIMD boundary tests, LUT verification, CRLF-injection defense,
  `SecureMap`, and formatters) and `budget_property_tests.blood` (6 `@budget(max_heap_allocs: 0)`
  proofs, 4 `std.Tape` property tests, and 2 zero-trap fuzz suites).
