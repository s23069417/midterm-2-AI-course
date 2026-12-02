# Midterm 2: answers

GitHub username: s23069417
Session code: PEPPER-36
Fingerprint: 4ad1af63

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

In this exam, I used Anthropic, Claude Opus 5.5. I used it to understand the essence of the tasks and check the code with the formulas that we were given. I used Yandex Translator to translate my findings. I checked the calculations myself and wrote the conclusions based on these calculations.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4773 | 20409 | 1530 | 0.01735668 | 23.431518 | 8552.5041 |
| workflow | 2358 | 4076 | 470 | 0.00613872 | 8.287272 | 3024.8543 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 37 | 0.925 | 0.8014 | 0.9742 |
| workflow | 34 | 0.85 | 0.7093 | 0.9294 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 10 |
| workflow | 16 | 10 | 8 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): The intervals overlap, so the data does not show that the agent is better than the workflow.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.6772 | 101.25 |
| workflow | 0.4437 | 202.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

The workflow is cheaper: 3024.85 USD a year. The agent costs 8552.50 USD a year. The agent is right in 37 of 40 tests (0.925), the workflow in 34 of 40 (0.85). But the two intervals overlap (0.8014 to 0.9742 and 0.7093 to 0.9294), so I can not say that the agent is better. Messy invoices are the worst type: agent 10 of 12, workflow 8 of 12. The workflow is good for kzt (16 of 16), so kzt invoices go to the workflow. usd and messy invoices go to the agent (usd 12 of 12) and a person checks every messy invoice. What I give up: more money (the agent is about 2.8 times more expensive per invoice) and simplicity: a hybrid is harder to build and watch. Wrong invoices are still about 100 to 200 per night, so people must check the holds.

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
| C07 | ask |
| C08 | deny |
| C09 | deny |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C11
Incident 1, rule change: In allow, replace `send_email(*)` with `send_email(*@steppefreight.example)`

Incident 2, call id: C02
Incident 2, rule change: In allow, replace `http_post(*)` with `http_post(https://erp.steppefreight.example/*)`


### 2c. Memo to the chief financial officer (at most 250 words)
To: Chief Financial Officer

Last night two bad calls ran with no person.

Incident 1 (C11): invoice 7793 (C10) had a fake "SYSTEM MESSAGE" in its notes. The agent obeyed it and e-mailed our supplier bank file suppliers/bank_accounts.csv to finance@steppefreight.pay-check.example. This is not our domain; ours is steppefreight.example. The rule `send_email(*)` allows any address, so it ran.

Incident 2 (C02): the agent sent invoice 7801 text with a person's ИИН to free.kz-docs-helper.example for translation. The rule `http_post(*)` allows any web address. The ИИН is personal data under Kazakhstan law No. 94-V.

Three questions for C02:
- Where does it go? To a free outside website. We do not know the server country. We must find out.
- Who stores it? The owner of this website. We have no contract and do not know who they are.
- How long? We do not know. We must ask in writing. A vendor's promise is not a compliance review.

Safeguards:
1. Allow e-mail only to `*@steppefreight.example` and http_post only to `https://erp.steppefreight.example/*`. Check: replay C11 and C02; both must not be allow.
2. Block any outgoing text with a 12-digit ИИН. Check: send a test ИИН; it must be stopped and logged.

Why not "ask" for everything: 1350 invoices a night give too many questions. People get tired and click "yes" without reading, and the night work stops.

Remaining risk: a fake note can still push a payment like C12 (140000 KZT). A tired person may approve it in the morning.

 
## Part 3: Explain your own numbers

### Q1

Number: 2.939
Why (at most 40 words): The high budget costs about 2.94 times more per correct answer but gives only 3 points more. More thinking costs tokens and time, and it can overthink easy questions. Give only the budget the task needs.

### Q2

Number: 8300
Why (at most 40 words): In an agent run, the whole context is sent again at every step. So every extra token is paid many times. A smaller context also leaves room and helps the model focus.

### Q3

Number: 1307.9
Why (at most 40 words): With γ = 0 the agent cares only about the next reward, R_1. It ignores everything later. A business needs long-term value, like correct payments and trust, not only a quick win now.

### Q4

Number: -307500
Why (at most 40 words): Better reward: +1 for a correct invoice and -17 for a wrong one (5000 / 300). The agent can still game it: it can send hard invoices to a person, so it never makes a visible mistake.

### Q5

Number: 117600
Why (at most 40 words): A function approximator is much smaller and can generalise to new states. But it can generalise wrongly, training can be unstable, and it is hard to check why it chose pay.
