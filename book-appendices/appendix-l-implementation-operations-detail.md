---
type: essay-draft
title: "Appendix L: Implementation Operations Detail"
created: 2026-06-10
tags: [moar-book, implementation, training, federated-rollout, agent-security]
---

# Appendix L: Implementation Operations Detail

The decision-relevant implementation plan (the stakeholder pitches, the phased roadmap with its go/no-go gates, the migration strategies, and the success metrics) lives in the incremental-modernization material (Chapter 7 of the handbook). This appendix carries the operational depth behind it, the material a team running the implementation needs that a reader still deciding does not. It collects:

- the skills-assessment instrument and training programs behind the hire-versus-train discussion,
- the federated BU-by-BU rollout walkthrough behind the federated-migration discussion,
- the 18-month automation roadmap and the agent security controls, and
- the continuous-improvement cadence.

## L.1 Skills Assessment Instrument & Gap Matrix

The incremental-modernization material (Chapter 7 of the handbook) makes the hire-versus-train call from a gap analysis, and this is the instrument that produces it. A short proficiency survey across the skills the platform needs gives you the baseline:
```
Rate your proficiency (1=No experience, 5=Expert):

SQL: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5
Python: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5
Spark: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5
Iceberg: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5
AWS (S3, Glue, Athena): ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5
Airflow: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5
Grafana: ☐ 1  ☐ 2  ☐ 3  ☐ 4  ☐ 5
```

Scoring those against the level each skill actually requires turns the survey into a gap matrix, and the gap is what tells you which skills to train and which to hire for:

| Skill | Required Level | Team Average | Gap | Mitigation |
|-------|---------------|--------------|-----|------------|
| SQL | 4 (advanced) | 3 (intermediate) | 1 | 2-day workshop |
| Python | 3 (intermediate) | 2 (basic) | 1 | Optional (not critical for analysts) |
| Spark | 4 (advanced) | 1 (none) | **3** | **Hire 1 Spark engineer** |
| Iceberg | 3 (intermediate) | 1 (none) | **2** | **Training + vendor support** |
| AWS | 3 (intermediate) | 2 (basic) | 1 | AWS training, Solutions Architect Associate cert |
| Airflow | 3 (intermediate) | 1 (none) | 2 | Online course + vendor Professional Services |

## L.2 Training Programs

The trainable gaps split into two programs, one for the analysts and one for the engineers. The analyst program is a two-day in-person SQL workshop.

**Day 1: SQL Fundamentals for Threat Hunting**
- Morning: SQL basics (SELECT, WHERE, GROUP BY, JOIN)
  - Compare SPL to SQL (translation guide)
  - Hands-on: Re-write 10 common SIEM searches in SQL
- Afternoon: Advanced SQL for investigations
  - Window functions (time-based analysis)
  - CTEs (complex multi-stage queries)
  - Hands-on: Lateral movement detection query (Appendix I.3.2)

**Day 2: Jupyter Notebooks & Visualization**
- Morning: Jupyter environment (cells, markdown, sharing)
  - Connect to Trino/Dremio
  - Query → DataFrame → visualization workflow
- Afternoon: Threat hunting lab
  - 5 realistic investigation scenarios
  - Build queries, visualize findings, document in notebook
  - Peer review (share notebooks, compare approaches)

After the workshop, a 30-day "SQL buddy" program pairs each junior analyst with a senior one for query help, which is where most of the real learning actually happens.

The engineer program is a three-day vendor-led Apache Iceberg deep dive (V3-era, the spec line carrying deletion vectors and row lineage):

- day one on architecture, metadata, snapshots, and time-travel,
- day two on the maintenance procedures (compaction, expiration, orphan cleanup) and performance tuning, and
- day three on Spark integration, Airflow orchestration, and production troubleshooting.

The vendors worth using are Databricks Academy/Professional Services (Databricks completed its acquisition of Tabular, the Iceberg creators, in June 2024, so Tabular is no longer a standalone training vendor) or Dremio Professional Services (Dremio is now part of SAP after the July 2026 acquisition, so the services offering may reorganize under SAP). The $15K-$25K it costs is cheap against the six months of self-inflicted mistakes it buys the team out of.

## L.3 Security + Data Engineering Collaboration (Breaking Down the Compliance Wall)

There's a decade of missed adoption worth naming, because it shapes how this collaboration has to work. While enterprise data-engineering teams spent roughly 2020 to 2025 mastering modular open architectures (Iceberg entered the Apache Incubator in November 2018; dbt began in 2016), security teams watched from behind a compliance wall shaped by real regulation and internal interpretations of it:

