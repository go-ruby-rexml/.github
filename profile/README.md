<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-rexml/brand/main/social/go-ruby-rexml.png" alt="go-ruby-rexml" width="640"></p>

<h1 align="center">go-ruby-rexml</h1>
<p align="center"><strong>Ruby's REXML XML library in pure Go — DOM, parser, serialisers, XPath subset; MRI byte-exact, no cgo.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-rexml.github.io">Website</a> ·
  📚 <a href="https://go-ruby-rexml.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-rexml.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E?style=flat-square"></a>
  <a href="https://github.com/go-ruby-rexml/rexml/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

go-ruby-rexml is a pure-Go (no cgo) reimplementation of the core of Ruby's **REXML** XML library — the tree model, the parser, the serialisers (the compact default formatter and `Formatters::Pretty`), and a widely-used subset of XPath — matching MRI's `rexml` 3.4.4 behaviour **without any Ruby runtime**. It is built from scratch rather than wrapping `encoding/xml`, because REXML's API and round-trip semantics differ: it keeps text and attribute values **raw and still-escaped**, defaults to **single-quoted** attributes, **sorts** attributes by local name in the compact formatter, **self-closes** empty elements, and preserves comments / CDATA / PIs verbatim — so `ParseDocument(xml).ToString()` reproduces what `REXML::Document.new(xml).to_s` emits, byte-for-byte. It was **extracted from rbgo's internals into a reusable standalone library**, bound by `rbgo` as a native module just like go-ruby-yaml and go-ruby-erb — differential-tested against MRI, 100% coverage, CI green across 6 arches.

## Repositories

| Repo | What it is |
|------|------------|
| [**rexml**](https://github.com/go-ruby-rexml/rexml) | the library: Ruby's REXML in pure Go |
| [**docs**](https://github.com/go-ruby-rexml/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-rexml.github.io/docs/) |
| [**go-ruby-rexml.github.io**](https://github.com/go-ruby-rexml/go-ruby-rexml.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-rexml/brand) | logos and brand assets |

## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by
  default.
- **Extracted from rbgo, reusable by anyone.** A standalone library lifted from
  rbgo's internals; `rbgo` binds it as a native module, the same pattern as the
  sibling go-ruby-* modules.
- **MRI byte-exact.** Output matches reference Ruby exactly, validated by a
  differential oracle against the `ruby` binary.
- **Standalone & reusable.** No dependency on the Ruby runtime; the dependency
  runs the other way.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

**Complete — MRI byte-exact.** A wide XML corpus parsed and re-serialised here and by the system `ruby` (`REXML::Document.new(xml).to_s`, `Formatters::Pretty`, `REXML::XPath.match`), compared exactly via stdin/stdout binmode; 100% coverage, gofmt + go vet clean, green across all six 64-bit Go arches.

Differential-tested against MRI at 100% coverage, `gofmt` + `go vet` clean, CI
green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le,
s390x). It is bound into the
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem
as a native module.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
