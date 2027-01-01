# `mediatype` — Pure Blood Zero-Alloc RFC 6838 / RFC 9110 MIME Media Type Toolkit

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/mediatype/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/mediatype/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/mediatype@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/mediatype/](https://blood-libs.github.io/mediatype/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.064 ms | 2.554 ms | **Blood 2.40× faster** |
| WASM32 `Oz` gz | 7.4 KiB | 17.9 KiB | -59% |
| Native ELF / RSS | 175.4 KiB / 2000 KiB | 317.3 KiB / 2540 KiB | -45% ELF |
| LLVM Tests | 38/38 passed (0.84s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **RFC 6838 / RFC 9110 MIME Media Type** parser, canonicalizer,
structured syntax `+suffix` & parameter toolkit, and HTTP `Accept` header `MediaTypeList`
scanner in pure **Blood `v0.0.26`** with full semantic parity against
[`picoHz/mediatype`](https://github.com/picoHz/mediatype) (`mediatype 0.23.0`, MIT).

## Capabilities & Scope

- **Zero-Allocation Borrowed Parser (`parse.blood`, `types.blood`):**
  - `MediaType.parse(s)` validates `type/subtype`, optional `+suffix` (splitting on the last
    `+` per RFC 6838 / `mediatype 0.23.0`), and all `; name=value` parameters in a single
    pass with **0 heap allocations** — no parameter `Vec` or string copies.
  - `parse_bytes` / `parse_bytes_range` produce a compact 24-byte `@derive(Copy)`
    `MediaTypeView` over raw `[u8]` slices with `ParamSpanIter` and `MediaTypeListBytes`.
  - `ParamsIter` and `MediaTypeList` (`Accept` header comma-separated parser, honoring
    commas and `\"` escapes inside quoted-strings) execute with **0 heap allocations**.
  - Enforces RFC 7230 §3.2.6 / RFC 9110 §5.6.4 CRLF-injection defense inside quoted-string
    parameter values (rejecting raw `\r` and `\n`, permitting HTAB and SP).
- **256-Byte LUTs + SIMD Fast Paths (`tables.blood`):**
  - Comptime-generated 256-byte LUTs (`RESTRICTED_CHAR_LUT`, `RESTRICTED_FIRST_LUT`,
    `OWS_LUT`, `ASCII_LOWER_LUT`) paired with exact 16+16-byte SIMD nibble lookup tables
    dispatched to `std.bytes.find_stop_nibble_not` / `find_stop_nibble` and `u8x16` SIMD
    ASCII lowercasing / case-insensitive comparison.
- **Exact Case-Insensitive & Duplicate-Aware Semantics (`parse.blood`, `owned.blood`):**
  - Original letter case is preserved by `as_str()` and `Show` / `to_str()`.
  - `Eq`, `Hash`, and HashDoS-resistant `std.SipHash` are ASCII case-insensitive on type,
    subtype, suffix, and parameter names; case-sensitive (unquoted) on parameter values;
    order-independent across parameters; and last-value-wins on duplicate parameter names —
    all computed with **0 heap allocations**.
  - `Value.unquoted_into` / `Value.unquoted` / `Value.quote_into` / `Value.quote` implement
    exact `quoted-pair` unescaping and re-quoting parity with `mediatype 0.23.0`.
- **Zero-Allocation Formatters & Canonicalization (`format.blood`):**
  - `format_into`, `canonicalize_into`, and `essence_into` write directly into
    caller-supplied `[u8]` slices (returning `FormatError.BufferTooSmall` on overflow).
  - `essence()` strips all parameters while preserving case; `canonicalize()` lowercases
    type, subtype, suffix, and parameter names, normalizes separators to `"; name=value"`,
    and preserves parameter values verbatim.
- **Owned Ergonomic `MediaTypeBuf` (`owned.blood`):**
  - Owned media type suitable for `Vec`, `Map`, `Set`, and HashDoS-safe `std.SecureMap`
    keys, with `set_param`, `remove_params`, `clear_params`, `set_ty`, `set_subty`,
    `set_suffix`, `canonicalize`, `essence`, and zero-copy `to_ref`.
- **Predefined IANA Constants (`names.blood`, `names_vnd.blood`, `names_x.blood`,
  `values.blood`, `consts.blood`):**
  - All 29 `mediatype.values.*` constants, curated `mediatype.names.*` / `names.vnd.*` /
    `names.x_.*` constants, and common `MediaType` string constants and zero-allocation
    constructors (`MediaType.text_plain()`, `MediaType.application_ld_json()`,
    `MediaType.image_svg_xml()`, `MediaType.multipart_form_data()`, etc.).

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles natively and to freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Proven zero-allocation hot paths:** 6 `@budget(max_heap_allocs: 0)` proofs verify that
  parsing, `ParamsIter`, `MediaTypeList`, `Value.unquoted_into`, `Value.quote_into`,
  `format_into`, `canonicalize_into`, `essence_into`, duplicate-aware `Eq`/`Hash`, and
  keyed `std.SipHash` perform zero heap allocations even past Blood's 23-byte SSO threshold.
- **Verified & fuzz-hardened:** 38 VM tests across `mediatype_tests.blood` (all upstream
  `mediatype 0.23.0` tests, SIMD lane boundary tests at 15..127 bytes, LUT verification,
  CRLF-injection defense, `SecureMap`, and slice formatting) and `budget_property_tests.blood`
  (6 `@budget(max_heap_allocs: 0)` proofs, 4 `std.Tape` property tests, and 2 zero-trap fuzz
  suites).

## Installation

Add `mediatype` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "mediatype", git: "https://github.com/Blood-Libs/mediatype", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Allocation Parse, Inspect & Canonicalize

```blood
let raw: str = "IMAGE/SVG+XML;  CHARSET=UTF-8;  profile=\"https://example.com/svg\"; "
let mt: mediatype.MediaType = mediatype.MediaType.parse(raw)?

assert mt.ty.eq_str(mediatype.names.IMAGE)
assert mt.subty.eq_str(mediatype.names.SVG)
assert mt.suffix is .Some(sf) && sf.eq_str(mediatype.names.XML)
assert mt.get_param_str(mediatype.names.CHARSET) is .Some(cs) && cs.eq_unquoted(mediatype.values.UTF_8)
assert mt.essence() == mediatype.MediaType.image_svg_xml()

let out: [u8; 128] = [0u8; 128]
let n: u64 = mt.canonicalize_into(mut out)?
assert std.bytes.eq(out[0u64..n], "image/svg+xml; charset=UTF-8; profile=\"https://example.com/svg\"")
```

### `Accept` Header Parsing (`MediaTypeList`)

```blood
let list: mediatype.MediaTypeList = mediatype.MediaTypeList.new(
    "text/html, application/xhtml+xml, application/xml;q=0.9, */*;q=0.8",
)
while list.next() is .Some(item) {
    if item is .Ok(mt) {
        let _ = mt.get_param_str(mediatype.names.Q)
    }
}
```

### Owned `MediaTypeBuf` Mutation & `SecureMap` Lookup

```blood
let buf: mediatype.MediaTypeBuf = mediatype.MediaTypeBuf.parse(
    "text/plain; charset=US-ASCII; charset=UTF-8; format=fixed",
)?
buf.set_param(
    mediatype.Name.new_unchecked(mediatype.names.CHARSET),
    mediatype.Value.new_unchecked(mediatype.values.UTF_8),
)
assert buf.to_str() == "text/plain; format=fixed; charset=UTF-8"
```

## Parity & Coverage vs Upstream `mediatype 0.23.0`

| Capability | Upstream `mediatype 0.23.0` | `mediatype` `v0.1.0` |
|---|---|---|
| RFC 6838 restricted name validation (127-byte limit, alnum/`*` start, 74 valid chars) | Yes | Yes (256-byte LUT + SIMD nibble scan) |
| Exact `type/subtype` + last-`+` `suffix` splitting & error taxonomy (`MediaTypeError`) | Yes (6 variants) | Yes (100% parity across all 6 variants) |
| Quoted-string `quoted-pair` parsing, CRLF-injection defense (`\r`/`\n` rejected) | Yes | Yes |
| `Value.unquoted` / `Value.quote` escaping & unescaping parity | Yes | Yes (owned + zero-alloc `*_into`) |
| Case-insensitive, order-independent, last-value-wins `Eq` & `Hash` | Yes (via `BTreeMap` allocs) | **Yes (zero heap allocations + `std.SipHash`)** |
| Borrowed `MediaType` & `ParamsIter` without parameter vector allocation | No (`Indices` allocates `Box`) | **Yes (`@budget(max_heap_allocs: 0)`)** |
| Compact byte-slice `MediaTypeView` & `MediaTypeListBytes` | No | **Yes (24-byte `@derive(Copy)`)** |
| `MediaType.essence()` & `canonicalize()` | Yes | Yes (owned + zero-alloc `*_into`) |
| Owned `MediaTypeBuf` (`as_str`, `to_ref`, `set_param`, `remove_params`, `clear_params`) | Yes | Yes |
| `MediaTypeList` (`Accept` header comma-separated parser with quoted commas & `size_hint`) | Yes | Yes (zero heap allocations) |
| Predefined `values.*` constants | 29 constants | **All 29 constants** |
| Predefined `names.*` / `vnd.*` / `x_.*` constants | 1,883 IANA entries | Curated ~200+ common IANA/RFC/vnd/x- constants |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes (`#![no_std]` + `alloc`) | **Yes (`caps: []`, 0 external deps)** |

## Known Limitations

- **Curated `names` catalog:** Rather than embedding all 1,883 legacy IANA `vnd.*` vendor
  entries as compile-time symbols, `mediatype.names`, `mediatype.names.vnd`, and
  `mediatype.names.x_` provide all standard top-level types, RFC 6839 structured syntax
  suffixes, standard parameter names, and ~200 widely used subtypes (plus all 29
  `mediatype.values.*` constants). Any valid RFC 6838 name up to 127 bytes can be constructed
  directly via `Name.new(s)` or parsed via `MediaType.parse(s)`.
- **No `serde` integration:** Blood uses `@derive(std.Json)` instead of Rust's optional
  `serde` feature; callers serialize/deserialize via `as_str()` / `to_str()` and
  `MediaTypeBuf.parse(s)`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `mediatype` 0.23.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`3094747853859881987`), ABBA interleaving, and `5×` liveness gates. Full harness and all 300 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 294-mediatype Benchmark Workload (RFC 6838 / RFC 9110 MIME Media Type Parsing, Canonicalization, Parameter Unquoting & `Accept` Header List Scanning)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.064 ms/call | 2.554 ms/call | **Blood 2.40× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2000 KiB | 2540 KiB | -21% |
| **Native ELF binary** (stripped release) | 175.4 KiB | 317.3 KiB | -45% |
| **Release build time** (cold) | 1.8s | 2.8s | 1.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.397 ms/call | 3.865 ms/call | **Blood 2.77× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 31.9 KiB / **10.4 KiB** | 48.7 KiB / 19.1 KiB | -46% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 15.5 KiB / **7.4 KiB** | 38.3 KiB / 17.9 KiB | -59% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=38 executed=38 passed=38 failed=0 skipped=0 refused=0` (0.84s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.40× faster natively** (`1.064 ms` vs `2.554 ms`) and **Blood is 2.77× faster in WASM32** (-59% `Oz` gz), with `0 unsafe`, `caps: []`, -45% native ELF, and -21% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and RFC references are documented in [`NOTICE.md`](NOTICE.md).
