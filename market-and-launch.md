# Model Ledger: market case and launch gates

**Status:** concept and local prototype, 28 November 2026  
**Working name only:** trademark and domain clearance remain open.

## Decision

Build a focused AI product trust-record and buyer-response workflow for small teams that sell AI-enabled software to larger organizations. Keep model/provider facts, data flows, permissions, oversight, testing and evidence references with an owner and review date; use those records to assemble source-linked response drafts and a short customer brief.

The initial wedge is the supplier side of AI-specific buyer diligence. Standard security-questionnaire automation is already crowded, including bundled platforms, self-serve tools and open-source projects. AI inventory and governance are also established product areas, so the product should not compete as another broad registry or generic auto-answer box. The product hypothesis is narrower: fast-changing facts about a vendor's AI feature (model route, data use, agent permissions, human review, evaluation and provider terms) should be assembled into a current, evidence-linked response pack that can be reused when buyers ask.

This is a hypothesis, not proof of a market gap. Public research confirms that buyers are asking such questions, but does not establish how often target companies face them, how painful the work is or what they will pay. The prototype deliberately does not claim compliance, assurance or “AI accuracy.”

## Evidence and competition

- The Federal Reserve Banks' 2026 Small Business Credit Survey reports that 46% of surveyed employer firms currently used AI and a further 15% planned to adopt it. Among current AI users, reported top challenges were accuracy (46%) and finding/adapting tools to business needs (43%); 28% cited data-security and privacy concerns. The report notes its convenience-sample methodology and that AI questions were an optional module. [Federal Reserve Banks, 2026 Report on Employer Firms](https://www.fedsmallbusiness.org/survey/2026-report-on-employer-firms)
- Vanta publicly offers AI-powered questionnaire automation, while its plans page places a 25-question allowance in one plan and 144 in another. This validates an established buying category and also demonstrates how easily a generic feature is bundled. [Vanta pricing](https://www.vanta.com/pricing) · [Vanta questionnaire automation](https://www.vanta.com/products/questionnaire-automation)
- Broader AI-system inventory and governance are already served by major platforms: Drata describes an AI registry with agents, models, ownership and evidence; OneTrust describes a central inventory covering models, datasets, agents and vendors. A new entrant should not build another generic AI asset register. [Drata AI Governance](https://aws.amazon.com/marketplace/pp/prodview-t7jsccoe4ciz2) · [OneTrust Data & AI Governance](https://explore.onetrust.com/rs/113-ZYD-389/images/OneTrust-Consent-Management-Platform-%28CMP%29.pdf?version=0)
- A generative-AI vendor questionnaire published by the ACLU asks for model and data documentation, which supports the existence of a real buyer workflow around AI-specific information. [ACLU Generative AI Vendor Questionnaire](https://assets.aclu.org/live/uploads/2025/06/ACLU-Vendor-Generative-AI-General-Questionnaire-Public-Facing-Copy.pdf)
- Australia's national cyber-security agency's 2026 AI-in-cyber-defence guidance emphasizes measurable security outcomes and evidence from operational use, rather than unsupported product claims. This points to a need for traceable evidence; it does not prove willingness to buy this product. [Australian Cyber Security Centre guidance](https://www.cyber.gov.au/sites/default/files/2026-10/Opportunities%20for%20AI%20in%20cyber%20defence%20%28August%202026%29.pdf)
- Generic questionnaire automation is crowded: Vanta and Conveyor provide it within trust/compliance platforms; Knowally markets a self-serve product for smaller B2B SaaS firms; open-source TrustReply already covers broad questionnaire answering. [Conveyor documentation](https://docs.conveyor.com/docs/welcome-to-conveyor) · [Knowally](https://knowally.com/) · [TrustReply open-source project](https://github.com/kutcode/trustreply)
- Newer tools and guidance increasingly call out agent permissions, model providers, training, evidence and human review. That is a useful signal for product scope, but competitor landing pages and industry articles are not independent demand evidence. [Reco AI vendor questionnaire guide](https://www.reco.ai/ciso-hub/ai-vendor-security-questionnaire) · [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## First buyer and value proposition

**First segment to test:** AI-enabled B2B software vendors (roughly 10–200 staff) that have received AI-specific questions from an enterprise buyer in the last six months, do not already have a mature trust-response process, and find enterprise governance suites too broad or costly. Likely owners are founders, product/security leads or sales engineering. This segment remains a hypothesis.

**Promise to validate:** “Keep current, source-linked facts about your AI product in one place, then prepare a buyer-ready first draft without searching old questionnaires.”

The product should stay supplier-side and product-specific: it organizes one vendor's own AI feature facts and evidence, then exports an approved response pack. Do not extend the MVP into employee shadow-AI discovery, runtime monitoring, regulatory classification or a buyer's third-party-risk program; those move into established governance suites. The customer value must be measured in time from review arrival to approved response, evidence coverage, and unsupported or stale claims caught. A draft being generated is not enough.

## Product boundaries for the prototype

- A per-system record for purpose, provider/model, input data, training use, retention, permissions, actions, human oversight, logging, incident handling and evaluation.
- Evidence references with title, type, system, review date and a short statement about what the reference supports. The app does not ingest sensitive documents.
- Local, rule-based matching from buyer questions to recorded facts. Every output is a draft and every question remains subject to human approval.
- Editable CSV export, printable brief and a portable JSON backup. The data stays in the user's browser.
- Explicit “not recorded” states; no inferred “yes” answers, compliance scores or badges.

## Commercial hypothesis and route to $1M/month

The $1M/month objective requires a business with substantial scale; it is not a forecast. A first pricing experiment should test a self-serve team plan around **$299–$799/month**, with a higher-priced multi-product/enterprise plan only after team workflow, review history, access controls and integrations exist. At $499/month, $1M MRR would require about 2,005 active accounts before discounts, churn, fees, support and taxes. At $1,999/month it would require about 501 accounts. These are arithmetic scenarios, not evidence that either price or customer count is attainable.

Likely expansion paths, if the first workflow proves valuable:

1. Sell an AI product dossier and evidence-refresh workflow to the initial B2B software segment.
2. Add team approvals, version history, stale-evidence alerts and integrations to source systems customers already maintain.
3. Offer a partner workspace for security consultants/MSPs to manage multiple client dossiers.
4. Add buyer-side review/benchmark workflows only if supplier-side adoption creates a useful evidence network and customers explicitly ask for it.

Avoid expanding into legal determinations, certifications, autonomous customer answers or generalized GRC until independent expertise and controls are in place.

## Validation and release gates

1. **Problem gate:** conduct 15 structured conversations with AI-enabled B2B suppliers that received a buyer security/AI review in the last six months. Capture frequency, time, existing workarounds, actual decision maker and what evidence was hard to find. Do not ask leading “would you buy?” questions.
2. **Prototype gate:** process 5 real, permissioned sample questionnaires with customers. Compare time-to-approved-answer, evidence coverage, missing-fact catches and correction rate against each team's current method.
3. **Payment gate:** offer a paid, time-limited pilot at two price points. Require a real payment or signed purchase order; email signups and compliments are not validation.
4. **Safety gate:** before accepting customer documents, add authentication, tenant isolation, encryption, deletion/export controls, audit history, scoped employee access, documented subprocessors and independent security review. The local prototype is not suitable for confidential production material.
5. **Launch gate:** clear the product name, publish truthful terms/privacy/security pages, establish a support and incident process, configure billing/tax/refunds, and secure a public host and repository under an authorized account.

## Constraints and next actions

The public source repository now contains the static prototype and a GitHub Pages deployment workflow. The code is available for inspection and experimentation, but the hosted preview, production service, registered company, payment account, domain and customer outreach are not yet in place. No customer data or credentials have been supplied.

Next, activate GitHub Pages and confirm the deployed preview. Then validate the problem with customer conversations and a paid pilot before adding hosted accounts, customer-document handling or billing. The /month goal remains unproven and depends on repeatable demand, retention and a scalable acquisition channel.
