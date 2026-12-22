# Value Assessment: Public Framework

[简体中文](value-assessment-system.zh-CN.md)

**Rule interpretation body:** SingularityX

This document explains how long-term contribution by SingularityX members is recorded, verified, assessed, attributed, reviewed, and audited. Public challenge bounties follow the applicable challenge statement and review rules. Long-term member assessment focuses on actual adoption, verifiable impact, risk discipline, durable reuse, and collaborative value.

This framework explains public principles and methods. It does not constitute a promise of fixed compensation, bonuses, equity, Tokens, or any other economic interest. Specific arrangements remain subject to formal agreements, applicable law, and organizational approval.

## 1. Core principles

### 1.1 Evidence first

A contribution claim without verifiable evidence may be retained as a lead but does not directly enter formal value attribution. Material conclusions should be supported by code, data, experiments, review records, adoption records, or other reviewable materials.

### 1.2 Distinguish assessment from value

Assessment supports quality comparison, explanation, and organizational operations and should be clear, stable, and reproducible. Value may arise from collaboration, substitution, timing, reuse, risk control, and long-term impact and is often nonlinear. A single score cannot represent the whole picture.

### 1.3 Algorithms assist; humans remain accountable

AI and algorithms may organize evidence, identify differences, estimate marginal impact, and draft explanations. Final distribution, appeal handling, conflict resolution, rule changes, and responsibility findings require authorized human judgment.

## 2. What is assessed

Value is often created by several connected activities rather than the final submission alone:

| Area | Examples of contribution |
|---|---|
| Data and information | Acquisition, cleaning, governance, quality review, and lawful sourcing. |
| Research and modeling | Problem definition, hypotheses, features, models, experiment design, and interpretation. |
| Engineering and execution | Code, tools, platforms, deployment, execution, monitoring, and maintenance. |
| Validation and risk | Independent validation, stress testing, early warnings, corrections, and incident review. |
| Knowledge and collaboration | Documentation, standards, review, shared assets, retained knowledge, and collaborator support. |
| Human judgment | Resource choices, risk boundaries, material decisions, and accountable ownership. |

Assessment therefore considers both direct delivery and the dependencies, reuse, and collaboration that made the outcome possible. It does not assign all value to the last visible contributor.

## 3. Public layered framework

| Layer | Name | Role |
|---|---|---|
| L0 | Protocol & Routing | Defines goals, roles, permissions, deliverables, acceptance criteria, evidence, and appeal rules before work begins. |
| L1 | Contribution Record | Records research, code, data, validation, documentation, risk intervention, and collaboration support as traceable contribution. |
| L2 | Evidence Verification | Checks sources, timing, dependencies, reproducibility, independent review, duplicate claims, and conflicts of interest. |
| L3 | Assessment & Attribution | Produces interpretable assessment and considers marginal impact, counterfactual necessity, reuse, and collaboration. |
| L4 | Rights Mapping | Maps assessment into bonus weights, resource priority, project opportunities, or another incentive reference under the applicable agreement. |
| L5 | Settlement & Audit | Produces pre-settlement results, opens appeals, performs human review, and retains final decisions and corrections. |

## 4. Contribution records and evidence

A material contribution should record:

- the contribution, participants, and applicable task;
- occurrence time, evidence sources, and verification state;
- upstream dependencies, downstream use, and actual adoption;
- quality, reproducibility, maintenance, and durable reuse;
- independent review, conflict disclosures, and corrections;
- limitations and uncertainty where the outcome has not matured.

The framework also recognizes contributions that conventional output measures may overlook, including early risk detection, evidence-based falsification, problem reframing, shared infrastructure, and support that enables another member to make an independent delivery.

These contributions still require evidence and later outcomes. Objection count, communication volume, self-assessment, or the author’s repeated use of their own work does not establish high contribution by itself.

## 5. Assessment dimensions

