# Contributing to OpenLaw India

OpenLaw India welcomes proposals for new Indian laws and amendments from the public. Anyone can participate, regardless of qualifications or institutional affiliation.

## Legislative proposals as pull requests

1. Fork this repository and create a separate branch from `main` for each proposal, such as `proposal/india/software-security-and-user-protection-bill`.
2. Add one Markdown draft under `proposals/india/<slug>.md` on that branch only. Include the title, **Status: Citizen draft — not enacted law**, jurisdiction, problem, evidence, proposed clauses, impact, safeguards, implementation and primary sources. Disclose material AI assistance. Do not modify authoritative law files while proposing a law.
3. Open a pull request against `main` with title `[Public Law Proposal] India: <title>`; maintainers may apply the `public-law-proposal` label.
4. Discuss, review and revise the same pull request. Anyone may suggest improvements, question evidence and review draft text. Record the outcome of any public consultation and parliamentary submission in the PR.
5. Keep the legislative pull request **unmerged until the law is officially enacted**. Community support, parliamentary introduction, committee review, approval by one House or a draft published for consultation is not enactment. If rejected or abandoned, close without merging; if delayed, leave it open.
6. After official enactment, replace the draft with the exact officially published text in the appropriate archival location, link the official Act/Gazette and verify enactment and commencement dates separately. Remove the unpassed draft from the merge diff. Do not represent legislation as in force before its actual commencement. Obtain review of source, timing and corpus compatibility before merging.
7. Keep citizen drafts out of all legal-source manifests, dated law histories, legal search and official corpus files. Proposals never change the law as represented on `main`.

## Review and labels

Suggested labels: `public-law-proposal`, `under-review`, `submitted-to-government`, `introduced-in-parliament`, `enacted`, `closed-not-enacted`. Labels reflect verifiable status only; attach official evidence before advancing legislative status.

Moderation: no personal data, confidential material, unpatched vulnerability details, harassment, or unsupported allegations. Verify sources, identify legal issues and trade-offs, and contribute only material you are entitled to share. Good-faith review is encouraged.

## Existing law and documentation

`main` is a reference archive of enacted law, plus repository documentation. Ordinary documentation and verified corrections to existing legal records can be handled separately from legislative proposal PRs. Corrections must be supported by official sources and preserve the upstream history. See [upstream contribution guidance](https://github.com/lexifina/global-law/blob/main/CONTRIBUTING.md). This project is independent of Parliament, and GitHub actions do not enact laws.
