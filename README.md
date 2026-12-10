<h1 align="center">QuantWord</h1>

<p align="center">
  <b>An open-source word processor written in Rust, part of the Quantrinity QuantCooks Suite.</b>
</p>

> [!IMPORTANT]
> **Pre-release rebrand.** QuantWord is a fork of [WordCraft](https://github.com/storytold/wordcraft)
> by the ArtCraft team. This branch renames the user-facing product only. Crate names, binary
> names (`wordcraft`, `wordcraft-cli`), application IDs (`ai.storyteller.wordcraft`), installer
> identities and the upstream icons and brand files are still the upstream ones and must be
> replaced before any release. See [NOTICES.txt](NOTICES.txt).

QuantWord is not affiliated with or endorsed by the ArtCraft team, Learning Machines LLC or the
WordCraft project.

## What it is

A word processor with a ribbon, styles, tables, track changes, references and mail merge. It reads
and writes .docx, also handles .odt, .rtf, .html, .md, .tex and .txt, exports PDF, and runs natively
on macOS, Windows, Linux and BSD, and in the browser through WebAssembly. Every action is a command
that the ribbon, keyboard, a command-line tool and an MCP server all share.

The feature set is the upstream one; see [ROADMAP.md](ROADMAP.md) and
[docs/parity-checklist.md](docs/parity-checklist.md) for its current state.

## Quick start

```sh
cargo run --release -p wordcraft -- --sample        # desktop app with the sample document
cargo run --release -p wordcraft -- report.docx     # open a document
```

Command line:

```sh
wordcraft-cli convert report.docx report.pdf        # docx, pdf, odt, rtf, html, md, tex, txt, png
wordcraft-cli text report.docx                      # plain text
wordcraft-cli inspect report.docx                   # structure as JSON
```

Web: `cd apps/wordcraft-web && trunk serve`, then open <http://127.0.0.1:8771/?sample>.

Interface translations and spelling and hyphenation data come from the optional
[craft-i18n](https://github.com/storytold/craft-i18n) build input: check it out at the commit in
`craft-i18n.rev` and point `CRAFT_I18N_DIR` at it (an absolute path). Without it the build has an
English interface.

Agent use over MCP is documented in [docs/mcp.md](docs/mcp.md) and the
[control protocol](docs/control-protocol.md). Contributor instructions are in [AGENTS.md](AGENTS.md).

## Dependencies

The shared `craft-*` crates come from
[quantrinitylab/quant-cooks-libs](https://github.com/quantrinitylab/quant-cooks-libs), a fork of
[storytold/craft-libs](https://github.com/storytold/craft-libs), pinned to the same revisions as
upstream.

## License and credits

QuantWord is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your
option, the same as upstream WordCraft.

Based on WordCraft, copyright (c) 2026 ArtCraft Team and the WordCraft contributors. Quantrinity
modifications copyright (c) 2026 Quantrinity. Required notices are in [NOTICE](NOTICE) and
[NOTICES.txt](NOTICES.txt); bundled fonts, icons and other assets keep their own licenses, listed in
[ATTRIBUTION.md](ATTRIBUTION.md).

The ArtCraft name, wordmark and logos in [`docs/brand/`](docs/brand/) are trademarks of the
ArtCraft Team and are not covered by the code license (see
[`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt)). They are not used by this README
and must be removed from the fork before release.