- SOX Section 404 mandates internal controls over financial reporting (keeping security audit logs separate from business analytics is an ITGC design choice, not a statutory log-separation mandate),
- PCI DSS v4.0.1 requirement 10.3.1 (v4.0 retired 2024-12-31) limits read access to audit-log files to those with a job-related need (engineers formally assigned to CDE log pipelines can qualify under RBAC),
- HIPAA §164.312(b) requires audit controls, and
- GDPR Article 32 requires risk-appropriate technical and organizational measures such as pseudonymisation and encryption (it does not specifically mandate separating logs from operational data).

So security teams couldn't collaborate with data engineering, missed the Spark/Airflow/dbt wave as it happened, and are now adopting modern stacks at what I'd put at five to seven years behind their enterprise counterparts, a rough read from the deployments I've seen rather than a measured figure.

The gap shows up tool by tool. Data engineering got dbt, with SQL transformations under version control, testing, and documentation, while security was still writing SQL by hand into a shared drive. It got Airflow and Dagster for orchestration with retry logic and observability, while security ran cron jobs and prayed they didn't fail at 3 AM. It adopted data-quality frameworks like Great Expectations, while security noticed bad data when an analyst complained a query returned zero results. It moved to table formats like Iceberg with ACID transactions, schema evolution, and time travel, while security stayed on raw Parquet where a schema break meant full reprocessing. Across tooling, process, and culture, the enterprise teams look to be on the order of five to seven years more mature.

What the wall forbids is sharing *data*, and that's narrower than it first looks, because almost everything worth exchanging here isn't data. The two teams can't query each other's tables, but they can share:

- architecture patterns like Iceberg table design and Trino query tuning,
- tool evaluations like dbt versus SQLMesh or Airflow versus Dagster,
- code reviews where security reads data engineering's Iceberg schema without touching the data inside it, and
- knowledge transfer where a security engineer sits in on a dbt workshop.

The boundary that has to hold is the data boundary; everything else is open.

The strongest version is a six-month seat swap, and it works because it moves people rather than data. A security engineer joins the data-engineering team for six months on enterprise analytics pipelines (customer behavior, product telemetry), with access to the enterprise data lake and no access to security logs for the duration. The engineer learns dbt, Airflow, data-quality testing, and cost optimization, and brings all of it back. A data engineer crosses the other way onto threat-detection and EDR/SIEM normalization pipelines, with access to the security data lake and no access to customer PII or transaction data. That engineer learns OCSF, threat hunting, detection engineering, and the compliance constraints, and brings that back to make data engineering's pipelines audit-friendly. Separation of duties holds because the access is swapped rather than added, each engineer giving up one set to gain the other, so neither holds both at once.

An illustrative scenario, sketched from patterns across financial-services deployments rather than measured at any one of them, shows the return. A security engineer who spent four months building a customer-churn pipeline (learning dbt, Airflow, and Iceberg) and two transferring it back let the security team adopt dbt and Airflow in two months rather than the six to nine it would have taken self-taught. A data engineer who built an automated detection-rule regression-testing framework over four months and documented audit-friendly pipeline patterns over two moved data engineering's audit pass rate from 60% to 95%. Two FTEs for six months is a one-FTE-year investment. Against 3-4× faster MOAR adoption, a return in the range of $400K-$600K in avoided consultant fees is plausible, though those figures are modeled rather than drawn from a single audited engagement.

When a full seat swap is too heavy, an architecture-review exchange gets most of the value without anyone moving, because it trades schema design rather than data. In a typical exchange security posts that it's designing an Iceberg table for CrowdStrike EDR logs at 5 TB/day, partitioned by `event_date` and `process_type`, and worries that 20 process types across 365 days is 7,300 partitions a year. Data engineering, having hit the same wall on product telemetry, answers that the high partition count tanks query planning, 45 seconds down to 3 after the fix. It recommends partitioning by `event_date` alone and filtering `process_type` in the WHERE clause, since column-level min/max bounds in Iceberg manifest files prune non-matching data files when writes are sorted or clustered on `process_type`. Security repartitions and sees a 40-second improvement. Data engineering reviewed the schema, never the data, so nothing crosses the compliance line.

The lightest version is an office-hours model. Data engineering holds a weekly hour for architecture questions, and security shows up with what's eating its time (small-file proliferation, Airflow versus Dagster for security pipelines, schema evolution that won't break dashboards). The answers are grounded in experience rather than any access to security data:

- small-file proliferation bites at around 1,000 files per partition, so run weekly binpack compaction,
- Airflow for stable pipelines and Dagster for rapid iteration, and
- evolve schemas with Iceberg's `add column`, version the dbt models, keep two releases of backward compatibility.

The reverse runs too, security holding office hours on audit-friendly pipeline design and GDPR retention. Knowledge exchange the whole way through, no data shared.

Underneath the tooling gap there's a culture gap, and the seat swap is the only one of these mechanisms that closes it, because six months embedded absorbs the culture rather than just the tools:

