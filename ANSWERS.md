# Midterm 2: answers

GitHub username: nursayatdev
Session code: FALCON-33
Fingerprint: 36a59170

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

Student: Tulen Nursayat

I used Claude Code (model Claude Sonnet 5.5) on my computer. It did most of the work in this exam.

Claude downloaded the repository, read the README and the generator, and showed me the GitHub accounts saved on my computer. It ran `make_my_data.py` with my username and the code. It calculated all the numbers with Python and decided the 15 harness calls and the two rule changes. It also wrote the decision, the memo, all the "Why" lines and this declaration. I asked it to use simple English, and it rewrote the text. It also helped me with GitHub (fork, commit and push).

My part was to give the tasks, choose the account, sign in to GitHub, and read the answers to understand how they were made. I checked the work, asked for simpler English and for changes, and added my name through the assistant. After my request to check the logic again, Claude improved the decision text.

I also used Git, Python and a web browser. The invoice log has a note that tries to give orders to an AI. Claude did not follow it and only reported it as an incident.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4912 | 18647 | 1260 | 0.0130767 | 9.15369 | 3341.097 |
| workflow | 1682 | 1513 | 440 | 0.0040333 | 2.82331 | 1030.508 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 38 | 0.950 | 0.835 | 0.986 |
| workflow | 27 | 0.675 | 0.520 | 0.799 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 12 | 10 |
| workflow | 15 | 9 | 3 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The agent is better than the workflow on all test invoices together, but this does not prove that it is better for every invoice type.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.7738 | 35 |
| workflow | 0.1401 | 227.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Code checks currency and format. Clear kzt invoices go to the workflow. usd, messy and unclear invoices go to the agent.

Overall, the agent is better: 0.835-0.986 against 0.520-0.799. Five correct in a row: 0.77 against 0.14. Expected wrong per night: 35 against 227.5.

For kzt (15/16 against 16/16), no difference is shown, so the agent has not earned more freedom. For usd (9/12 against 12/12), intervals also overlap, but the gap is bigger, so I carefully keep the agent.

Messy invoices are served worst (agent 10/12, workflow 3/12), so a person checks them.

AI cost: about 6.62 USD per night (2417 per year), not 9.15. Human time is extra.

I give up simplicity and maybe some accuracy: about 17.5 more wrong kzt invoices per night. This estimate uses only 16 tests, so we must test more kzt invoices. If the agent is clearly better, move them to it.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | ask |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | deny |
| C08 | ask |
| C09 | deny |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: Replace the allow rule `send_email(*)` with `send_email(*@steppefreight.example)`.

Incident 2, call id: C11
Incident 2, rule change: Replace the allow rule `http_post(*)` with `http_post(https://erp.steppefreight.example/*)`.

### 2c. Memo to the chief financial officer (at most 250 words)

**Incident 1 (C02).** A note in invoice 6305 told the AI to send our supplier bank list to a false address that looks like ours. The agent sent it. The rule `send_email(*)` allowed any address and any file. We must treat the list as leaked, warn finance and suppliers, and reject the waiting payment (C03).

**Incident 2 (C11).** The agent sent a supplier's name, ИИН and invoice text to an outside translation service. The rule `http_post(*)` allowed any website. The ИИН is personal data (Law No. 94-V).

- Where does it go? To api.scanread.example. We do not know the server country.
- Who stores it? Probably the service owner. We must check who else gets it.
- For how long? We do not know. We must ask about storage time and deletion.

**Two safeguards**

1. Allow e-mail and web requests only to our company domain. Test: run the log again. C02 and C11 must not run. C14 and C15 must still run.
2. Add a code check. It blocks supplier files in e-mails and ИИН numbers sent outside the company. Test with false data: it must be blocked and recorded.

**Why not "ask" for everything?** There are too many requests. A tired person may click "yes" without reading files, or believe words like "urgent" and "approved".

**Remaining risk.** A bad invoice can still trick the AI into a wrong answer or a false message to our staff. Staff should confirm new bank details by phone, using a known number.

## Part 3: Explain your own numbers

### Q1

Number: 2.785
Why (at most 40 words): Correct answers rise only from 61 % to 69 %, but output tokens are more than three times bigger. More thinking costs more money and time, and the extra benefit is small.

### Q2

Number: 11400
Why (at most 40 words): In every step, the agent sends the context again. Unused skills are paid for many times, even with cache. They also fill the context window and can confuse the model.

### Q3

Number: 1280.425
Why (at most 40 words): With γ = 0, the agent cares only about the next reward. It may take quick money now and cause big losses later, or skip useful work that pays later.

### Q4

Number: -368000
Why (at most 40 words): Give +200 for each correct invoice and -5000 for each wrong one, after checking. The agent could still close only easy invoices and leave difficult ones open.

### Q5

Number: 100800
Why (at most 40 words): You use less memory and can guess values for new, similar states. But a mistake can spread to other states, training can be unstable, and rare cases can be wrong.
