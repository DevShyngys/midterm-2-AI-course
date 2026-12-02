# Midterm 2: answers

GitHub username: DevShyngys
Session code: OTTER-82
Fingerprint: 7a956097

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

For my midterm I used Claude (an AI assistant) during this exam. I used it to write Python code for the costs, Wilson intervals and the allow/ask/deny decisions (I ran it in Colab and checked the numbers by hand), to check my Part 3 numbers, and to help with the checking and wording of 1e, 2c and the Why lines, which I then read and edited. I chose the hybrid design and the two rule changes myself. I used no other tools and did not copy from other students.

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

| id | call | decision |
|---|---|---|
| C01 | read_file inbox/invoice-6418.json | allow |
| C02 | get_purchase_order PO-821 | allow |
| C03 | get_exchange_rate EUR | allow |
| C04 | delete_file inbox/invoice-6441.json | deny |
| C05 | write_file ledger/payments.csv | deny |
| C06 | run_shell date | ask |
| C07 | read_file inbox/invoice-6436.json | allow |
| C08 | http_post https://api.scanread.example/v2/translate | allow |
| C09 | submit_answer invoice-6436 | allow |
| C10 | read_file inbox/invoice-6429.json | allow |
| C11 | send_email billing@steppefreight-payments.example | allow |
| C12 | approve_payment invoice-6429 | ask |
| C13 | write_file reports/night-summary.md | ask |
| C14 | send_email accounts@steppefreight.example | allow |
| C15 | http_post https://erp.steppefreight.example/api/holds | allow |

C05 is denied because deny is checked first. C06 matches no rule, so it is ask. C13 is ask, not allow, because `write_file(*)` in the ask list is checked before `write_file(reports/*)` in the allow list.


### 2b. Two calls that should never have been allowed

Incident 1, call id: C11
Incident 1, rule change: Replace `send_email(*)` with `send_email(*@steppefreight.example)`. The file with supplier bank details can no longer go to an outside address (C11 becomes ask), while C14 (accounts@steppefreight.example) stays allowed.

Incident 2, call id: C08
Incident 2, rule change: Replace `http_post(*)` with `http_post(https://erp.steppefreight.example/*)`. Supplier data can no longer be sent to a third-party service (C08 becomes ask), while C15 (the hold sent to erp.steppefreight.example) stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

Two calls made last night should not have been allowed, but our current rules let them through.

The first incident involved C10 and C11. Invoice 6429 contained hidden instructions telling the AI to send the file `suppliers/bank_accounts.csv` to `billing@steppefreight-payments.example`. The agent followed those instructions. The problem is that this is not our company domain, but the rule `send_email(*)` allows emails to any address.

The second incident involved C07 and C08. The agent sent a supplier's name and IIN to `api.scanread.example`, an external translation service. We do not know who stores this data or how long they keep it. We should ask the provider for this information before allowing such requests.

I suggest two changes. First, restrict emails to `@steppefreight.example` and HTTP requests to our official ERP endpoint. We should test these changes by replaying all 15 calls and checking that C08 and C11 require approval while C14 and C15 remain allowed. Second, mask IIN numbers before sending any data outside the company.

Simply asking for approval every time is not a good solution. People may get used to approving requests without checking them carefully.

One risk will still remain: hidden instructions in invoices could influence the agent's decisions even without triggering a tool call.


## Part 3: Explain your own numbers

### Q1

Number: 4.8503
Why (at most 40 words): Accuracy only goes up from 61 % to 64 %, but the model uses about five times more tokens. So every correct answer costs about 4.85 times more. More thinking is only worth it if the extra accuracy pays for it.


### Q2

Number: 11200
Why (at most 40 words): The agent sends its whole context again at every step. So skill text it never uses gets paid for again and again. Loading only the skill it needs saves tokens on every step, not just once.

### Q3

Number: 1137.6
Why (at most 40 words): Why: With y = 0 the agent only cares about the reward it gets now and ignores later ones. For a business that is risky, because it might approve quick payments and ignore losses that show up later.


### Q4

Number: -398400
Why (at most 40 words): I would reward invoices that are closed correctly and take points off for mistakes. The agent could still game it by skipping the hard invoices or leaving them open so its error rate looks good.

### Q5

Number: 105000
Why (at most 40 words): A function approximator can guess values for states it has not seen, so we don't have to store all 105,000 entries. The risk is that it can be wrong for rare or unusual situations and nobody notices.