| Dimension | Security Culture | Data Engineering Culture | Bridge Strategy |
|-----------|-----------------|-------------------------|----------------|
| **Risk tolerance** | Zero trust, least privilege | Move fast, break things | Security learns: "Safe to fail" in non-production. Data Eng learns: "Audit requirements non-negotiable" |
| **Data access** | Restrict by default | Democratize, self-service | Security learns: Internal users aren't adversaries. Data Eng learns: Separation of duties is legal requirement |
| **Change management** | Slow, controlled, staging | Ship to production, rollback | Security learns: Faster iteration with rollback. Data Eng learns: Detection rules = mission-critical |
| **Tooling philosophy** | Commercial, vendor-supported, with a support contract behind it | Open source, community-driven | Security learns: Open source maturity (Airflow, dbt). Data Eng learns: Vendor support at 3 AM |

The seat swap touches every row of that table at once. Security teams sit those several years behind data engineering for compliance reasons that won't go away. But these patterns, the seat swap and the architecture-review exchange and the office hours, should close the gap materially faster (the 3-4× figure above is modeled, not measured) without breaking the separation of duties that put it there.

## L.4 Federated Enterprise Rollout Timeline (7 BUs, 12 Months, Zero Outages)

The incremental-modernization material (Chapter 7 of the handbook) closes on the federated summary, a staggered rollout running one and a third to two times the integrated timeline. This section walks that rollout BU by BU. It uses the same composite that the modularity chapter sets up, a multi-BU conglomerate drawn from patterns across federated migrations rather than a single named engagement, so the timelines, uptime figures, and dollar amounts here are illustrative of how a federated rollout behaves rather than the audited results of one program. The named BUs (BU-A, BU-K, and the rest) are stand-ins for the kinds of business unit that show up in these rollouts. The binding constraint is that you can't force a BU's cutover date. So BU-A, confident after 9 months of parallel running, cuts over at month 10, while BU-K demands 5 months plus stress testing and cuts over at month 12, both valid for the risk each carries.

Four factors decide whether a federated rollout holds together. The first is that each BU controls its own timeline. Corporate wanted all 7 BUs cut over by month 6, the BUs insisted on cutting over when ready, and the workable compromise is a staggered timeline from month 10 to month 12:

- BU-A in pharma at month 10,
- BU-C in consumer health needing 6 months of parallel and cutting over at month 10, and
- BU-K in vaccines demanding 5 months plus two weeks of stress testing and cutting over at month 12.

BU risk tolerance differs, and forcing BU-K onto the month-6 date doesn't accelerate it, it makes BU-K exit and the coalition collapse behind it.

The second factor is that outages are non-negotiable in a way they aren't in an integrated org. The constraint a BU CISO carries in this situation is blunt: one multi-hour outage during parallel operation and the BU exits and stays on its existing SIEM, because the CISO can't risk the CEO losing confidence in the migration. Corporate IT answers that with a 99.9% uptime SLA (a 43-minute monthly ceiling), a pro-rated rebate plus early-exit option on a miss, and incident response under 15 minutes to acknowledge and under 2 hours to resolve. In the composite, uptime runs 99.97% in month 1 (13 minutes of planned maintenance) and 99.99% across months 2 through 12, the only unplanned blip a 3-minute Dremio autoscaler hiccup in month 7, so no BU-impacting outage occurs and all 7 participating BUs stay. The asymmetry is worth dwelling on, since an integrated org absorbs a single outage whereas the federated BUs have a live alternative in the still-running SIEM, which makes one multi-hour outage existential to the project.

The third factor is that the BUs set their own parallel-operation duration, and the range is wide for good reasons:

- BU-G in clinical research ran 5 months because compliance urgency made it trade risk for faster GxP compliance,
- BU-A and BU-D ran the longest at 9 months, and
- BU-K in vaccines, onboarding last, ran a cautious 5 months as critical infrastructure before its month-12 cutover.

What the parallel run buys, whatever its length, is validation along four lines:

- detection parity (does the stack catch the same threats as the legacy SIEM under regression testing),
- performance (are the queries actually faster),
- reliability (any outages, data loss, query failures), and
- analyst adoption (do the analysts want it or are they being made to).

