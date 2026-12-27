---
type: review
title: "Monthly Update 2026-12: Research Packet (refresh and new-source candidates, for adjudication)"
created: 2026-12-27
tags: [monthly-update, freshness, new-sources, adjudication, evidence-tier]
---

# Monthly Update 2026-12: Research Packet

> **STATUS: proposals only.** Nothing here has been applied, and no existing file was edited.
>
> **No candidate below has been read at its primary.** This cloud session could not open any outside page
> (package registries only). Titles, authors, dates and figures come from web-search results, mostly searches
> restricted to the publisher's own domain. Read each primary before admitting it.

## Summary

1. **Most urgent: a cited federal rule appears to have been withdrawn.** OMB M-26-14 (May 22, 2026) reportedly
   rescinds M-21-31 and replaces its 12-month-active plus 18-month-cold retention with six months searchable
   and one year retrievable. The manuscript states the M-21-31 figures as current in three places (§1, R1).
2. **Best evidence gain:** a PVLDB 2025 paper on Flink 2.0 could be the third leg H-STREAM-01 needs to return
   to 17/25, if you rule that it counts (R2).
3. **First peer-reviewed candidate for H-COST-09:** LogCloud, PVLDB 2025. It is about cheap log search on
   object storage, so it supports the hypothesis indirectly (R3).

## 1. Health summary (run 2026-12-27 22:39 UTC)

| Check | Result |
|---|---|
| Overall | WARNING (6 passed, 3 warnings, 0 failed) |
| Counts (`count_reconcile.py`) | 282 blocks, 280 tiered; A=64, B=174, C=42; Level A 22.9%; all 79 surfaces agree |
| Hypotheses | 9 assessed: 1 strongly validated, 2 high, 2 moderate, 4 preliminary |
| Links | 0 confirmed broken. 10 of 10 sampled were unreachable, all refused by the cloud proxy. **Inconclusive: this run says nothing about link health** |
| Freshness | 103 of 277 dated entries flagged; 174 recent |
| Manuscript length | 15,455 words against a 10,000-15,000 target |
| "Missing sections: Abstract, Discussion" | False positive: both exist as all-caps headings (`PUBLICATION-MANUSCRIPT.md` lines 20 and 674) |

- A monthly refresh already ran on 2026-12-06, and Dec 12 and Dec 23 changes followed. This packet covers what is left.
- The health report lists flagged entries only as "Year 2022" and so on, capped at 10. The names used here were
  recovered by applying the script's own date rule to the bibliography.
- The task prompt says Level A is "below the floor". That floor was retired on 2026-08-19 (METHODOLOGY §8.1a),
  so Level A was preferred here but not treated as a quota.

## 2. Proposed refreshes

R1 to R4 are on the outdated list. R5 is not: its Date line reads "updated February 2026", so the check passes it,
but its evidence is from 2024-2025 and it bears on H-IMPL-02.

| # | Existing entry | Proposal | Hypothesis | Proposed tier |
|---|---|---|---|---|
| R1 | CISA - Enhanced Security Monitoring (2023) | Keep as history; add OMB M-26-14 as the current rule | Retention context, H-COST-09 | B |
| R2 | Samza, VLDB 2017 (A) | Keep; add Flink 2.0 disaggregated state | H-STREAM-01 | A |
| R3 | AWS Storage Optimization - Tiered Storage (2024, B) | Keep; add LogCloud | H-COST-09 | A |
| R4 | Yang et al., USENIX Security 2024 (A) | Keep; no replacement found | H-SOC-BASELINE-01 | n/a |
| R5 | SANS AI Survey and SOC Survey (2024-2025, B) | Add the 2026 SANS SOC Survey | H-IMPL-02 | B |

### R1. OMB M-26-14 supersedes M-21-31

- **Citation**: Office of Management and Budget, "M-26-14: Ensuring Effective and Efficient Agency Logging and
  Network Visibility to Defend Against Evolving Cyber Threats," May 22, 2026.
- **URL**: https://www.whitehouse.gov/wp-content/uploads/2026/05/M-26-14-Ensuring-Effective-and-Efficient-Agency-Logging-and-Network-Visibility-to-Defend-Against-Evolving-Cyber-Threats.pdf
- **What it reportedly says**: it rescinds M-21-31 with immediate effect. Logs must be searchable for at least
  six months and retrievable for one year. Agencies must keep sufficient hot and cold storage.
- **Tier**: B. It is government policy, not a standards-body document.
- **Text to correct once the memo is read**:
  - `PUBLICATION-MANUSCRIPT.md` lines 527, 610 and 694 state the 12+18 rule in the present tense. Line 610 calls it
    a floor teams "can plan against". Reference [15] (line 826) and line 1079 also cite it.
  - `APPENDICES.md` lines 64 and 780.
  - `MASTER-BIBLIOGRAPHY.md` line 2004. Line 4502 (Cribl "Finality") also mentions M-21-31, but as customer background.
