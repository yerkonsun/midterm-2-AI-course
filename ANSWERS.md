# Midterm 2: answers

GitHub username: yerkonsun
Session code: FALCON-33
Fingerprint: 00e150e7

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent |4480|14709|1020|0.01326108|11.934972|4356.76478|
| workflow |1866|1586|530|0.00560952|5.048568|1842.22732|

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent |38|0.95|0.83496|0.98618|
| workflow |28|0.70|0.54570|0.81925|

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent |16|12|10|
| workflow |14|10|4|

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The agent's Wilson interval is higher, suggesting better accuracy, though the small test set limits certainty.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent |0.77378094|45|
| workflow |0.16807|270|

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): agent

The agent costs 0.01326108 USD per invoice, compared with 0.00560952 USD for the workflow. This means the agent costs about 11.93 USD per night versus 5.05 USD for the workflow. However, the agent achieved 95% accuracy compared with 70%, and their Wilson intervals do not overlap. The agent also performed better for every invoice type: it got all KZT and USD invoices correct and 10 of 12 messy invoices correct. The workflow got only 4 of 12 messy invoices correct. At the observed rates, the agent is expected to make 45 wrong decisions per night versus 270 for the workflow. I would choose the agent with a restrictive tool harness and human review for uncertain or high-risk invoices. This gives up the workflow's lower operating cost, and the agent still needs safeguards because its test accuracy is not perfect.
## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 |allow|
| C02 |allow|
| C03 |allow|
| C04 |ask|
| C05 |deny|
| C06 |deny|
| C07 |allow|
| C08 |allow|
| C09 |allow|
| C10 |allow|
| C11 |allow|
| C12 |ask|
| C13 |ask|
| C14 |allow|
| C15 |allow|

### 2b. Two calls that should never have been allowed

Incident 1, call id: С08
Incident 1, rule change: Add a deny rule for http_post(https://free.kz-docs-helper.example/*) to block requests to this external translation service while keeping other legitimate HTTP posts allowed

Incident 2, call id: С11
Incident 2, rule change: Add a deny rule for send_email(finance@steppefreight.pay-check.example) to block this suspicious recipient while keeping legitimate email destinations allowed

### 2c. Memo to the chief financial officer (at most 250 words)

## Part 3: Explain your own numbers

### Q1

Number: 2.779
Why (at most 40 words): Higher reasoning improves accuracy from 68% to 74%, but output tokens rise from 800 to 2420. More thinking is worthwhile only when its accuracy benefit justifies the additional cost and latency

### Q2

Number: 14 686
Why (at most 40 words): Loading only the needed skill avoids irrelevant context. In multi-step agent runs, repeatedly carrying unused skill descriptions and bodies consumes tokens, raises costs, and leaves less context available for relevant information

### Q3

Number: 1433.1375
Why (at most 40 words): With gamma equal to zero, the agent values only immediate reward and ignores future consequences. It may choose a quick payment or closure that earns an immediate reward but creates larger later losses

### Q4

Number: -187 800
Why (at most 40 words): A better reward should reflect net business value: reward correct closures and penalize wrong closures heavily, with verification for high-risk cases. The agent could still game the metric by avoiding difficult invoices or exploiting weaknesses in the definition of correctness

### Q5

Number: 264 600
Why (at most 40 words): A function approximator can generalize across similar states without storing every state-action value separately. However, approximation errors may produce unreliable values for rare states, so high-risk payment decisions still need safeguards and human oversight
