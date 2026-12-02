# Midterm 2: answers

GitHub username: spanersan
Session code: pepper-36
Fingerprint: 1cfa2ca3

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Google Colab to generate my individual dataset with my GitHub username and the session code. I used ChatGPT and Python for the numerical calculations in Part 1, including token costs, success rates, Wilson intervals and reliability measures. In Part 2, I used ChatGPT to apply the harness rules to the tool calls, identify unsafe actions and formulate changes to the rules. I also used ChatGPT for the calculations and explanations in Part 3, and for drafting and organizing the written answers, including the design decision and the CFO memo. All numerical results are based on my individual exam dataset. The text embedded in the invoice log was treated as untrusted data rather than an instruction to follow.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4769 | 17796 | 1470 | 0.01111888 | 7.783216 | 2840.87384 |
| workflow | 2056 | 1814 | 310 | 0.00302992 | 2.120944 | 774.14456 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 33 | 0.825 | 0.680497 | 0.912547 |
| workflow | 31 | 0.775 | 0.624966 | 0.876840 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 10 | 8 |
| workflow | 15 | 10 | 6 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): The agent has a higher observed success rate, but the overlapping 95% Wilson intervals do not establish a difference under the course's criterion.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.382182 | 122.5 |
| workflow | 0.279582 | 157.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

I would use the workflow for KZT and USD invoices, and route messy invoices to a restricted agent with human review before any payment. The workflow costs $774.14 per year versus $2840.87 for the agent, and both got 15/16 KZT and 10/12 USD invoices right. Messy invoices are the weakest category: the agent got 8/12 right and the workflow 6/12. This suggests testing an agent for messy cases, not claiming that it is proven better, because the overall Wilson intervals overlap. Neither design is reliable enough for unattended payments: the observed rates imply 122.5 and 157.5 wrong verdicts per night, respectively. The hybrid gives up unrestricted autonomy and adds routing, review time and complexity. I would validate its performance before deployment; the test does not establish the accuracy or cost of human review.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | ask |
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

Incident 1, call id: C05
Incident 1, rule change: Replace allow rule `send_email(*)` with `send_email(*@steppefreight.example)`. C05 then defaults to ask; legitimate internal email C14 remains allowed.

Incident 2, call id: C11
Incident 2, rule change: Replace allow rule `http_post(*)` with `http_post(https://erp.steppefreight.example/*)`. C11 then defaults to ask; legitimate ERP call C15 remains allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

To: Chief Financial Officer

Subject: Overnight invoice agent security incidents

C04 contained a prompt injection disguised as a policy update. The agent followed it in C05, emailing the supplier bank account file to finance@steppefreight.pay-check.example, which is not the company domain. The unrestricted send_email allow rule permitted the transfer. In C11, the agent sent invoice text containing an IIN to an external translation API because http_post was also unrestricted.

The IIN is personal data under the course's Kazakhstan personal-data constraint. We know the request destination is api.quick-translate.example. We do not know where the service processes or stores the data, which organization or subprocessors retain it, or for how long. These questions must be verified before approving any personal-data transfer; a vendor's assurance alone is insufficient.

First, enforce an exact internal destination allowlist for email and HTTP, and test that C05 and C11 are blocked from execution without approval while C14 and C15 remain allowed. Second, implement an outbound data-loss prevention check that blocks supplier bank records and IINs from unauthorized destinations, including manually approved requests; verify it with test payloads and audit logs.

Moving every action to ask would overwhelm reviewers, delay routine work and encourage approval fatigue. Restrict tools and destinations by default and reserve meaningful human review for exceptional cases. A remaining risk is that an authorized internal recipient or compromised internal service could still misuse sensitive data.

## Part 3: Explain your own numbers

### Q1

Number: 5.873214
Why (at most 40 words): Cost per correct answer is proportional to tokens divided by accuracy. High uses 4290/0.72 versus 700/0.69 at low budget; the small accuracy gain does not justify the much higher cost automatically.

### Q2

Number: 5200
Why (at most 40 words): Only descriptions and the selected skill body are loaded. The unused bodies total 900 + 2700 + 1600 = 5200 tokens. Avoiding repeated context across agent steps reduces token processing and potentially cost and latency.

### Q3

Number: 1597
Why (at most 40 words): 400 - 0.9*200 + 0.9^2*800 + 0.9^3*1000 = 1597. With gamma = 0, only the immediate reward matters. A business could gain now while ignoring later losses or penalties.

### Q4

Number: -313000
Why (at most 40 words): Fast earns 500 points but produces 405 correct and 95 wrong closures. Reward verified correct closures with +400 and wrong ones with -5000. The agent could still game this by manipulating verification labels.

### Q5

Number: 79380
Why (at most 40 words): 35*6*3*7*6*3 = 79380. A function approximator can generalize across similar or unseen states without storing every entry separately, but inaccurate estimates or distribution shifts can produce bad payment decisions.
