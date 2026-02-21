# The App Humanity Needs: Five Proposals

*Research compiled February 2026. Sources from WHO, WEF, OECD, AARP, Lancet, PNAS, and others.*

---

## Evaluation Framework

| Criterion | What it measures |
|---|---|
| **Impact** | Scale of human benefit if the app reaches meaningful adoption |
| **Build Cost** | Feasibility of an open-source team achieving a useful MVP (10 = cheap/easy) |
| **Social Feasibility** | Will people actually use and accept it? Cultural/behavior barriers? |
| **Political Feasibility** | Will governments, institutions, or platforms block or resist it? |
| **Income Potential** | Can it generate modest, sustainable revenue? |

---

## Proposal 1: The Epistemic Commons
*An open-source misinformation immune system*

**What it is:** A browser extension + open API that adds a transparent "context layer" to web content. It does not censor or block — it displays source credibility ratings, claim verification status, scientific consensus indicators, alternative perspectives, and funding disclosures. Community-governed, federated, no single point of editorial control.

**The gap it fills:** In January 2025, Meta dropped third-party fact-checkers. Platform algorithms continue to maximize engagement over accuracy. A gunman attacked the CDC in 2025 after vaccine disinformation. Misinformation now drives measurable spikes in hate crimes, vaccine hesitancy, and political violence. No privacy-respecting, non-corporate, non-censoring alternative exists.

**Income:** API licensing to news organizations, journalism schools, and libraries. Grant funding from press freedom and democracy foundations is substantial and politically sustainable.

| Impact | Build Cost | Social Feasibility | Political Feasibility | Income |
|---|---|---|---|---|
| 9/10 | 5/10 | 6/10 | 5/10 | 6/10 |

**Risks:** The hardest proposal technically (NLP, live claim databases, moderation at scale). Politically charged — any "fact-checking" will be accused of bias. The community governance model is essential to survive this attack but is hard to maintain.

---

## Proposal 2: Pulse
*A peer-support and mental health coordination platform*

**What it is:** A federated, privacy-first platform for anonymous peer support groups, evidence-based self-guided programs (CBT, DBT workbooks), and warm-handoff escalation to professional care. Think of it as the open-source infrastructure layer that NGOs, universities, and community health centers can run themselves.

**The gap it fills:** Over 1 billion people live with a mental health condition. 91% of people with depression worldwide cannot access care. The alternatives are either corporate (privacy concerns) or AI-only (clinical risk without oversight). A federated model lets local operators maintain appropriate clinical accountability.

**Income:** Premium hosting for institutions (universities, employers, health systems), clinical API for professional escalation. Many mental health-focused foundations actively fund this gap.

| Impact | Build Cost | Social Feasibility | Political Feasibility | Income |
|---|---|---|---|---|
| 8/10 | 6/10 | 8/10 | 9/10 | 7/10 |

**Risks:** Requires careful safety design (crisis detection, suicide protocols). Moderation burden is high. Trust is everything — one breach or incident can destroy it. Works best as infrastructure for existing organizations, not a consumer app.

---

## Proposal 3: Frontline Health ⭐ Recommended
*Digital clinical decision support for community health workers in low-resource settings*

**What it is:** An offline-first mobile app (with SMS fallback) for community health workers in low- and middle-income countries. It provides: symptom-guided clinical decision trees, patient record tracking, automated referral protocols, training modules with multimedia support, and supply chain alerts. Fully open source, localized to local languages, designed for low-literacy use.

**The gap it fills:** 1.8 billion people lack adequate healthcare access. Community health workers are the last mile — they exist in massive numbers but operate with paper forms, no diagnostic support, and no feedback loops. Existing tools are fragmented, proprietary, or internet-dependent. WHO explicitly identifies this gap as a priority.

**Income:** WHO and USAID grant funding is deep here. Government contracts in Ghana, Rwanda, India, and similar nations actively procure this. Hosted-SaaS model for NGOs.

| Impact | Build Cost | Social Feasibility | Political Feasibility | Income |
|---|---|---|---|---|
| 9/10 | 6/10 | 9/10 | 10/10 | 7/10 |

**Risks:** Offline-first architecture is genuinely hard. Localization into dozens of languages is expensive. Success depends on training and deployment partnerships — technology alone is not enough. But projects like OpenMRS have proven this model works.

---

## Proposal 4: Assembly
*Open-source deliberative democracy infrastructure*

**What it is:** A platform for running structured citizens' assemblies, participatory budgeting, and policy deliberation — from town halls to national level. Features include: randomly-stratified participant selection, structured moderation workflows, evidence submission and rating, consensus visualization, and exportable policy documents with audit trails. Open source so any government or community can self-host.