- **Effect on the argument**: the shorter federal minimum weakens the use of this rule as support for multi-year
  retention. The hot-and-cold storage requirement still supports tiering as a design, but gives no savings figure.

### R2. Flink 2.0 disaggregated state

- **Citation**: Mei, Y., Xia, R., Lan, Z., Hu, K., Huang, L., Carbone, P., Lei, Y., Kalavri, V., Yin, H., & Wang, F.
  (2025). Disaggregated State Management in Apache Flink 2.0. *PVLDB*, 18(12), 4846-4859. doi:10.14778/3750601.3750609
- **URL**: https://www.vldb.org/pvldb/vol18/p4846-mei.pdf (second copy: https://par.nsf.gov/biblio/10659062)
- **Why**: Samza is nine years old and describes local state with a changelog. This paper describes the current
  design, with remote storage as the primary state store.
- **Reported figures, against Flink 1.20**: up to 94% shorter checkpoints, up to 49x faster recovery or rescaling,
  up to 50% cost savings.
- **Limits**: these are best cases. The 49x is for scale-out; job recovery is reported as 16x. The 50% comes from
  one workload (16 compute units down to 8). Without a cache, I/O-heavy queries lost 48% throughput on average.
  Most authors are at Alibaba, and there is no security workload.
- **Score**: a third counted leg takes H-STREAM-01 from 15/25 to 17/25 (`methods/RESCORE-2026-07-13.md`). The same
  question is already open for Fugue, so one ruling can settle both (Q2).

### R3. LogCloud

- **Citation**: Wang, Z., Wei, J., Aiken, A., Zhang, G., Tørring, J. O., Jiang, R., Jiang, C., & Xu, W. (2025).
  LogCloud: Fast Search of Compressed Logs on Object Storage. *PVLDB*, 18(8), 2362-2370. doi:10.14778/3742728.3742733
- **URL**: https://www.vldb.org/pvldb/vol18/p2362-wang.pdf (author copy: https://theory.stanford.edu/~aiken/publications/papers/vldb25.pdf)
- **Why**: H-COST-09 (9/25) has two legs, neither at Level A. This paper is already row 28 (CANDIDATE) in
  `methods/snowball-candidates-2026-11.md`.
- **Reported figures**: under 10% of the storage footprint of OpenSearch UltraWarm on five public log datasets, and
  over 10x lower total cost of ownership for large datasets over a 12-month horizon.
- **Limits**: it compares a new index design with a warm-tier product. It does not measure moving data between
  tiers. The cost figure is the authors' model, and its assumptions were not seen.
- **Fit**: it may belong under H-LOGCOMP-01 as much as H-COST-09 (Q3).

### R4. Yang et al.: keep as is

No second production study of alert base rates was found, so the single-source cap on H-SOC-BASELINE-01 stands.
The nearest peer-reviewed item does not measure a base rate:

- Kersten, L., Beelen, K., Zambon, E., Snijders, C., & Allodi, L. (2025). A Field Study to Uncover and a Tool to
  Support the Alert Investigation Process of Tier-1 Analysts. USEC 2025 (NDSS workshop).
  doi:10.14722/usec.2025.23034. https://www.ndss-symposium.org/ndss-paper/auto-draft-595/
- It reportedly covers five Tier-1 analysts and 400 alert investigations in one commercial SOC. Use it only as
  context on analyst workflow.

### R5. 2026 SANS SOC Survey

- **Citation**: Crowley, C. (2026). *2026 SANS SOC Survey Insights: A Decade of Evolution in Cyber Defense*. SANS
  Institute. Press release dated June 11, 2026.
- **URL**: https://www.sans.org/white-papers/2026-sans-soc-survey-insights-decade-evolution-cyber-defense
- **Reported figures**: 444 qualified practitioner responses plus a parallel survey of 69 security executives. Lack
  of skilled staff is the top operational challenge at 14%. On whether management attends to SOC hiring and
  retention, 59% of leaders say yes against 32% of practitioners.
- **Why it helps**: six figures in the existing entry have been marked unverified since November because the reports
  sit behind registration. Search results show a sponsor-hosted copy of the 2026 report that may be readable:
  https://www.elastic.co/pdf/sans-2026-soc-survey-insights-decade-evolution-cyber-defense.pdf
- **Limits**: it is about SOC staffing in general. It does not compare streaming with batch staffing, so it does
  **not** restore a quantitative leg for H-IMPL-02.

## 3. Proposed new sources

| # | Source | Tier | Recommendation |
|---|---|---|---|
| N1 | CISA Logging Reference Architecture (2026) | B | Add; closest match to this review's subject |
| N2 | Tariq et al., ACM Computing Surveys (2025) | A | Add |
| N3 | TencentCLS, PVLDB (2022) | A | Optional |

### N1. CISA, Logging Reference Architecture

- **Citation**: Cybersecurity and Infrastructure Security Agency. *Logging Reference Architecture (LRA)*. August 2026
  (secondary coverage gives August 20).