| Dimension | Public interpretation |
|---|---|
| Validity and adoption | Whether the contribution addresses a real problem, is adopted, and produces a verifiable result. |
| Quality and trust | Whether it is reproducible, evidence is complete, the method is robust, and limitations are disclosed. |
| Marginal impact | How much the outcome changes without the contribution or under a reasonable replacement. |
| Risk adjustment | Whether the work creates results while managing tail risk, system fragility, compliance, and execution risk. |
| Long-term reuse | Whether others independently use, maintain, extend, and retain the work as organizational capability. |
| Collaborative value | Whether it improves team delivery, validation, decisions, or knowledge transfer. |

Hours, title, lines of code, submission count, and presentation skill may provide context but cannot determine value by themselves.

## 6. Marginal contribution and counterfactuals

When several people or modules create an outcome together, the public framework combines:

1. **Marginal-contribution anchor:** how the overall outcome changes when a contribution is added or removed.
2. **Counterfactual necessity:** whether the outcome materially deteriorates without the contribution or under a reasonable alternative.
3. **Long-term reuse:** whether other people, projects, or workflows independently adopt the result and continue to receive value.
4. **Collaboration stability:** whether the allocation overlooks a working group essential to the result.
5. **Quality and risk adjustment:** whether weak evidence, poor reproducibility, excessive risk, or unresolved rule issues justify a discount, deferral, or review.

Where appropriate, component ablation, controlled comparisons, walk-forward validation, and shadow-environment tests may support the analysis. Every method should disclose its limits and uncertainty rather than presenting an estimate as a certain fact.

## 7. Risk and long-term value

Short-term gain is not the only measure of value. A contribution that improves an immediate result while materially increasing tail risk, drawdown, execution cost, model fragility, or compliance risk should not receive positive recognition based on the headline result alone.

Conversely, early risk warnings, independent validation, shared infrastructure, and long-term maintenance may create durable value even without direct visible gain when evidence, adoption, and later impact support the claim.

Avoided-loss claims should use prudent ranges and independent review. An unverifiable worst case should not be treated as value already created by one person.

## 8. Assessment gates

The following may cause a discount, deferral, or human review:

- missing evidence sources, failed reproduction, or evidence inconsistent with the claim;
- unclear dependencies, participation shares, or actual adoption;
- duplicate counting of the same outcome, evidence, or reuse;
- lack of independent review for a material claim;
- unresolved permission, compliance, intellectual-property, or conflict issues;
- immature outcomes, high uncertainty, or an open appeal;
- inconsistent rule versions, assessment records, or audit history.

Specific thresholds, model parameters, and review settings are governed by the applicable agreement and controlled rule versions. They are not standing public promises.

## 9. Dual ledgers

| Ledger | Purpose | Properties |
|---|---|---|
| Operating Points Ledger | Supports task routing, resource priority, project opportunities, review eligibility, and collaboration management. | Updates more frequently and emphasizes explainability; it is not an economic interest. |
| Economic Settlement Ledger | Supports review of additional contribution compensation, bonuses, long-term incentives, or another formal arrangement. | Updates less frequently and is tied to adoption, evidence confidence, risk records, appeals, and approval. |

Operating points support collaboration efficiency. Economic settlement supports formal distribution. They are not directly interchangeable.

## 10. Standard process

    Protocol confirmation
    → Contribution registration
    → Evidence verification
    → Quality assessment
    → Marginal and counterfactual attribution
    → Risk and long-term impact review
    → Pre-settlement
    → Appeal and independent review
    → Final approval
    → Traceable proof

## 11. Human adjustments and appeals

A material human adjustment must record the reason, evidence, applicable rule, approver, and conflict status and must rerun conservation checks. Affected contributors may submit additional evidence or request review within the applicable window.

When algorithmic guidance and human judgment differ materially, the difference should be explained rather than hidden or automatically overwritten.

## 12. Reward Proof

A Reward Proof helps a contributor understand the outcome, the supporting evidence, the rule version, and which portions remain under review or uncertain.

Public fields may include:

    reward_proof_id
    contribution_record_id
    evidence_summary_hash
    evaluation_round_id
    rule_version
    allocation_policy_hash
    settlement_period
    allocation_result
    review_status
    appeal_status
    correction_record
    timestamp

A Reward Proof is a traceable record of assessment and distribution. It is not a Token, security, equity interest, payment instrument, or fixed cash value.
