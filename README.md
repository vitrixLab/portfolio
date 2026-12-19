# SooJi Dano — Cloud Architect Portfolio

[Live portfolio](https://soojidano.vercel.app) · [Email](mailto:soojidano@gmail.com)

> This repository contains the portfolio website and its supporting documentation. The portfolio presents cloud architecture, software engineering, SaaS integration, and AI systems work.

## Overview

The site is a professional portfolio for prospective clients, employers, and collaborators. It brings together:

- Professional profile, experience, and technical capabilities.
- Selected projects and case studies.
- Open-source contributions with links to their primary records.
- Contact information and consulting availability.

## Live site and deployment

- **Production:** [soojidano.vercel.app](https://soojidano.vercel.app)
- **Hosting:** Vercel
- **Application:** React / Next.js (confirm against the current project configuration before changing deployment settings).

For deployment issues, check the Vercel build logs and project configuration first. Add environment variables only when the application actually requires them; never commit secrets.

## Quality and maintenance

Use this checklist as the single source of portfolio quality recommendations. Avoid maintaining separate summaries of the same findings.

| Area | Maintenance standard |
|---|---|
| Content | Keep project descriptions, experience metrics, availability, and status labels accurate and evidence-based. Maintain one primary contact call-to-action. |
| Navigation and structure | Keep section order predictable and provide working anchor navigation. Use one clear page-level heading and a logical heading hierarchy. |
| Accessibility | Use semantic HTML, meaningful image alternatives, accessible names for icon-only controls, visible keyboard focus, and verified WCAG 2.1 AA contrast. |
| Responsive layout | Test narrow mobile, tablet, and desktop widths. Prevent horizontal overflow and keep interactive targets comfortably usable. |
| Visual consistency | Apply a consistent type scale, spacing system, color palette, and icon style. Use accent colors purposefully rather than decoratively. |
| Performance | Optimize images, defer off-screen media where appropriate, minimize unnecessary assets, and use Lighthouse to identify measurable issues. |

Recommendations in this table are maintenance guidance, not claims that every item has already been implemented or independently tested. Validate the live site before reporting a pass or publishing audit scores.

## Open-source contributions

The records below distinguish merged changes, approved reviews, submitted proposals, and issue-level contributions. Links point to the relevant upstream project or contribution record.

### Kubernetes

**Cloud Provider AWS — release-1.31 backport compatibility work**

- Related backport: [kubernetes/cloud-provider-aws PR #1318](https://github.com/kubernetes/cloud-provider-aws/pull/1318) — merged January 21, 2026.
- My contribution: documented compatibility and conflict-resolution work for the backport, including updating e2e helper calls to pass `context.Context` (using `context.TODO()` where appropriate) and resolving a duplicate `loadBalancerCreateTimeout` declaration while preserving existing test behavior.
- Technical record: [Issue #1327](https://github.com/kubernetes/cloud-provider-aws/issues/1327).

**Attribution:** PR #1318 was opened by another contributor. My contribution was the documented compatibility/conflict-resolution work associated with that backport; I do not claim authorship of the full PR or the original upstream changes.

### Microsoft AIOpsLab

**Merged implementation**

- [PR #9 — Update c-ares download URL](https://github.com/microsoft/AIOpsLab/pull/9): updated the Social Network Dockerfile to use the official GitHub release URL. Merged January 23, 2025.
- [Merge commit](https://github.com/microsoft/AIOpsLab/commit/971daac7fd33431ad6c30e2ec3b05066441cc398).

**Approved code reviews**

- [PR #84](https://github.com/microsoft/AIOpsLab/pull/84): response-parser validation, single-code-block enforcement, AST-based argument parsing, and shell-command quoting. Approved January 10, 2026.
- [PR #69](https://github.com/microsoft/AIOpsLab/pull/69): Docker client initialization, connectivity checks, and Docker-context fallback behavior. Approved January 10, 2026.

**Submitted infrastructure proposals — not merged**

- [PR #132 — Basic Infrastructure Requirements](https://github.com/microsoft/AIOpsLab/pull/132): proposed reproducible Kubernetes cluster setup, node requirements, namespace isolation, logging, and cleanup.
- [PR #133 — Hotel Reservation App Deployment](https://github.com/microsoft/AIOpsLab/pull/133): proposed deployment checkpoints for declarative manifests, idempotency, rollout verification, readiness, metadata capture, and failure handling.

Both proposals were closed without being merged; they are listed as proposals, not accepted project deliverables.

**Research, CI, and engineering-governance contributions**

- [Issue #19 — Add a CI Pipeline](https://github.com/microsoft/AIOpsLab/issues/19): contributed a lightweight sanity-check proposal and checkpoint-oriented CI mapping. This included Kubernetes v1.35 release-process shadowing, not formal Kubernetes Release Team membership.
- [Issue #109 — Mitigation evaluation](https://github.com/microsoft/AIOpsLab/issues/109): assessed a proposal to provide localization context to mitigation agents, emphasizing task isolation and evaluation validity.
- [Issue #130 — AI Safe Engineering Research](https://github.com/microsoft/AIOpsLab/issues/130): authored reference-compliance guidance covering authoritative citations, version and commit provenance, maintainer attribution, integration status, and normative versus informative scope.
- [Issue #131 — Sanity Check Integration Map](https://github.com/microsoft/AIOpsLab/issues/131): authored a CI-to-sanity-check mapping for checkpoints, compliance metrics, failure handling, audit documentation, and ownership.

**Status:** These records include issue discussions and proposals; they do not imply that unmerged proposals were adopted by Microsoft AIOpsLab.

### Bitcoin Improvement Proposals (BIPs)

**BIP-360 — tree hashing and script-validation clarification**

- [Upstream PR #2413](https://github.com/bitcoin/bips/pull/2413) — merged December 18, 2026.
- [My review comment](https://github.com/bitcoin/bips/pull/2413#discussion_r4956140191): identified that the blanket statement that other version 2 witness programs remain anyone-can-spend needed qualification. A false-valued witness program is still subject to BIP 141's failure rule; describing it as unconditionally anyone-can-spend could mislead implementers about consensus-invalid outputs.
- The upstream revision adopted clarifying language that leaves other version 2 witness programs subject to existing BIP 141 rules, without adding P2MR spending conditions to them.
- [Fork mirror PR #7](https://github.com/Peper-Cruz/bips/pull/7): tracks the upstream change in Peper-Cruz/bips; open and not merged into the upstream repository.

**Attribution:** PR #2413 was authored by another contributor. My contribution was the documented technical review finding on the upstream PR and its corresponding downstream mirror work; I do not claim authorship of the full PR or the original BIP-360 changes.

**BIP 445 — FROST signing protocol for BIP340 signatures**

- [Review record](https://github.com/bitcoin/bips/pull/2070): submitted a formal `COMMENTED` review on January 19, 2026; the pull request was merged on December 7, 2026.
- Review topics included optional-message representation (absent versus present-but-empty), nonce handling, cryptographic domain separation, adaptive-security parameters, participant roles, signing-context validation, and interoperability boundaries.

A merged BIP pull request does not by itself mean the proposal has been activated or adopted as a Bitcoin consensus rule.

**BIP-158 — test-vector generator reliability review**

- [Upstream PR #2421](https://github.com/bitcoin/bips/pull/2421) · [Fork mirror PR #1](https://github.com/Peper-Cruz/bips/pull/1).
- Reviewed first-time output-file permissions, failure atomicity, temporary-file staging, rename behavior, and regression coverage.
- The review identified that a staged file created with `CreateTemp` could retain restrictive `0600` permissions after rename. The upstream author later described using a private temporary directory and `os.Create` for new output files, preserving existing-file permissions, and adding regression coverage.
- Review activity was submitted as `COMMENTED` on December 15, 2026, through the fork mirror.

**Status and attribution:** The review was submitted on the fork mirror; it is not an upstream approval or merged contribution. The upstream PR's status should be checked directly before making a current-status claim.

## License and attribution

The repository's software license is defined in [LICENSE](LICENSE). Portfolio branding, personal identity, and third-party names or marks remain the property of their respective owners. Open-source contribution descriptions are attributed to their linked project records.
