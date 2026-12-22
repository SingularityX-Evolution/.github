# Anyway Open Research Program

[简体中文](ANYWAY.zh-CN.md)

```mermaid
flowchart TD
    A[Submit by email] -->|Screening passed| B[Join the Anyway beta]
    B --> C[Organizer assigns acceptance level]
    C --> D[Agree on the answer bounty]
    D --> E[Proposer publishes question and criteria on Anyway]
    E --> F[GitHub listing]
    E --> G[Proposer receives Token credits]
    F --> H[Researchers submit answers]
    H --> I[Proposer reviews evidence]
    I -->|Pass and selection| J[Organizer pays answer bounty]
    I -->|Pass| K[Organizer pays proposer at least CNY 1000 for platform work]
    I -->|Verified value from use| L[Confirm reuse points]
    L --> M[New participants allocate shares]
```

[Submission](templates/question.md) · [Bounty agreement](templates/bounty.md) · [Publication and criteria](templates/acceptance.md) · [Public announcement](templates/challenge.md)

## Submission and screening

### What to submit

Describe an unresolved quantitative finance question you have already investigated. A researcher should be able to identify the remaining difficulty, the expected deliverables and how to verify an answer.

### Screening criteria

We review your materials against all four criteria before inviting you to the Anyway beta.

| Criterion | What to include |
|---|---|
| Research value | Explain how the current limitation affects a research decision or practical application. |
| Prior work | Describe methods tried, observations and unresolved difficulties. Unsuccessful attempts count. |
| Verifiability | Specify the deliverables and the data, procedure or facts others can use to check the result. |
| Permission to publish | Identify sources, approved public wording and attribution. Label private review attachments separately. |

### Submit by email

Complete the [question template](templates/question.md) and email it to [join@singularityx.tech](mailto:join@singularityx.tech?subject=%5BOpen%20Question%5D%20) with the subject `[Open Question] Question title`. We provide initial feedback within five working days of receiving complete materials.

After screening, successful proposers receive a beta invitation. The organizer assigns an [acceptance level](guide/funding.md) and explains the award in writing. You and the organizer agree on the answer bounty separately. Question credits are issued upon publication.

If you include code, privately provide the responsible person's real name, contact details and GitHub profile URL. Disclose any use of AI or agents and how you verified the work. Exclude credentials, material nonpublic information, client data and materials you lack permission to share.

## Question awards and answer bounties

**SingularityX Evolution covers all question awards, answer bounties and platform contribution fees. Proposers pay nothing and never advance funds.**

### How the organizer assigns a level

SingularityX Evolution assigns an acceptance level based on research value, evidence from prior work and the likely impact on research decisions. Every type of question is eligible for all three levels.

| Acceptance level | Question award | Basis for the decision |
|---|---:|---|
| Standard | **1,000 Token credits** | Prior work shows why further research is worthwhile. An answer would clarify the next step. |
| Priority | **2,000 Token credits** | Evidence shows that an answer would remove a significant obstacle and directly influence the choice of research approach. |
| Exceptional | **5,000 Token credits** | Strong evidence suggests that an answer could change a key conclusion or substantially improve the practical value of the research. |

The organizer notifies you of the level, rationale and award in writing before publication. You do not need to request a level.

The organizer issues one award per question when it goes live on Anyway. Co-proposers divide it according to agreed shares. You keep the award even if nobody solves the question.

Each credit covers CNY 1 of model usage. The selected model's market price and actual input and output token counts determine the cost. Question awards are issued only in credits and cannot be withdrawn, transferred or traded.

### Agreeing on the answer bounty

1. The proposer specifies the scope, deliverables, estimated work, data and computing resources for independent reproduction.
2. Both parties consider difficulty, workload, reproduction costs and the organizer's budget. They agree on the total, payment form, award amounts, number of recipients and handling of ties.
3. Complete the [bounty agreement](templates/bounty.md) together. Record selection rules, payment timing and what may be made public. Check that individual awards add up to the total.

The acceptance level determines only the question award. The organizer pays the separately agreed bounty directly to respondents whose answers pass review and are selected.

### Platform contribution fee

Once an answer passes review, the organizer pays the proposer a separate platform contribution fee of **at least CNY 1,000**, paid directly in RMB for maintaining the question, answering inquiries and reviewing submissions. See [review and payment](guide/review.md).

## Publishing on Anyway

### Before publication

