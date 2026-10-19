<!-- Generated from docs/guide by scripts/wiki-sync.mjs. Edit the guide, not this page. -->

# Somnia user guide

The user guide explains how to use Somnia. It is the front door for people who use the app. Technical design, architecture and decision records stay in the rest of [`docs/`](https://github.com/philppplik/somnia/blob/main/docs/README.md) and are linked from here.

## Status labels

Every page states what is shipped and what is not. We use three labels and nothing else.

| Label | Meaning |
| --- | --- |
| **Stable** | In the latest stable release on [GitHub Releases](https://github.com/philppplik/somnia/releases). |
| **Pre-release** | In an alpha or beta of the current line. Can change or break. Not in the latest stable. |
| **In development** | Concept or branch only. Do not rely on it. |

A passing test, a merged branch or a mock-server run does not move a feature to Stable. Only a published release does.

## Pages

| Start here | Page |
| --- | --- |
| Install, open a project, first save | [Quickstart](Quickstart) |
| What each studio does and where its docs are | [Studios](Studios) |
| The primary button next to Account | [Header hero actions](Hero-Actions) |
| Publish a site over SSH or FTP | [Deploy](Deploy) |
| React, Vue, Svelte, Next, Astro and more | [Frameworks](Frameworks) |
| `somnia run`, background runs, exit codes | [Command line](Cli) |
| Add commands, panels and themes | [Extensions](Extensions) |
| Where options live | [Settings](Settings) |
| Run AI on your own machine | [Local AI](Local-Ai) |
| Something broke | [Troubleshooting](Troubleshooting) |
| Quick answers | [FAQ](Faq) |
| What exists in the editor | [Features](Features) |
| Search selected open text locally | [Local source search](Local-Source-Search) |
| AI and collaboration | [AI and collaboration](Ai-And-Collaboration) |
| Versions and roadmap | [Releases](Releases) |

## Rules for writing docs

See [DOCS-STYLE.md](https://github.com/philppplik/somnia/blob/main/docs/DOCS-STYLE.md). The short version: English, one home per topic, link instead of copy, state the status, no real keys, hosts or personal data in examples.

## Latest prerelease

[Somnia 12.2.0-beta.9](https://github.com/philppplik/somnia/releases/tag/v12.2.0-beta.9) adds advanced export dialogs, timeline markers, automation curves, code line operations and office import/export improvements. Built from the green full-matrix run on ac4717b4.
