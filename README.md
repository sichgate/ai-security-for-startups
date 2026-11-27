# AI Security for Early-Stage Startups

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
![Version](https://img.shields.io/badge/version-1.2-blue)
![OWASP LLM Top 10 2026](https://img.shields.io/badge/OWASP-LLM%20Top%2010%202026-orange)
![OWASP Agentic Top 10](https://img.shields.io/badge/OWASP-Agentic%20Top%2010-orange)

A free, practical playbook for startups shipping LLM features, agents and fine-tuned models.

**[Read it online](https://sichgate.com/guides/ai-security-for-startups)** · **[Download the PDF](ai-security-for-startups.pdf)** · **[Read the source](guide.md)**

Most AI security guidance is written for large companies with security teams. This one is for a founder or an engineer at a small company who ships a chatbot, a copilot, a RAG search, an agent or a fine-tuned model, and has no security person.

## Start here

| If you have | Read |
|---|---|
| 10 minutes | [Do these ten things this week](guide.md#do-these-ten-things-this-week) and [the risk map](guide.md#the-risk-map-at-a-glance) |
| A specific feature to secure | [Start from your feature](guide.md#start-from-your-feature) |
| A security questionnaire from a buyer | [Security questionnaire answers](guide.md#security-questionnaire-answers-fill-in-the-blanks) and [Checklists by stage](guide.md#checklists-by-stage) |
| A model change coming up | [Risk 7: model changes that break safety](guide.md#7-model-changes-that-break-safety) and [the starter test suite](guide.md#how-to-test-your-ai-features) |
| An incident right now | [When something goes wrong](guide.md#when-something-goes-wrong) |

## What's inside

- **Ten things to do this week,** each with a rough effort.
- **A one-page risk map** (risk, OWASP ID, first fix, owner) and a **by-feature map** for chatbots, copilots, RAG, agents, multi-agent systems and fine-tuned models.
- **Why AI changes your threat model.** Three things that are genuinely new.
- **The ten risks that matter most,** each with a real incident or failure mode and concrete fixes:

  | # | Risk | OWASP IDs |
  |---|---|---|
  | 1 | Prompt injection, including images, audio and documents | LLM01, ASI01 |
  | 2 | Sensitive data leaks | LLM02, LLM08 |
  | 3 | Agents with too much power, including the confused deputy | LLM03, ASI02, ASI03 |
  | 4 | Supply chain: models, packages and MCP servers | LLM04, ASI04 |
  | 5 | Unsafe handling of model output | LLM10, ASI05 |
  | 6 | RAG, vector stores and agent memory | LLM09, ASI06 |
  | 7 | Model changes that break safety | No single entry; related to LLM05 |
  | 8 | Runaway cost and abuse | LLM06 |
  | 9 | Wrong answers that become your liability | LLM07, ASI09 |
  | 10 | Multi-agent systems | ASI07, ASI08, ASI10 |

- **Running AI in production:** runtime guardrails, monitoring and alerting, vendor and contract risk.
- **Checklists by stage** with priority and effort: prototype, paying customers, enterprise sales, regulated industries.
- **How to test** your AI features, with a starter test suite, and **what to do when something goes wrong,** including breach-notification deadlines.
- **Regulation and frameworks in plain English:** US law (California ADMT rules, Colorado, Texas, the federal executive order, COPPA, copyright), GDPR, EU AI Act dates after the Digital Omnibus, NIST AI RMF and AI 600-1, OWASP, MITRE ATLAS, ISO/IEC 42001.
- **Templates:** a one-page AI feature threat model, fill-in-the-blank security questionnaire answers, and an AI use policy for your team.

LLM IDs refer to the **OWASP Top 10 for LLM Applications 2026** (`LLM01:2026` to `LLM10:2026`); ASI IDs refer to the **OWASP Top 10 for Agentic Applications 2026**. Reuse them in your own docs and security questionnaires.

## What's in this repo

| File | What it is |
|---|---|
| [`guide.md`](guide.md) | The guide. This is the single source for the web page and the PDF. |
| [`ai-security-for-startups.pdf`](ai-security-for-startups.pdf) | The printable PDF of the current version. |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed in each version. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to suggest a correction or a new section. |
| [`CITATION.cff`](CITATION.cff) | How to cite the guide (GitHub shows a "Cite this repository" button). |
| [`LICENSE.md`](LICENSE.md) | CC BY 4.0. |

## Keeping it accurate

Laws, frameworks and models change fast. Every date, figure and incident in the guide links to a public source in the Sources section, and was checked against it on the date shown in the guide. If something is out of date, [open a correction issue](../../issues/new?template=correction.md).

## Contributing

Corrections, newer incidents, missing risks and clearer wording are all welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

The one rule: **every factual claim needs a public source.**

## License and credit

[CC BY 4.0](LICENSE.md). You can copy, adapt, translate and share this guide for any purpose, including commercially, as long as you credit SichGate, link to the license and say if you changed it.

Suggested credit:

> *AI Security for Early-Stage Startups* by SichGate (https://sichgate.com), licensed under CC BY 4.0.

## About

Written and maintained by Polina Moshenets at [SichGate](https://sichgate.com), which tests AI models and agents for security and safety failures, including how they change after fine-tuning and quantization.

This guide is not legal advice. Current version: **1.2** (November 2026).
