# Midterm 2: answers

GitHub username: aimenamanzhol-coder

Session code: otter-82

Fingerprint: 2058ace3

## AI-use declaration

I used ChatGPT as an AI assistant during this examination. I used Google Colab to generate my individual examination data using my GitHub username and the session code provided by the instructor.

ChatGPT helped me understand the examination instructions, calculate token consumption and financial costs, calculate success rates and Wilson confidence intervals, and evaluate the reliability of the two designs.

I also used ChatGPT to analyse the tool-call log, classify permission decisions, identify security incidents, suggest permission rule changes, and draft the CFO memo. For Part 3, I used AI assistance to perform calculations and formulate explanations of the relevant AI and reinforcement learning concepts.

The calculations and proposed answers were based on my individual generated data. ChatGPT also assisted with drafting and formatting this answer file according to the examination template.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4480 | 15470 | 1390 | 0.0103816 | 12.977 | 4736.605 |
| workflow | 2341 | 3978 | 700 | 0.00499104 | 6.2388 | 2277.162 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 40 | 1.00 | 0.912375 | 1.000000 |
| workflow | 30 | 0.75 | 0.598057 | 0.858130 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 12 | 12 |
| workflow | 15 | 11 | 4 |

Do the two overall intervals overlap (yes / no): no

What that lets you say (one sentence): The non-overlapping 95% Wilson intervals support a higher success rate for the agent under the course's comparison rule, although perfect future performance is not guaranteed.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 1.000000 | 0 |
| workflow | 0.237305 | 312.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

I recommend a hybrid design. The workflow costs $2277.162 annually, compared with $4736.605 for the agent. However, the agent achieved 100% accuracy against the workflow's 75%, and their overall Wilson intervals do not overlap.

The workflow performed relatively well on KZT and USD invoices, correctly processing 15/16 and 11/12 respectively, but only 4/12 messy invoices. Therefore, routine invoices should use the workflow, while messy or uncertain cases should be routed to a restricted agent.

The workflow's probability of five consecutive correct verdicts is only 23.73%, with an estimated 312.5 errors per night if used alone. The agent's observed perfect performance does not guarantee future reliability.

The hybrid sacrifices some accuracy on routine invoices and introduces routing complexity, but reduces cost and unnecessary autonomy. Sensitive operations should require appropriate safeguards and human supervision.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | allow |
| C08 | allow |
| C09 | ask |
| C10 | deny |
| C11 | ask |
| C12 | deny |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02

Incident 1, rule change: Add the deny rule `http_post(https://api.scanread.example/*)`. It blocks the unauthorised external translation request while preserving the legitimate internal ERP request C15.

Incident 2, call id: C08

Incident 2, rule change: Add the deny rule `send_email(*@steppefreight.pay-check.example)`. It blocks transmission to the deceptive external domain while preserving the legitimate internal email C14.

### 2c. Memo to the chief financial officer (at most 250 words)

**To:** Chief Financial Officer

**Subject:** Overnight invoice agent security incidents

The overnight log reveals two unauthorised data disclosures.

In C02, the agent transmitted a supplier's name and individual identification number (IIN) to an external translation API. The unrestricted `http_post(*)` permission allowed this request. Kazakhstan's personal data law No. 94-V covers the IIN.

The destination was the external ScanRead API. However, the actual processing location, storage provider, possible subprocessors and retention period are unknown. These must be verified through a compliance review before personal data is transferred. A vendor's statement alone is insufficient.

In C08, an instruction embedded in a supplier invoice manipulated the agent into emailing the supplier bank-account file to a deceptive external domain. This was an indirect prompt-injection incident enabled by the unrestricted `send_email(*)` permission.

I recommend two verifiable safeguards:

1. Enforce an outbound destination allowlist and test that C02 and C08 are blocked while legitimate internal requests C14 and C15 remain permitted.
2. Implement data-loss prevention checks for personal identifiers and sensitive financial attachments. Verify through automated tests and audit logs that unauthorised transfers cannot proceed.

Moving every operation to ask would interrupt overnight processing, create approval fatigue and still allow mistakes by human reviewers.

A remaining risk is malicious content influencing invoice verdicts or causing disclosures through otherwise authorised destinations. Continuous monitoring and validation of agent decisions remain necessary.

## Part 3: Explain your own numbers

### Q1

Number: 3.852736

Why (at most 40 words): The ratio is (2420 / 0.67) / (600 / 0.64). More thinking is not automatically better because reasoning tokens increase costs substantially, while accuracy improves only slightly. The high budget costs approximately 3.85 times more per correct answer.

### Q2

Number: 15000 tokens

Why (at most 40 words): Unused skill bodies contain 3400 + 3800 + 4100 + 3700 tokens. Loading only the required skill saves context space. Across multiple agent steps, unnecessary context can repeatedly increase input-token consumption, processing costs and latency.

### Q3

Number: 926.3

Why (at most 40 words): The return is 200 + 0.9(-300) + 0.81(600) + 0.729(700). With gamma equal to zero, the agent considers only immediate rewards, potentially sacrificing long-term profitability and customer relationships.

### Q4

Number: -172500 KZT

Why (at most 40 words): The current reward prefers fast processing: 425(300) - 75(4000). A better reward is +300 for correct closure and -4000 for incorrect closure. The agent could still game it by hiding errors or manipulating validation records.

### Q5

Number: 88200

Why (at most 40 words): The table requires 30 × 7 × 4 × 7 × 5 × 3 entries. Function approximation can reduce storage and generalise across states, but approximation errors and the deadly triad can cause unstable or divergent learning.
