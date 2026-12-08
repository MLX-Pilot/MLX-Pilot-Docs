# Delivery and validation retrospective for the second half of 2026

English · [Português (Brasil)](2026-12-08-retrospectiva-pi4.pt-BR.md)

Updated December 8, 2026. This record covers MLX Pilot's development from August through the final capstone presentation. The semester baseline is [`main` at `0ad984a`](https://github.com/MLX-Pilot/MLX-Pilot/commit/0ad984a7fdf698d51a08ee2d548bea1a5ffb9291). The December integrations are listed separately below.

## Changes integrated into the app

- **Agent and interface.** The agent displays the active model and streams reasoning. Its OODA loop handles multi-step tasks. The interface gained a central conversation, collapsible history, and a composer accessible at 960 × 600. The app also validates inputs, persists sessions, and enforces execution modes and approval policies when navigating or reopening a conversation. [Agent architecture](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/agent_architecture.md) · [September test report](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/agent-test-report-2026-09-13.md) · [Semester delivery](https://github.com/MLX-Pilot/MLX-Pilot/pull/72).
- **Channels and accounts.** The dashboard brings account setup and channel activation together. Atomic settings writes resolved the HTTP 502 responses observed during concurrent account updates. [Channel bridge protocol](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/channel-bridge-protocol-v1.md) · [Validation report](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/release-gate-report.md).
- **Native workflows.** The editor now runs workflows in the MLX Pilot engine and stores them with execution history in the daemon. The engine supports importing n8n workflows, webhook triggers, and MCP tools over stdio. In the editor, users can select a provider and model, connect or duplicate nodes, and review results. [Native engine integration](https://github.com/MLX-Pilot/MLX-Pilot/pull/67) · [Workflow guide](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/workflows.md).
- **WASM plugins, Reading Notes, and Presentation Studio.** The desktop manages sandboxed plugins, configures credentials, and grants access to services and documents. Reading Notes searches the catalog and builds editable notebooks for the Studio. The Studio supports review and export to PDF, PowerPoint, and HTML. The release gate requires evidence for isolation, revocation, credential protection, network controls, and plugin limits. [Plugin platform](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/plugin-platform.md) · [Plugin security gate](https://github.com/MLX-Pilot/MLX-Pilot/pull/68) · [Offline plugin presentation](https://github.com/MLX-Pilot/MLX-Pilot/tree/main/docs/apresentacao-plugins).
- **Local inference and hardware simulator.** Ollama gained version checks and managed updates. The simulator expanded from PC and discrete GPU configurations to Macs with unified memory and chip-specific memory bandwidth. It estimates model fit and performance. [Ollama compatibility](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/local-runtime-doctor.md) · [PC simulator](https://github.com/MLX-Pilot/MLX-Pilot/pull/42) · [Mac simulator](https://github.com/MLX-Pilot/MLX-Pilot/pull/69).
- **Visual identity and demonstrations.** The desktop adopted the Orbital identity with locally bundled fonts and assets. The technical presentation on plugins runs offline, with asset checks in CI. [Visual identity](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/brand-identity.md) · [Presentation checks](https://github.com/MLX-Pilot/MLX-Pilot/pull/66).

## Published releases

| Version | Publication date in Brasília | Changes |
| --- | --- | --- |
| [0.1.0](https://github.com/MLX-Pilot/MLX-Pilot/releases/tag/v0.1.0) | November 22, 2026 | First distribution with the desktop agent, local inference, channel dashboard, Reading Notes, and Presentation Studio. |
| [0.1.1](https://github.com/MLX-Pilot/MLX-Pilot/releases/tag/v0.1.1) | November 22, 2026 | Resumable downloads, reuse of verified installations, progress and retries in the interface, and a readiness check for the selected provider. It also fixes provider fallback on Windows and recovers from a crash in the managed Ollama AMX backend on Linux x64. The release was built from `52f55c5`. The runtime changes were merged into `main` in [PR #73](https://github.com/MLX-Pilot/MLX-Pilot/pull/73). |

Both versions ship installers for macOS on Apple Silicon, Windows x64, and Debian/Ubuntu on AMD64 and ARM64, with SHA-256 checksums. The macOS and Windows packages were distributed unsigned. The 0.1.1 test archive includes recordings and reports for all four targets.

## Validation results

The end-of-semester revision passed 502 Rust tests, 51 interface tests, and eight release gate blocks on macOS and Ubuntu. The short load test returned **510 HTTP 200 responses in each environment**, with no timeouts and up to **50 concurrent operations**. It exercised `/agent/run`, `/agent/message/send`, and `/agent/channels/probe`. Channel validation covered 19 local transports and one controlled WhatsApp session that produced a pairing QR code. [Gate report](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/release-gate-report.md) · [Ubuntu run](https://github.com/MLX-Pilot/MLX-Pilot/actions/runs/45009094679) · [Recordings and exports](https://github.com/MLX-Pilot/MLX-Pilot/tree/main/docs/release-gate/evidence/2026-11-22).

The final 0.1.1 revision passed 527 local Rust tests and eight release gate blocks. The team verified installation, a live model response, and reopening on macOS Apple Silicon, Windows x64, and Ubuntu AMD64 and ARM64. The Windows and Linux runners had no dedicated GPU. Testers with NVIDIA GPUs still need to validate those systems directly. [Revision CI](https://github.com/MLX-Pilot/MLX-Pilot/actions/runs/45088749741) · [Runtime validation](https://github.com/MLX-Pilot/MLX-Pilot/actions/runs/45088742686).

## December integrations

- **Apple Silicon detection.** The app now identifies the physical Mac chip and uses the same memory bandwidth estimates as the simulator. Validation on a Mac mini M4 with 24 GiB covered ARM64 and the detection path under Rosetta. [PR #71 and evidence](https://github.com/MLX-Pilot/MLX-Pilot/pull/71).
- **Offline HTML capstone presentation and bilingual guides.** The app repository now includes 18 slides, presenter notes, 13 captioned videos, supporting examples, and guides in English and Brazilian Portuguese. The original files submitted to the panel are also available here. [PR #74](https://github.com/MLX-Pilot/MLX-Pilot/pull/74) · [Final PDF](../Apresentacao_TCC/MLX-Pilot-TCC-final.pdf) · [Final PowerPoint](../Apresentacao_TCC/MLX-Pilot-TCC-final.pptx).
- **Desktop language.** English is the default. The language picker switches the interface between English and Brazilian Portuguese and remembers the choice. [PR #78](https://github.com/MLX-Pilot/MLX-Pilot/pull/78).
- **Generated files.** Git now ignores local statistics and Python bytecode. [PR #76](https://github.com/MLX-Pilot/MLX-Pilot/pull/76).
- **Reading Notes.** The notebook revision adds an editorial cover, numbered references in catalog order, and a reading plan with notes. Longer titles or author lists get their own page, and the notebook remains editable in the Studio. The plugin interface and new notebooks support English and Brazilian Portuguese. [PR #75](https://github.com/MLX-Pilot/MLX-Pilot/pull/75) · [Reading Notes guide](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/plugins/reading-notes/README.md).
- **Presentation Studio and Template Gallery.** The Studio now includes a side-by-side comparison layout and a 1280 × 720 HTML export stage that scales to the available space. The bilingual gallery lets users preview a template, select a local model, and open the generated deck as an editable Studio project. [PR #77](https://github.com/MLX-Pilot/MLX-Pilot/pull/77).

## Agent demonstration in the capstone

On December 6, the GPT-6.2 Sol prototype demo showed model selection and a read-only tool call that identified the presentation files. The team recorded the demo on a local development build. [Presentation with the demo](../Apresentacao_TCC/MLX-Pilot-TCC-final.pptx).

## OpenSSF criticality measurement on December 8

| Repository | OpenSSF v2.0.4 CLI | Recalculated score |
| --- | ---: | ---: |
| MLX-Pilot | 0.23780 | 0.28344 |
| MLX-Pilot-Docs | 0.18338 | 0.20904 |

The CLI reported zero for three issue and pull request metrics because the GitHub API had switched to cursor pagination. The recalculation uses the same default formula with paginated counts for the last 90 days. [Pagination bug](https://github.com/ossf/criticality_score/issues/840) · [Formula configuration](https://github.com/ossf/criticality_score/blob/v2.0.4/config/scorer/original_pike.yml).

In an illustrative scenario, MLX-Pilot reached 0.40615 at 21 months of age. The model assumes a recent update, 20 contributors, one affiliation in GitHub profiles, 10 commit mentions, seven commits per week, and six releases in a year. For the 90-day window, it assumes 80 updated issues and pull requests, 70 of those items closed, and 40 comments.
