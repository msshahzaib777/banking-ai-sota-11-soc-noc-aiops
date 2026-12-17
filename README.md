# 11 SOC / NOC Analyst, Systems Monitoring, COCC, Exception Handling (AIOps)

Use cases: SOC and NOC analyst, systems and datacenter monitoring, centralized operations control center, exception and alert handling.

## 1. Problem framing

- **SOC:** triage SIEM alerts (dismiss / escalate), enrich with threat intel, write the incident summary, suggest containment.
- **NOC / datacenter:** anomaly detection on metrics and logs, alert correlation (one root cause, many alerts), root-cause hints, runbook execution with approval.
- Both are alert-flood problems: the main value is fewer, better-grouped alerts and faster investigation.

## 2. SOTA summary

- **SOC agents are not yet reliable.** ALERT-BENCH (NeurIPS 2026) found every agent configuration missed at least 40.4% of attack-related alerts, more compute did not help, and empty query results led to wrong dismissals. A follow-up shows a separate judge step that reviews the decision improves reliability. CyberSOCEval shows LLMs are far from saturating malware analysis and threat-intel reasoning.
- **Log analysis:** LLMs trained with reasoning and RL (R-Log, LogReasoner) improve anomaly detection and root-cause classification, but most systems still output only binary anomaly scores. On-prem RCA with retrieval is an active benchmark area (TriCalRAG).
- **Metrics:** time-series foundation models (see [folder 03](https://github.com/msshahzaib777/banking-ai-sota-03-atm-cash-and-treasury-forecasting)) and Cisco's time-series model apply to infrastructure telemetry.

## 3. Recommended approach

1. Autonomy L1-L2: agent enriches and recommends; analyst decides. No auto-dismiss of security alerts at first.
2. Investigator agent + independent judge agent; "no data returned" is treated as unknown, not benign.
3. Log anomaly detection: Drain-style template parsing + statistical / TS-FM anomaly scores; LLM summarises the cluster and suggests root cause from runbooks (RAG).
4. Measure missed-attack rate on replayed in-house incidents before any autonomy increase.

## 4. Papers

| Year | Paper | Key point | Tag |
|---|---|---|---|
| 2026 | "Benchmarking LLM Agents for SOC Alert Triage: Performance and Failure Modes" (ALERT-BENCH), NeurIPS 2026, [arXiv 2612.08243](https://arxiv.org/abs/2612.08243) | All configs miss at least 40.4% of attack alerts | [V] |
| 2026 | "From Investigation Failures to Reliable SOC Agents", [arXiv 2610.10608](https://arxiv.org/abs/2610.10608) | Live SIEM replay; judge step improves triage | [V] |
| 2026 | SIABench, "Before You Hand Over the Wheel", [arXiv 2603.06422](https://arxiv.org/abs/2603.06422) | 135 alert scenarios; 11 LLMs | [V] |
| 2026 | TriCalRAG: retrieval benchmark for on-prem LLM RCA, [arXiv 2609.14762](https://arxiv.org/abs/2609.14762) | On-prem RCA, fits on-prem constraint | [V] |
| 2026 | LLM-enhanced log anomaly detection benchmark, [arXiv 2604.12218](https://arxiv.org/abs/2604.12218) | HDFS, BGL, Thunderbird, Spirit | [V] |
| 2026 | Chagna and Goldschmidt, "Next-generation cyberattack detection with large language models: anomaly analysis across heterogeneous logs", [arXiv 2602.06777](https://arxiv.org/abs/2602.06777) | Reported: Most systems output only binary scores | [V] |
| 2025 | CyberSOCEval (Meta + CrowdStrike), [arXiv 2509.20166](https://arxiv.org/abs/2509.20166) | Malware analysis and threat-intel reasoning benchmark | [V] |
| 2025 | R-Log: reasoning-based RL for log analysis, [arXiv 2509.25987](https://arxiv.org/abs/2509.25987) | Anomaly detection + RCA | [V] |
| 2025 | LogReasoner, [arXiv 2509.20798](https://arxiv.org/abs/2509.20798) | Coarse-to-fine reasoning on logs | [V] |
| 2025 | Cisco Time Series Model technical report, [arXiv 2511.19841](https://arxiv.org/abs/2511.19841) | TS FM for infrastructure telemetry | [V] |
| 2024 | LogEval, [arXiv 2407.01896](https://arxiv.org/abs/2407.01896) | 18 LLMs on parsing, anomaly, diagnosis, summary | [V] |

## 5. Case studies

- None with bank-published metrics found in this pass. Ask SIEM vendors for referenceable bank deployments.

## 6. POC metrics

Missed-attack rate (primary), alert reduction ratio, mean time to triage, analyst agreement with agent, judge override rate, RCA top-3 accuracy on past incidents.

## 7. Risks and open questions

- Agent reading attacker-controlled logs is a prompt-injection surface.
- SIEM in use and log retention to confirm.

---
Part of [banking-ai-sota](https://github.com/msshahzaib777/banking-ai-sota): state-of-the-art notes for AI use cases in banking.
