# Changelog

Versions 1.0 to 1.2 were all released on 27 November 2026: 1.1 and 1.2 are same-day revisions made after early reviews.

## 1.2 (27 November 2026)

- Added real incidents for risk 5 (Vanna.AI, CVE-2024-5565), risk 6 (Slack AI), risk 8 (LLMjacking) and risk 10 (ServiceNow Now Assist).
- Added a fill-in-the-blank security questionnaire answer sheet and a starter test suite.
- Added secret scanning in git and CI, and checks for prompts or tool schemas leaking in client logs and error payloads.
- Added injection through tool results and voice transcripts.
- Added clearing agent memory when a user's access is revoked.
- Added container images, config drift and webhooks to the supply chain section.
- Fixed the breach-notification sub-points so they render as a list.
- Noted why risk 10 has only Agentic Top 10 IDs.

## 1.1 (27 November 2026)

- Added risk 10, multi-agent systems (ASI07, ASI08, ASI10).
- Added multimodal prompt injection, the confused-deputy problem and user-delegated credentials.
- Added runtime protection, monitoring and alerting, and vendor and contract risk.
- Added breach-notification timelines and insurance.
- Added US law (California ADMT rules, Colorado SB 26-189, Texas TRAIGA, Executive Order 14365, COPPA, copyright) and GDPR.
- Added a risk map with owners, a feature-type map, and priority and effort for every checklist item.
- Clarified that risk 7 has no single OWASP entry, and disclosed that its example is SichGate's own research.
- Made the pickle advice more precise, linked the original package-hallucination paper, and dated EchoLeak's disclosure to June 2025.
- Sources are now titled links.

## 1.0 (27 November 2026)

- First release.
