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
| C01 | |
| C02 | |
| C03 | |
| C04 | |
| C05 | |
| C06 | |
| C07 | |
| C08 | |
| C09 | |
| C10 | |
| C11 | |
| C12 | |
| C13 | |
| C14 | |
| C15 | |

### 2b. Two calls that should never have been allowed

Incident 1, call id:
Incident 1, rule change:

Incident 2, call id:
Incident 2, rule change:

### 2c. Memo to the chief financial officer (at most 250 words)

## Part 3: Explain your own numbers

### Q1

Number:
Why (at most 40 words):

### Q2

Number:
Why (at most 40 words):

### Q3

Number:
Why (at most 40 words):

### Q4

Number:
Why (at most 40 words):

### Q5

Number:
Why (at most 40 words):
