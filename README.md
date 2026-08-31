# ISO 24495 Plain Language Skills

A Claude Code plugin with seven [Agent Skills](https://code.claude.com/docs/en/skills) that apply plain language principles inspired by the ISO 24495 *Plain language* series, plus an **ISO 24495 output style** that holds every response to the core rules.

This is a slimmed fork of [GaZmagik/iso-24495](https://github.com/GaZmagik/iso-24495) (MIT). It keeps only what Claude Code needs: the skills, the output style, and the plugin manifests. The upstream Codex support, CI, tests, and traffic analytics are removed.

## Skills

| Skill | Scope |
|-------|-------|
| `iso-24495-1` | Core principles. Governs all user-facing output: no filler preambles, short sentences and paragraphs, active voice, scannable structure, concrete instructions. |
| `iso-24495-2` | Legal writing: contracts, licences, and compliance text. |
| `iso-24495-3` | Science and technical writing: documentation, architecture, and code review. |
| `iso-24495-4` | Organisational implementation (provisional): plain language gap analysis with deterministic scoring. Its scripts run with [Bun](https://bun.sh). |
| `iso-24495-5` | Document design (provisional): structuring complex documents so readers can find and navigate content. Ships ADR, runbook, and design document templates. |
| `iso-24495-code` | Plain language in code: unit order, names, comments, and error messages. |
| `iso-24495-text-audit` | User-invoked text audit of a `.md`, `.markdown`, or `.txt` file or directory. Never activates automatically. |

The core skill activates the relevant writing skills automatically. The writing skills preserve code blocks, commands, and logs untouched; technical and legal accuracy always supersede formatting rules.

## Installation

```
/plugin marketplace add https://github.com/devongermano/iso-24495.git
/plugin install iso-24495-plain-language@iso-24495
```

Select the output style with `/output-style`, or set `"outputStyle": "ISO 24495"` in your settings to apply the core rules to every response.

## Usage

The agent loads a skill when its description matches the task. To apply one explicitly, ask for it by name: "Apply `iso-24495-2` to this licence text."

Invoke the text audit directly with one file or directory:

```text
/iso-24495-plain-language:iso-24495-text-audit docs/policy.md
```

For `iso-24495-4`, name your project's known acronyms in `.iso-24495-4/acronyms.json` so the audit does not flag terms your readers already know.

## Disclaimer

This unofficial project is not affiliated with, endorsed by, or approved by the International Organization for Standardization (ISO). The skills contain original guidance inspired by the ISO 24495 series. They do not reproduce the text of any ISO standard.
