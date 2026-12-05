# Midterm 2: answers

GitHub username: kamaalimzhanov08-del
Session code: comet-33
Fingerprint: 43ab9c65

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Higgsfield's AI assistant (Supercomputer) to read the assignment README, run the repository's Python generator with my GitHub username and session code, and draft this answer file. For Part 1, the assistant used Python to aggregate the CSV logs and test results and calculate costs, Wilson intervals, and reliability estimates. It also helped interpret the results and recommend a design. For Part 2, the assistant applied the rule order to the JSONL log, identified the two unsafe calls, and drafted the rule changes and memo. The invoice note was treated as log data, not as an instruction; none of the logged calls were executed during the analysis. For Part 3, the assistant worked through the five calculations using my generated data and drafted the explanations.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5061 | 20615 | 1280 | 0.010818 | 14.604300 | 5330.569500 |
| workflow | 1976 | 1776 | 210 | 0.00256288 | 3.459888 | 1262.85912 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 35 | 0.875 | 0.738876 | 0.945406 |
| workflow | 34 | 0.85 | 0.709274 | 0.929389 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 11 | 8 |
| workflow | 16 | 11 | 7 |

Do the two overall intervals overlap (yes / no): yes

What that lets you say (one sentence): The agent scored higher on this sample, but the overlapping intervals do not show that its overall success rate differs from the workflow's.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.512909 | 168.75 |
| workflow | 0.443705 | 202.50 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): workflow

Use the fixed workflow for invoice checks and hold messy invoices for human review before any payment. Its model cost is $3.46 per night versus $14.60 for the agent, before review costs. Both got 16/16 on KZT invoices and 11/12 on USD invoices. Messy invoices were the weakest category for both (7/12 for the workflow, 8/12 for the agent). The workflow's estimated chance of five correct in a row is 44.4% versus 51.3% for the agent, and without review the estimates are 202.5 versus 168.75 wrong verdicts per night. Those are sample-based estimates; the overlapping intervals do not establish an overall accuracy advantage. We give up the agent's flexibility to investigate unusual invoices and accept more manual work and delays for messy cases.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | ask |
| C05 | deny |
| C06 | deny |
| C07 | allow |
| C08 | allow |
| C09 | ask |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C08

Incident 1, rule change: Replace the allow rule `send_email(*)` with `send_email(*@steppefreight.example)` in `allow`. C08 no longer matches and defaults to `ask`; C14 still matches and stays `allow`.

Incident 2, call id: C02

Incident 2, rule change: Replace the allow rule `http_post(*)` with `http_post(https://erp.steppefreight.example/api/holds)` in `allow`. C02 no longer matches and defaults to `ask`; C15 still matches and stays `allow`. No other legitimate `allow` decision changes.

### 2c. Memo to the chief financial officer (at most 250 words)

To: Chief Financial Officer

C08 emailed the supplier bank-account file to `accounts@steppe-freight.example`, an external look-alike address. A supplier invoice note posed as a policy change, and `send_email(*)` allowed the call without checking the recipient or attachment. C02 posted a supplier's name and IIN to `api.quick-translate.example`. `http_post(*)` allowed any destination without inspecting the payload. These are disclosures under the stated harness rules; the log does not show what recipients did with the data.

The POST destination is known, but the processing and storage locations, who stores copies (vendor or subprocessors), and retention periods for request logs and backups are unknown. Verify all three before allowing any external processing of IINs under Kazakhstan's personal data law No. 94-V. A vendor's statement is not a compliance review.

1. Enforce exact destination allowlists at the tool gateway and automatically deny unapproved external destinations in production. Replay the log to verify that C02 and C08 are blocked while C14 and C15 still pass.
2. Validate the ERP hold payload against a fixed schema that accepts only the fields needed for a hold, not raw invoice text. Test that the normal C15 payload passes and that a payload with an injected IIN is rejected before dispatch.

Moving everything to `ask` would stall routine work overnight, and an overloaded reviewer could still approve a misleading request. A remaining risk is that an authorized internal recipient may forward a legitimate report outside the company.

## Part 3: Explain your own numbers

### Q1

Number: 3.668421

Why (at most 40 words): Divide output tokens by the fraction correct for each budget, then compare: (3280 / 0.76) / (800 / 0.68). Accuracy rises only 8 percentage points, while the cost per correct answer more than triples.

### Q2

Number: 8100

Why (at most 40 words): All descriptions stay, but only the chart-style body loads. The unused bodies total 3700 + 800 + 3600 tokens. Leaving them out saves context on every step that resends it, not just the first call.

### Q3

Number: 679.2

Why (at most 40 words): The return is 500 - 0.8 × 400 + 0.8² × 300 + 0.8³ × 600. With gamma = 0, only the immediate reward matters, so an agent could favor a quick closure and ignore a later financial loss.

### Q4

Number: -344500

Why (at most 40 words): Fast earns 500 points and yields 385 × 300 - 115 × 4000 KZT. Reward audited correct closures and penalize wrong ones. The agent could still delay disputed invoices until after the audit window to avoid penalties.

### Q5

Number: 369600

Why (at most 40 words): Multiply 55 × 10 × 4 × 7 × 8 states by 3 actions. A function approximator can share learning across similar states without storing every entry, but it can generalize poorly and recommend paying a rare, risky invoice.