- **URL**: https://www.cisa.gov/resources-tools/resources/logging-reference-architecture
- **Two PDFs exist**: one under a `2026-09` path and one under `2026-11`. What changed between them is unknown, so
  check which is current before citing a section number.
- **Why**: it is the guidance that implements M-26-14. It reportedly says a "SIEM First" pattern often becomes costly
  and less flexible as volume and retention grow, and that guidance generally warns against using a SIEM as the
  central store for all logs. It names OCSF in a footnote as one example schema and does not require it.
- **Tier**: B, as government guidance. It is architectural advice and carries no measurement.

### N2. Tariq et al., alert fatigue survey

- **Citation**: Tariq, S., Baruwal Chhetri, M., Nepal, S., & Paris, C. (2025). Alert Fatigue in Security Operations
  Centres: Research Challenges and Opportunities. *ACM Computing Surveys*, 57(9), Article 224, 38 pp.
  doi:10.1145/3723158. Published April 4, 2025.
- **URL**: https://doi.org/10.1145/3723158
- **Why**: a peer-reviewed survey that identifies four causes of alert fatigue. The bibliography already mentions it
  (line 5308) as citing Kokulu et al., but does not catalogue it.
- **Limits**: a literature survey, so it adds context for H-SOC-BASELINE-01 and is not a second production study.

### N3. TencentCLS

- **Citation**: Yu, M., Lin, Z., Sun, J., Zhou, R., Jiang, G., Huang, H., & Zhang, S. (2022). TencentCLS: The Cloud Log
  Service with High Query Performances. *PVLDB*, 15(12), 3472-3482. doi:10.14778/3554821.3554837
- **URL**: https://www.vldb.org/pvldb/vol15/p3472-yu.pdf
- **Why**: production evidence for H-LOGCOMP-01's claim that log-specialized designs beat general ones. It reports over
  a million tenants, the largest producing up to petabytes of logs a day, and 7.5x to 38x query gains from a
  time-series index built on Lucene.
- **Limits**: vendor-authored, no security workload, and it would itself be flagged as outdated. One search result
  indicated that the PVLDB front matter shows different author names, so check the byline.

## 4. Looked at, not recommended

- **Ryft, *The State of Apache Iceberg in the Enterprise* (2026)**, C. Vendor-commissioned, 252 respondents. All of them
  already run Iceberg in production, so it cannot replace the Dremio 29% versus 23% adoption comparison under
  H-ARCH-01. https://www.ryft.io/the-state-of-apache-iceberg
- **NIST SP 800-92 Rev. 1** (log management). Search results still show only the October 2023 draft. Recheck next
  quarter; a final version would be a Level A fit. https://csrc.nist.gov/pubs/sp/800/92/r1/ipd
- **BlobShuffle** (arXiv:2606.03364, Henning, Ertl & Vogel, 2026), B. Claims over 40x lower shuffle cost for Kafka
  Streams using object storage. Relevant to H-IMPL-01, but it is a preprint and does not compare streaming with batch.

No replacement was sought for H-IMPL-01 or H-IMPL-03, which both remain at 5/25.

## 5. Open questions for Jeremy

1. **M-21-31**: once M-26-14 is read, should the manuscript replace the 12+18 figures, or keep them as dated history
   beside the new rule? Recommendation: replace them at lines 527, 610 and 694, and keep one sentence of history.
2. **H-STREAM-01**: does a peer-reviewed paper with no security workload count as the third leg? This decides R2 and
   the ruling already pending on Fugue. The rescore note asks only for a "verified, catalogued production or
   peer-reviewed leg", and Flink 2.0 fits that wording better than Fugue because it reports a production workload.
3. **LogCloud**: H-COST-09, H-LOGCOMP-01, or both? Recommendation: H-LOGCOMP-01 as evidence, H-COST-09 as context.
4. **AA23-193A tier**: `APPENDICES.md` line 780 calls it Level A; the bibliography re-tiered it to B on 2026-08-19.
   Should the appendix follow?
5. **Packet location**: this file is at the repo root as the task instructs, but the July packet now lives in
   `working/intake/`. Move this one after review, and change the task's path?
6. **Scheduled task network**: the task runs in "Default Cloud Environment", which blocks every primary. Your account
   also has an environment named "Full internet access". Pointing the task there should let the next packet arrive
   with primaries read.

## 6. Verification record

| Item | Metadata seen in publisher-domain search results | Primary page read |
|---|---|---|
| M-26-14 | Yes (whitehouse.gov, cisa.gov) | No |
| Flink 2.0 | Yes (vldb.org, par.nsf.gov) | No |
| LogCloud | Yes (vldb.org, stanford.edu) | No |
| Kersten et al. | Yes (ndss-symposium.org) | No |
| SANS 2026 | Yes (sans.org); the 444, 69 and 14% figures came from a wider search that included sponsor-hosted copies | No |
| CISA LRA | Yes (cisa.gov); exact day from secondary coverage only | No |
| Tariq et al. | Yes (dl.acm.org, csiro.au) | No |
| TencentCLS | Yes (vldb.org, dl.acm.org); byline conflict noted | No |
