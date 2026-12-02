# Midterm 2: answers

GitHub username: DevShyngys
Session code: OTTER-82
Fingerprint: 7a956097

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---:|---:|---:|---:|---:|---:|
| agent | 4883 | 18356 | 1100 | 0.00977488 | 13.196088 | 4816.57 |
| workflow | 2124 | 1876 | 270 | 0.00292928 | 3.954528 | 1443.40 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---:|---:|---:|---:|
| agent | 38 | 0.95 | 0.835 | 0.986 |
| workflow | 25 | 0.625 | 0.470 | 0.758 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---:|---:|---:|
| agent | 16 | 11 | 11 |
| workflow | 14 | 9 | 2 |

Do the two overall intervals overlap (yes / no): no

What that lets you say (one sentence): The agent performed better than the workflow on this test set because their Wilson 95% confidence intervals do not overlap.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---:|---:|
| agent | 0.774 | 67.5 |
| workflow | 0.095 | 506.25 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

I choose a hybrid: simple KZT invoices go to the workflow, USD and messy invoices go to the agent.

The agent got 38/40 right (95 %, interval 0.835 to 0.986) and the workflow got 25/40 (62.5 %, interval 0.470 to 0.758). The intervals don't overlap, so the agent really is more reliable. The workflow is worst on messy invoices (only 2 of 12), and also weak on USD (9 of 12). On KZT the difference (14/16 vs 16/16) is too small to say it is real, so the cheap workflow is fine there.

With the same mix as the test set, this costs about 3467 USD a year (agent alone is 4817) and gives about 135 wrong invoices a night (agent alone 67.5).

What I give up: about 67 more wrong invoices a night than the agent alone, and simplicity, because we need a step that sorts invoices by type.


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
