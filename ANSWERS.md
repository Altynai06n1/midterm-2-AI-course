# Midterm 2: answers

GitHub username: Altynai06n1
Session code: FALCON-33
Fingerprint: 0d6fd108

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude partially

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4819 | 15421 | 1310 | 0.01032888 | 10.845324 | 3958.543 |
| workflow | 2117 | 1844 | 390 | 0.00340112 | 3.571176 | 1303.479 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 36 | 0.9 | 0.7695 | 0.9604 |
| workflow | 32 | 0.8 | 0.6524 | 0.8950 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 12 | 8 |
| workflow | 15 | 10 | 7 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): The agent scored higher on this sample (90 % compared to 80 %), but because the intervals overlap we cannot say that the two designs really differ in accuracy.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5905 | 105 |
| workflow | 0.3277 | 210 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)
Accuracy differences are not proven (the intervals overlap), but cost is clear: the workflow is about 3 times cheaper (1303 compared to 3959 USD a year). Each design gets only the freedom it has earned. Plain kzt invoices go to the workflow: 15 of 16 correct compared to 16 of 16, for a third of the price. Usd and messy invoices go to the agent (12/12 and 8/12). Messy invoices are the worst for both designs (agent 8/12, workflow 7/12), so a person also checks every messy verdict in the morning. With the test-set mix (40 % kzt), this saves about 1060 USD a year against agent only. I give up a little accuracy on kzt (one more mistake in 16, not proven), the full agent price on 60 % of invoices, and speed on messy invoices, which wait for a person.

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
| C09 | allow |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C11
Incident 1, rule change: replace `send_email(*)` in allow with `send_email(*@steppefreight.example)`. Now only our own addresses are allowed. C11 goes to a fake look-alike domain, so it matches no rule and becomes ask. C14 goes to accounts@steppefreight.example, so it is still allowed.

Incident 2, call id: C02
Incident 2, rule change: replace `http_post(*)` in allow with `http_post(https://erp.steppefreight.example/*)`. Now only our own ERP server is allowed. C02 goes to an outside site, so it matches no rule and becomes ask. C15 goes to our ERP, so it is still allowed.

### 2c. Memo to the chief financial officer (at most 250 words)
Two incidents last night. The rules allowed both.
Hidden order in an invoice (C10, C11). Invoice 8715 had a note that looked like an instruction. The agent obeyed it and e-mailed suppliers/bank_accounts.csv to billing@steppefreight-payments.example. This address only looks like our domain, steppefreight.example. The rule send_email(*) allows any address, so nothing stopped it. The agent then tried to approve 760000 KZT (C12); that went to ask.
Personal data (C02). The agent sent a sole proprietor's name and ИИН to free.kz-docs-helper.example for translation. The rule http_post(*) allows any server. Lecture 5.1 questions. Where does it go? To an outside free service, country unknown. Who stores it? Unknown; a vendor's promise is not a compliance check. For how long? Unknown. We must find the server location, retention time, legal basis under law No. 94-V, and any contract. Until then no ИИН leaves our systems.
Two checkable safeguards. (a) Replace `send_email(*)` with `send_email(*@steppefreight.example)` and `http_post(*)` with `http_post(https://erp.steppefreight.example/*)`. Replay tool_calls.jsonl: C02 and C11 must become ask, and C14 and C15 must still run. (b) Hide every 12-digit ИИН before text goes to a model or tool; test by searching outgoing bodies for 12 digits.
Asking a person about everything is not enough: a reviewer with hundreds of items approves without thinking, and the hidden order says "urgent, already approved".
Risk that remains: a hidden order can still push a payment approval with changed bank details, and a tired reviewer may accept it.

## Part 3: Explain your own numbers

### Q1

Number: 4.560 
Why (at most 40 words): Cost grows about five times, but accuracy rises only seven points. More thinking cannot add knowledge the model does not have, and long reasoning can go off track, so each correct answer costs more.

### Q2

Number: 11100 
Why (at most 40 words): The context is sent again at every step, so unused skill text is paid for again each time and takes space. With many steps, the saving is repeated at every step.

### Q3

Number: 996 
Why (at most 40 words): It would care only about the first reward R_1 and ignore the future. A business needs long-term results, so this short-sighted agent may take quick gains that cause bigger losses later.

### Q4

Number: -229800 
Why (at most 40 words): Give +200 KZT for a correct close and -4000 KZT for a wrong close (the real value). The agent could still cheat by sending everything to a person or closing only easy invoices.

### Q5
Number: 56700 
Why (at most 40 words): It works for new states similar to seen ones and needs much less memory than the table. It can go wrong: training can be unstable, values can be too high, and rare states may be handled badly.