**The gap it fills:** Civic tech consistently creates "legitimacy-efficiency gaps" — citizens engage but nothing changes. Deliberative democracy (citizens' assemblies) has a strong evidence base: Ireland's abortion referendum, France's climate assembly, Scotland's energy assembly. But the infrastructure to run them doesn't exist as replicable open-source software. Every implementation is built from scratch.

**Income:** Government contract implementations (participatory budgeting is a growing municipal trend globally). Consulting/facilitation services from the maintainer team.

| Impact | Build Cost | Social Feasibility | Political Feasibility | Income |
|---|---|---|---|---|
| 7/10 | 7/10 | 7/10 | 6/10 | 7/10 |

**Risks:** Political will from governments is the binding constraint — the software is the easy part. Entrenched interests often resist genuine participatory power. Works best at local/municipal level first, where political resistance is lower.

---

## Proposal 5: Roots
*A hyper-local, algorithm-free community connection platform*

**What it is:** An ActivityPub-federated (Mastodon-compatible) platform for neighborhood-level social infrastructure. Features: local bulletin boards, skill/resource sharing, mutual aid coordination, in-person event organizing, and community gardens/projects — no engagement algorithms, no ads, no follower counts. Every instance is run by and for its local community.

**The gap it fills:** 4 in 10 Americans over 45 are chronically lonely, and the WHO classifies loneliness as a public health crisis comparable to smoking. Nextdoor is extractive and toxic. Facebook is surveillance capitalism. There is no open-source, locally-governed, algorithm-free neighborhood platform that prioritizes real-world connection over engagement metrics.

**Income:** Lightweight premium tier for instance operators (custom domains, backups, analytics). Lowest cost to build and maintain of the five proposals — significant existing tooling (ActivityPub, Matrix) to build on.

| Impact | Build Cost | Social Feasibility | Political Feasibility | Income |
|---|---|---|---|---|
| 7/10 | 8/10 | 7/10 | 10/10 | 5/10 |

**Risks:** Cold-start problem is severe — a local social platform with no local users has zero value. Needs a grassroots seeding strategy. Income potential is the lowest of the five. Impact depends entirely on adoption density.

---

## Summary Scorecard

| Proposal | Impact | Build Cost | Social | Political | Income | **Total** |
|---|---|---|---|---|---|---|
| 1. Epistemic Commons | 9 | 5 | 6 | 5 | 6 | **31** |
| 2. Pulse | 8 | 6 | 8 | 9 | 7 | **38** |
| **3. Frontline Health** | **9** | **6** | **9** | **10** | **7** | **41** |
| 4. Assembly | 7 | 7 | 7 | 6 | 7 | **34** |
| 5. Roots | 7 | 8 | 7 | 10 | 5 | **37** |

---

## Recommendation

**Frontline Health** scores highest and is the most important. People are dying right now from preventable conditions because the human beings responsible for their care have no diagnostic support, no patient records, and no feedback loop. The technology is achievable. The political support is universal. The funding ecosystems (WHO, Gates Foundation, USAID) are mature. And the counterfactual impact is high — this gap is real and not well-served by existing tools.

**Pulse** is the second recommendation for teams wanting to build for the developed world first, where the adoption dynamics are easier to control and the iteration cycle is faster.

---

## Sources

- [WHO: Over a billion people living with mental health conditions (2025)](https://www.who.int/news/item/02-09-2025-over-a-billion-people-living-with-mental-health-conditions-services-require-urgent-scale-up)
- [WHO: New reports highlighting urgent gaps in mental health (2025)](https://www.who.int/news/item/02-09-2025-who-releases-new-reports-and-estimates-highlighting-urgent-gaps-in-mental-health)
- [WEF: Digital tools to reduce health inequity in LMICs (2025)](https://www.weforum.org/stories/2025/03/digital-tools-reduce-health-inequity-low-middle-income-countries/)
- [OECD: Tackling civic participation challenges with emerging technologies (2025)](https://www.oecd.org/content/dam/oecd/en/publications/reports/2025/04/tackling-civic-participation-challenges-with-emerging-technologies_bbe2a7f5/ec2ca9a2-en.pdf)
- [OECD: AI in civic participation and open government (2025)](https://www.oecd.org/en/publications/2025/06/governing-with-artificial-intelligence_398fa287/full-report/ai-in-civic-participation-and-open-government_51227ce7.html)
- [AARP: Loneliness Among Adults 45-Plus (2025)](https://www.aarp.org/pri/topics/social-leisure/relationships/loneliness-social-connections-2025/)
- [The Lancet: Health in the age of disinformation (2025)](https://www.thelancet.com/journals/lancet/article/PIIS0140-6736(25)00094-7/fulltext)
- [NEJM Catalyst: Combating Misinformation as a Core Function of Public Health](https://catalyst.nejm.org/doi/full/10.1056/CAT.22.0198)
- [PNAS: Behavioral interventions motivate climate action (2025)](https://www.pnas.org/doi/10.1073/pnas.2426768122)
- [Frontiers: Scale-up and sustainability of digital health interventions in LMICs (2025)](https://www.frontiersin.org/journals/digital-health/articles/10.3389/fdgth.2025.1634223/abstract)
- [WEF: 4 imperatives for improving mental health care in 2025](https://www.weforum.org/stories/2025/01/4-imperatives-for-improving-mental-health-care-in-2025/)
- [Global Risks Report 2025 — World Economic Forum](https://www.weforum.org/publications/global-risks-report-2025/in-full/global-risks-2025-a-world-of-growing-divisions-c943fe3ba0/)
- [80,000 Hours: Most pressing world problems](https://80000hours.org/problem-profiles/)