After you join the beta, the organizer will confirm your acceptance level and question award in writing. Agree on the answer bounty and complete the [bounty agreement](templates/bounty.md). Use the [publication and acceptance criteria template](templates/acceptance.md) to prepare the task. You serve as lead reviewer.

### Public task requirements

| Section | Required information |
|---|---|
| Objective | Prior work, remaining question, scope and expected outcome. |
| Bounty | Agreed amount, full funding by the organizer, payment form, number of awards, selection and payment conditions. |
| Submission | Opening and closing times, time zone, file formats and a submission channel accessible to external researchers. |
| Acceptance criteria | For each requirement, list deliverables, evidence location, verification steps and pass or fail conditions. |
| Overall decision | Mandatory items, permitted corrections, review deadline and independent review channel. |

### Publication and GitHub listing

After both parties check the public version, publish the question and acceptance criteria together on Anyway. The organizer then issues the question credits and lists the approved task on the GitHub homepage. Beta members can also find it on Anyway.

Use the [public announcement template](templates/challenge.md). Keep private attachments, personal contacts, payment details and beta invitations confidential. Obtain authorization before sharing unpublished materials with other members or external models. Specify licensing, commercial use and open-source requirements before publication.

## Review and payment

### Lead reviewer responsibilities

The proposer maintains the task, answers questions, coordinates verification and reviews submissions. Use the version in force at submission and record the evidence against each criterion. Do not raise the requirements during review. A reviewer without a conflict takes over if the lead reviewer has a conflict of interest.

| Decision | Record |
|---|---|
| Pass | Results, evidence locations and version for all mandatory items. |
| Corrections requested | Permitted additions, applicable criteria and deadline. |
| Fail | Unmet requirements, verification results and reasons. |

To request an independent review, email the task ID, version, disputed criteria and evidence to [join@singularityx.tech](mailto:join@singularityx.tech?subject=%5BOpen%20Question%5D%20).

### Payments after review

**Answer bounty** — The organizer pays the agreed bounty to respondents who pass review and are selected under the published award limits and selection rules.

**Platform contribution fee** — Once an answer passes review, the organizer pays the proposer a separate platform contribution fee of **at least CNY 1,000**, paid directly in RMB for maintaining the question, answering inquiries and reviewing submissions. Both parties confirm the amount and payment arrangements in writing based on the work performed, including verification.

SingularityX Evolution covers all question awards, answer bounties and platform contribution fees. Proposers pay nothing and never advance funds. The organizer settles each item separately. The contribution fee leaves the question credits and answer bounty intact.

## Reuse and contribution allocation

Research contribution points and Token credits for model usage have separate records. Evidence from later applications helps establish the lasting value of a question.

**Base contribution points** accrue to the proposer after the task and criteria are verified and published, and to the respondent after the answer passes review. Each contribution has its own record.

**Reuse contribution points** accrue when actual use produces verifiable new value. Each use is assessed separately and leaves prior points and awards unchanged.

### Verifying reuse

Record the original question, answer version, application, before-and-after outcomes and supporting evidence. Views, bookmarks, citations and downloads alone do not qualify. Each outcome counts once.

The organizer verifies the outcome and determines the available points under the project's published scoring rules and budget. If verification or the total remains pending, the organizer retains the record and defers allocation.

### How new participants allocate points

1. New participants have read-only access to authorized questions, answers and reuse evidence. They cannot edit, delete or replace answers, or change a review decision.
2. Each participant records a separate percentage split totaling 100% and explains how the question and answer contributed to this use.
3. Proposers, respondents and anyone with a direct interest must recuse themselves. During the beta, each eligible participant submits one assessment per use. The arithmetic mean of valid shares determines the split. Without valid assessments, allocation is deferred.

Multiply the total available points by each side's final share. Contributors on the same side divide their points according to their confirmed internal shares. Either side may inspect the rationale and request review. Later use is assessed independently and leaves confirmed base points unchanged.

## Scope

The repository announcement sets the start date for this round. Changes to rules or rewards are announced at least three working days in advance. Working days follow the mainland China working calendar. The [previous terms](archive-v11/README.md) continue to apply to earlier submissions and supplements. Confirmed awards remain valid.

The rules for this round apply alongside each task announcement. See the [user agreement](../docs/user-agreement-challenge-rules-and-legal-statement.md), [privacy policy](../docs/privacy-policy.md) and [compliance notice](../docs/legal-notice-and-compliance.md) for matters not amended here. All four prior challenges remain closed.
