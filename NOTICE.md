# NOTICE

`mediatype` (`Blood-Libs/mediatype`) is an independent, clean-room pure Blood implementation
of an RFC 6838 / RFC 9110 MIME Media Type parser, canonicalizer, structured syntax suffix
and parameter toolkit, and HTTP `Accept` header `MediaTypeList` iterator.

## Upstream Reference & Specifications Studied

- **Rust Reference Crate:** `mediatype` `0.23.0`
  - **Repository:** <https://github.com/picoHz/mediatype>
  - **Crates.io `mediatype 0.23.0` VCS SHA-1 (`.cargo_vcs_info.json`):** `527706e30e249b8a00b358809379db6774446be6`
  - **Original License:** MIT License
  - **Original Author / Copyright:** `picoHz` (`Copyright (c) 2022 picoHz`)
- **Standards & Registries Studied:**
  - **RFC 6838** — *Media Type Specifications and Registration Procedures* (restricted name grammar, 127-byte component limit, `+suffix` syntax).
  - **RFC 6839** — *Additional Media Type Structured Syntax Suffixes*.
  - **RFC 9110 §5.6.2 / §5.6.4 / §8.3.1 / §12.5.1** (and RFC 7230 §3.2.6 / RFC 7231 §5.3.2) — HTTP media-type parameters, `quoted-string` / `quoted-pair` unescaping, CRLF-injection defense (rejecting raw CR/LF inside quoted values while allowing HTAB), and comma-separated `Accept` header lists.
  - **IANA Media Types & Character Sets Registries** — standard top-level types, structured syntax suffixes, common subtypes, and predefined parameter values.

## Semantics Implemented

- **Lookup Tables & SIMD Scanners (`tables.blood`):** 256-byte `RESTRICTED_CHAR_LUT` (74 bytes),
  `RESTRICTED_FIRST_LUT` (63 bytes), `OWS_LUT`, `ASCII_LOWER_LUT`, and exact 16+16-byte SIMD
  nibble lookup tables (`RESTRICTED_NIBBLE_LO`, `QUOTE_STOP_NIBBLE_LO`, `ASCII_NIBBLE_HI`)
  for `std.bytes.find_stop_nibble_not` / `find_stop_nibble` plus `u8x16` SIMD ASCII lowercase
  and case-insensitive equality.
- **Zero-Allocation Borrowed Core (`types.blood`, `parse.blood`):** 24-byte `@derive(Copy)`
  `MediaTypeView` (`parse_bytes`, `parse_bytes_range`), borrowed `Name`, `Value`, `Param`,
  `MediaType`, `ParamsIter`, `ParamSpanIter`, `MediaTypeList`, and `MediaTypeListBytes`
  performing zero heap allocations even on 127-byte vendor names and escaped quoted strings,
  with order-independent, last-value-wins `Eq`, `Hash`, and HashDoS-resistant `std.SipHash`.
- **Zero-Allocation Formatters & Canonicalizer (`format.blood`):** `format_into`,
  `canonicalize_into`, and `essence_into` on both `MediaTypeView` and `MediaType`, plus
  `Value.unquoted_into` and `Value.quote_into`.
- **Owned Mutable/Map-Key Type (`owned.blood`):** `MediaTypeBuf` with `parse`, `new`,
  `from_parts`, `ty`, `subty`, `suffix`, `as_str`, `essence`, `canonicalize`, `to_ref`,
  `params`, `get_param`, `set_param`, `remove_params`, `clear_params`, `set_ty`, `set_subty`,
  `set_suffix`, `Eq`, `Hash`, `SipHash`, and `Show`.
- **Predefined IANA Constants (`names.blood`, `names_vnd.blood`, `names_x.blood`,
  `values.blood`, `consts.blood`):** all 29 predefined `values.*` constants, curated IANA
  `names.*` / `names.vnd.*` / `names.x_.*` constants, and common `MediaType` constants and
  zero-allocation static constructors.

This repository contains no source code copied verbatim from any upstream Rust crate; all
Blood source files are original implementations written in Blood `v0.0.26` and licensed under
the MIT License (see [`LICENSE`](LICENSE)).