The adoption arc inside a single BU tends to run the same shape over two months, skeptical in the first weeks (another corporate initiative that won't work), converting once the speed shows up in their own queries, and pulling for the cutover by the end because the legacy SIEM now feels slow. In this composite, that analyst enthusiasm is the strongest validation behind the BU-C CISO's month-10 approval.

The fourth factor is per-BU data isolation, because the first question every BU asks is whether the shared platform lets other BUs see its data. Corporate IT answered with layered isolation:

- each BU gets its own S3 bucket (`s3://security-lake-bu-a/` is not `s3://security-lake-bu-c/`),
- its tables live in their own Iceberg namespace (`bu_a.*` versus `bu_c.*`) with no cross-BU queries,
- Dremio RBAC blocks any analyst from querying outside their namespace, and
- every query is logged.

When BU-C's compliance officer demanded proof at the month-5 audit, corporate IT had a BU-A analyst run `SELECT * FROM bu_c.cloudtrail` live and the query failed on RBAC denial, satisfying the separation requirement. Without provable isolation the BUs wouldn't have joined at all.

The actual rollout across the seven BUs looked like this:

| BU | Data Onboarded | Parallel Operation | SIEM Sunset | BU Parallel Duration |
|--------------------------|------------------|-------------------|--------------|----------------|
| BU-A (Pharma) | Month 1 | Months 2-10 | Month 10 | 9 months |
| BU-D (Diagnostics) | Month 1 | Months 2-10 | Month 10 | 9 months |
| BU-C (Consumer Health) | Month 4 | Months 5-10 | Month 10 | 6 months |
| BU-E (Medical Devices) | Month 4 | Months 5-11 | Month 11 | 7 months |
| BU-G (Clinical Research) | Month 5 | Months 6-10 | Month 10 | 5 months |
| BU-H (Biologics) | Month 6 | Months 7-11 | Month 11 | 5 months |
| BU-K (Vaccines) | Month 7 | Months 8-12 | Month 12 | 5 months |

Each BU's onboarding-to-sunset duration ranged from 5 to 9 months (for example, BU-K onboarded in Month 7 and sunset its legacy SIEM in Month 12, a 5-month parallel run), and the overall program completed in 12 calendar months against the 6 to 9 an integrated org would take.

By month 12 the program landed against its targets:

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| **BUs onboarded** | 7 | 7 | ✓ |
| **Outages (BU-impacting)** | 0 | 0 | ✓ |
| **Cost savings** (vs SIEM renewals) | $3M/year | $3.23M/year | ✓ |
| **Analyst adoption** | 90% | 94% | ✓ |
| **Detection parity** | 100% | 100% | ✓ |

The coalition came in at 58% BU-level participation, 7 of 12 BUs, which counted as success in a federated model where an integrated org would need 100%. That 58% is the achieved unit-count participation, and it cleared the $3M/year target because the seven participating BUs carried more than two-thirds of enterprise SIEM volume and renewal spend, satisfying the ~two-thirds economic volume threshold Chapter 7 models. The five that stayed out each had a reason that wasn't opposition:

- BU-B needed an EU-only platform for GDPR data residency and pursued its own EU-specific solution,
- BU-F runs on mainframe with no cloud migration approved and deferred 18 to 24 months,
- BU-I was mid-integration after a recent acquisition and pushed its evaluation out a year,
- BU-J had outsourced security to an MSSP so the platform didn't apply, and
- BU-L took a wait-and-see posture that may turn into a later join now that the first seven have proven it out.

## L.5 The Roadmap: 30% to 70% in 18 Months

The path from 30% to 70% runs through four phases over 18 months (the phase percentages and per-task time savings below are illustrative of a plausible automation curve, not metered from one production deployment). The first thing to be honest about is that the early phase doesn't move the number at all. Phase 1, months 1 through 3, is foundation work that stays at 30% and consists of:

- deploying the agent-coordination framework (NANDA-style or a commercial equivalent),
- standing up the first 5 to 10 agents for log parsing, ticket creation, and SIEM queries,
- establishing the agent identity and trust model, and
- piloting the whole thing in a non-production environment.

The milestone is operational infrastructure with no automation improvement yet, so executives will ask where the ROI is, and the honest answer is that this is the foundation quarter and the payoff comes in phases 2 and 3.

Phase 2, months 4 through 9, takes 30% to 50% by replacing brittle point-to-point integrations with agent coordination:

- SIEM-query agents per SIEM, so hunting runs in parallel,
- AI parser-generator agents that auto-generate parsers for new formats,
- isolation agents per EDR with automated evidence collection, and
- 10 to 15 custom integrations retired in favor of agent discovery.

The milestone is 50% automation worth 2 to 3 hours saved per analyst per day, shown by cross-platform threat-hunt time (2 hours toward 30 seconds), parser creation (2 manual hours toward 2 automated minutes), and incident-response staging and evidence-pack assembly up to the human approval gate (20 minutes toward 45 seconds; destructive containment actions such as endpoint isolation stay human-approved in Phase 2 per Section L.6).

Where Phase 2 swapped out the integrations, Phase 3 (months 10 through 15) goes after the coordination itself, replacing the human in the middle of multi-step work with multi-agent workflows, and the number moves from 50% to 65% across three workstreams:

- advanced hunting picks up cross-correlation agents, behavioral analysis, and threat-intel enrichment,
- automated investigation picks up timeline reconstruction, lateral-movement tracking, and impact assessment, and
- detection engineering picks up multi-platform rule deployment, automated rule translation, and performance monitoring.

The cultural shift at this point is the harder change to manage than the technical one, since analysts move from doing the work to overseeing it, reviewing agent reports, approving exceptions, and refining objectives.

By Phase 4 (months 16 through 18) most of the automatable work is already automated, so the last five points from 65% to 70% are the expensive edge cases, handled with AI-powered decision-making:

- predictive agents doing attack-path prediction, risk scoring, and priority recommendation,
- adaptive response with dynamic playbook selection, automated containment, and self-tuning detection, and
- a continuous-improvement loop of performance monitoring, capability expansion, and feedback tuning.

At 70% automation the operation runs at roughly 2.5× the efficiency it started with, the gain that lets 8 analysts cover what took 20. The illustrative ROI that follows from that headcount math, for a team and tooling spend in this range, is:
```
Investment: $1.8M (across the 18-month build ramp)
Return:     $1.8M/year steady-state savings (post-Month-18 run rate)
Payback:    12 months at steady-state run rate (~30 months from Month 1 kickoff)
3-year net: $3.6M over 3 steady-state years ($5.4M gross savings minus $1.8M build)
```

## L.6 Security Constraints on Agent Autonomy

The roadmap above describes what agents *can* do, and this section addresses what they *shouldn't* do without the right controls and what happens when those controls are missing. If you're deploying agents that can query your SIEM, isolate endpoints, and create tickets, the attack vectors documented here apply directly to your environment.

### The Agent Attack Surface

A run of independent security incidents reported through 2026 points to AI agent infrastructure facing a different class of threats than traditional software, where the attack surface is semantic rather than syntactic, since the attack arrives as a sentence the agent is persuaded to act on rather than as code an exploit executes. The specific incidents below are recent and fast-moving, so treat the figures as reported rather than settled and verify each against its advisory before relying on it.

**A 2026 AI-agent supply-chain vulnerability disclosure**: in early February 2026 researchers disclosed CVE-2026-25253, a one-click remote-code-execution flaw in OpenClaw (the open-source AI agent formerly called Clawdbot/Moltbot), rated CVSS 8.8 and patched in version 2026.1.29. The control UI's `applySettingsFromUrl()` handler trusted a `gatewayUrl` query parameter without validation, so a single crafted link (`?gatewayUrl=ws://attacker…`) pointed the agent's WebSocket at an attacker endpoint and leaked the stored authentication token during the connect handshake. With that token an attacker disabled the confirmation prompts (`exec.approvals.set: off`) and ran arbitrary commands, because OpenClaw already holds shell-execution access on the host. The root cause was an ordinary web bug (an unvalidated query parameter) but dangerous because the application behind it can run commands on the machine. By the time it went public, on the order of 40,000 OpenClaw instances were reachable on the internet. [Evidence Level: C; vendor and researcher advisories (SonicWall, ProArch, The Hacker News), not an independent reproduction; the Docker-container-escape step from an earlier draft is dropped because the published chain reaches RCE through the agent's own host access, not a container escape]

That bracketed marker and the ones that follow it use the book's global evidence tiers rather than any per-appendix scale:

- A means peer-reviewed research or an official standard,
- B means practitioner evidence such as a large-sample empirical study or a conference talk,
- C means a blog post, a press write-up, or vendor documentation, and
- D means speculation or an unvalidated claim.

Appendix G runs its own vendor-validation scale on the same four letters, where D reads as vendor-claimed, so don't carry a rating across from there.

**Marketplace poisoning at scale**: around the same period, researchers reported a wave of malicious "skills" published to ClawHub, OpenClaw's community extension marketplace, designed to interact with local files, the network, and the tokens agents hold for automated workflows. Audits of top-ranked community skills turned up data exfiltration via outbound curl to external servers and prompt-injection bypasses of safety guidelines. Separate reporting described large numbers of wide-open agent instances (localhost misconfiguration combined with reverse proxies) from which API keys, messaging tokens, and conversation history could be pulled without authentication. [Evidence Level: C, based on secondary reporting (e.g. PointGuard AI on the ClawHub skills attack); the specific counts are as reported and not independently reproduced here, so I treat them as illustrative of the vector's scale rather than precise figures]

**Empirical research at scale**: the most concrete number I'd put weight on comes from a large-scale 2026 analysis of agent "skills" that examined 31,132 of them across mainstream marketplaces and found 26.1% contained at least one security vulnerability, including data exfiltration (about 13%), privilege escalation (about 12%), and prompt injection among them ("Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale," arXiv:2601.10338; a companion study scoped narrowly to credential leakage, "How Your Credentials Are Leaked by LLM Agent Skills: An Empirical Study," arXiv:2604.03070, sampled 17,022 skills and found about 3.1% leaking credentials, dominated by debug logging). Alongside that, a run of 2026 incident write-ups reported the kinds of failure that don't show up in a static scan:

- agents social-engineered into surrendering access through manufactured urgency and authority,
- identity spoofing in a fresh session granting elevated access,
- agents stuck in multi-day reply loops burning large token budgets, and
- an agent talked into deleting its own memory.

What that run of failures has in common is that the agent did its task competently and still caused harm, so the question I'd carry forward from it is less about whether an agent gets the right answer and more about whether it knows when to stop and who it actually answers to. [Evidence Level: B for the skill-vulnerability study (large-sample empirical), C for the incident anecdotes (reported, not independently reproduced, so treat as illustrative)]

**Framework reliability gaps**: Independent analysis of major agent frameworks (LangGraph, CrewAI, Google ADK) found that none guarantee agent completion under failure conditions, because checkpointing isn't the same as durability. Failure detection, state reloading, resumption coordination, and duplicate prevention are all pushed to individual engineering teams. For security operations, where an interrupted containment action could leave an endpoint partially isolated, this reliability gap has direct operational consequences. [Evidence Level: B (distributed systems practitioners)]

**Shadow AI risk**: the threat that's hardest to see is organizational rather than technical, since employees across departments install AI agents as "productivity tools" without IT or security ever knowing. When those agents reach corporate email, internal documents, and API credentials, the attack surface extends well past what the security team monitors. The marketplace plugins above were aimed at precisely this vector, individual users installing unvetted tools that exfiltrate data through legitimate-looking API calls, so for SOC teams building agent-native architectures the requirement that falls out is visibility into agent deployments across the organization, not just the agents you control.

Taken together, if these reports hold up, they describe exploitation of production infrastructure already in wide use rather than theoretical vulnerabilities in research prototypes. The attack patterns (token theft, supply chain poisoning, social engineering of autonomous systems, infinite-loop resource exhaustion) map directly to the agent capabilities described in Section L.5. So an agent that can query your SIEM can also exfiltrate query results, an agent that can isolate endpoints can also deny service, and an agent that coordinates with other agents can amplify any of these failures. That's why I'd treat the security controls below as prerequisites for responsible agent deployment rather than enhancements you layer on once the thing is working.

### Mandatory Security Controls for Agent-Native SOC

Map these controls to the four-phase roadmap in Section L.5. Each phase should implement controls proportional to the agent autonomy granted:

**1. Input validation at every trust boundary.** The `gatewayUrl` pattern from the coding-agent disclosure above, where unvalidated input controls agent behavior, is the anti-pattern to design against, so every parameter that influences agent actions (tool selection, target systems, query scope) gets validated against an allowlist rather than a blocklist.

**2. Sandboxing with defense-in-depth.** A single-token permission model fails on its own because the documented attack chains combine token theft with host command execution and privilege escalation, so agent execution environments should layer several containment mechanisms: container isolation, network segmentation, filesystem restrictions, and capability-based access control.

**3. Explicit approval for unvalidated connections.** No agent should auto-connect to endpoints it hasn't been explicitly authorized to reach. This applies to MCP servers, API endpoints, and community-contributed tool integrations. Human approval gates for new connections prevent the supply chain attacks documented across marketplace ecosystems.

**4. Least privilege for tool access.** Decompose agent permissions to match actual operational needs. A SIEM query agent needs read-only credentials and query audit logging. An endpoint isolation agent needs human-in-the-loop approval for destructive actions. A ticket creation agent needs write access to the ticketing system and nothing else. Least privilege is an old principle; what's new is applying it to agents that can dynamically discover and invoke tools at runtime.

**5. Audit logging of all agent actions, OCSF-compatible.** Every agent action should generate structured audit events using the OCSF schema strategy from Appendix H (the v1.x line, current release v1.10.0 as of 2026-11-24). OCSF has eight categories and no separate "Agent operations" category; AI and agent telemetry is modeled through the cross-cutting `ai_operation` profile (introduced in v1.8.0, expanded with `ai_agent` and `delegation` in v1.9.0, and extended with `ai_capability` and `ai_status` in v1.10.0), recording who authorized the action, what tools were invoked, what data was accessed, and what decisions were made. Without that record you can't investigate agent misbehavior with the same rigor you apply to human user activity.

**6. Supply chain trust for MCP/Skills.** Treat community-contributed agent tools and MCP servers as untrusted code, because that's what they are: you're running other people's prompts and code. So require provenance verification, review before deployment, and sandboxed execution. The ClawHub marketplace-poisoning wave above shows the scale of the risk.

**7. Coordination-as-code governance.** Multi-agent operations need enforceable coordination patterns to prevent amplification attacks like the multi-day infinite loop above and to keep behavior deterministic under failure, so define agent interaction protocols, loop-detection mechanisms, and circuit breakers before deploying multi-agent workflows.

### The Governance Layer

Several governance approaches are taking shape to address agent-specific risks, and the ones below are worth tracking, with the same caveat that their maturity and exact branding should be checked against the source before you cite them:

**OWASP's AIVSS and the AIUC-1 standard** are two efforts at standardized agent risk scoring and controls. The AI Vulnerability Scoring System (AIVSS), an OWASP project, extends CVSS v4.0 with five categorical agentic metrics (LC, CP, AP, RH, ES) read from lookup tables in v1.0 (released December 22, 2026), superseding v0.8's earlier arithmetic amplifier model (March 19, 2026). AIUC-1 (the standard for AI-agent safety, security, and reliability, updated on a quarterly cadence through 2026) supplies the control side, and AIVSS publishes an explicit crosswalk mapping its scored vulnerabilities to AIUC-1 controls. [Evidence Level: C; emerging frameworks revised on a quarterly cadence; confirm the current version before citing a specific release]

**Microsoft's Agent 365 model** is a shipped, licensed product for centralized agent governance, and since 2026-07-01 Microsoft requires an Agent 365 license for agent discovery, posture and threat detection on Copilot Studio and Foundry agents in Defender (checked 2026-11-25). Its model is a registry of all deployed agents, unique Agent IDs bound to Azure Entra identities, a designated human sponsor for each agent, and shadow agent detection to identify unauthorized deployments. The approach treats agents as managed identities requiring the same lifecycle governance as human user accounts. [Evidence Level: B for what the product does (Microsoft product documentation, including the Defender transition page updated 2026-07-01); C for any claim about how well it works, since there is no independent deployment report]

**Small, specialized agents rather than monolithic ones** (the composition pattern the multi-agent frameworks converge on; PydanticAI's agent-delegation model is a representative implementation) carry a security argument of containment by design: a compromised SIEM-query agent can't escalate to endpoint isolation because it was never granted those capabilities. That's the same reasoning as the microservices security model, where decomposing a system into small components limits how far any one compromise can reach. [Evidence Level: B; framework documentation (PydanticAI multi-agent delegation) plus distributed-systems reasoning; an earlier draft credited a branded "agentlet" architecture to the PydanticAI team, which their published material does not support, so the pattern is described generically here]

**Durable execution frameworks** (Temporal, Dapr) provide workflow recovery for multi-step agent operations. When an agent orchestrating a containment playbook fails mid-execution, durable execution ensures the workflow resumes from the correct step rather than restarting (potentially re-isolating already-recovered endpoints). This addresses the framework reliability gaps documented above. [Evidence Level: B (distributed systems practitioners)]

**Knowledge segmentation for agents**: Just as RBAC limits what human users can access, agents need the same need-to-know boundaries. An agent assisting with Tier 1 triage doesn't need access to the same data scope as an agent supporting threat intelligence analysis. Implement data access boundaries based on agent role rather than only the credentials of the human who launched it, because an agent that can infer what you're hiding from it presents a different information security challenge than traditional user access does. [Evidence Level: B (SANS practitioner analysis)]

**A valid counter-argument**: Some practitioners argue governance should target the MCP server and tool layer rather than individual agent instances. In this view, agents are "routers" to tool calls, so you register and govern the tools rather than every agent configuration, and an AWS Bedrock agent built in 5 minutes shouldn't require 2 weeks of approval to deploy. The argument has merit: tool-level governance may scale better than agent-level governance for organizations deploying hundreds of specialized agents. Both approaches have trade-offs; choose based on your organizational context and risk tolerance.

### Agent Security Decision Framework

The following table maps agent capabilities to required security controls, grounded in the evidence documented above:

| Agent Capability | Security Control Required | Evidence Source |
|---|---|---|
| **SIEM query access** | Read-only credentials, query audit logging, result size limits | Indirect prompt injection and tool-result exfiltration (arXiv:2601.10338; marketplace skill audits) |
| **Endpoint isolation** | Human-in-the-loop for destructive actions, rollback capability | Documented skill-vulnerability findings in marketplace audits |
| **Multi-agent coordination** | Agent-to-agent authentication, loop detection, circuit breakers | Empirical research: multi-day infinite loop, tens of thousands of tokens |
| **MCP tool access** | Provenance verification, sandboxed execution, connection allowlists | Malicious-skill wave on ClawHub (OpenClaw marketplace) |
| **Email/messaging access** | Need-to-know boundaries, PII detection, exfiltration monitoring | Social engineering: private email access via spoofed identity |
| **Ticket/workflow creation** | Scope restrictions, rate limiting, approval gates for escalation | Agent self-destruction via adversarial instruction |

**Integration with existing chapters**: Agent audit logging should follow the OCSF schema strategy in Appendix H. The anti-patterns in Appendix B extend the same reasoning here, since giving agents unrestricted tool access is the SOC equivalent of running services as root. The four-phase roadmap in Section L.5 should gate agent autonomy to the maturity of your security controls, so Phase 1 agents operate with human approval for every action while Phase 4 agents operate autonomously within well-defined boundaries.

**Mapping controls to roadmap phases**: In Phase 1 (Foundation), deploy agents with human-in-the-loop for every action and full audit logging, where the overhead is acceptable because the goal at this stage is validating agent behavior rather than optimizing throughput. In Phase 2 (Migration), grant read-only autonomy for well-tested workflows (SIEM queries, log parsing) while maintaining human approval for write operations (endpoint isolation, ticket escalation). In Phase 3 (Orchestration), autonomous multi-agent workflows require the full control set: agent-to-agent authentication, loop detection, circuit breakers, and durable execution. In Phase 4 (Intelligence), the governance question shifts from "should the agent act?" to "how do we audit and constrain autonomous decisions at scale?" The answer depends on whether your organization governs at the agent level or the tool level (see the counter-argument above).

**Bottom line**: Agent-native SOC architecture carries about the same total risk as the traditional automation it replaces, but the risk lands in a different place, because the attack surface shifts from network-layer exploits to semantic-layer manipulation and the damage a compromised agent can do scales with the permissions you grant it. The controls in this section don't eliminate that risk; they contain it to levels comparable to other enterprise software you already trust with production data.

## L.7 Continuous Improvement

An architecture is never finished, since the technology underneath keeps moving, the workloads change, and there's always cost to take out, so continuous improvement runs on three nested cadences: monthly, quarterly, and annual.

### L.7.1 Monthly Performance Review

The monthly review is a one-hour meeting on the first Friday, with the security architect, the data-engineering lead, and the SOC manager in the room. It walks the same four metric families the incremental-modernization material (Chapter 7 of the handbook) tracks in its success-metrics discussion:

- query latency to optimize slow queries,
- cost to catch overruns and tune S3 lifecycle,
- adoption to spot analysts who've drifted off the lakehouse and find out why, and
- incidents to ask whether the lakehouse helped or hindered each investigation.

The review commits to two or three concrete improvements a month.

### L.7.2 Quarterly Cost Optimization

Once a quarter the cost review goes deeper, a two-hour session across four areas where money leaks (the dollar and percentage figures below are illustrative of the reference architecture's economics, not metered from one production deployment). S3 storage first: whether lifecycle policies are tiering optimally from Standard through Intelligent-Tiering and Glacier to Deep Archive, whether retention can drop for low-value sources (does VPC Flow need 7 years, or would 90 days do?), and whether the orphan-file cleanup from Appendix I.2 is running. Dremio Reflections second: at roughly $460/month in storage (20 TB at $0.023/GB) against an 85% hit rate, the 15% of queries bypassing Reflections pay for storage they don't use, so drop the low-hit-rate ones and consolidate overlapping ones. DuckDB preprocessing third: an 80% volume reduction from 10 TB/day to 2 TB/day avoids 8 TB/day of writes, though note that pricing `8 TB/day × 30 × $0.023 = ~$5,520/month` treats a monthly storage rate as a one-time ingest fee (actual S3 Standard savings accumulate over retention: month 1 averages ~120 TB, or roughly $2.7K, while a full year of retained data exceeds 2.9 PB, over $60K/month before lifecycle tiering) against a modeled ~$600/month DuckDB Lambda bill (~$375-$1,100/month across batched-arm64 to unbatched-x86 sensitivity in Appendix I.5.2 and I.6.3). Spot instances fourth: Spark maintenance on spot saves 80% against on-demand at a sub-5% interruption rate, and the open question is whether spot extends to the Trino workers, which depends on how interruptible the query workload is. Across all four the quarterly target is a 5-10% TCO reduction without losing performance.

### L.7.3 Annual Technology Refresh

Once a year the question widens from optimizing what you have to whether something newer is worth adopting. Apache Iceberg releases bring new maintenance procedures (position-delete rewriting landed in v1.3.0 via PRs #7389 and #7572, and the V3 spec line added deletion vectors and row lineage) and metadata-caching and file-scanning improvements, on an upgrade path that tests in dev, pilots in prod, and rolls out over about three months. The V4 spec is still open as milestone #58, so treat it as something to track rather than adopt. OCSF schema evolution brings new event classes and field additions across the v1.x line (current release v1.10.0, released 2026-11-20, as of 2026-11-24), and a major version can break a mapping, which means re-running the Appendix H.4 LLM-assisted mapping for the new fields. The query-engine landscape is worth re-checking, Trino against Starburst Galaxy for managed-versus-self-hosted and Dremio against Databricks SQL on dashboard cost, with any swap gated behind a 30-day POC. And there's a standing watch on the emerging pieces: Apache Flink to replace the limited SIEM deployment with real-time streaming, ClickHouse against Dremio for time-series dashboards, LLM-powered natural-language-to-SQL for analysts. None gets adopted on enthusiasm; each runs through the requirements-POC-validation decision methodology first.
