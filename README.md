# Tunda Box Junior Data Analyst Assessment

**Author:** Jackline Nyambura Macharia
**Assessment document (Drive copy with all responses):** https://docs.google.com/document/d/14w7LIb3R5gLjLoFvS-v_tDZ77trUD-e1xYefOI3U2s8/edit?usp=sharing
**Notebook with SQL and Python solutions:** (Tunda_Box.ipynb)

All data in the assessment is fictional. Amounts are in Kenya shillings (KES).

---

## Repository contents

| File        |        What it is |
|-------------|-------------------|
| `README.md` | My responses to every question and my thought process (this file) |
| `Tunda_Box.ipynb` | SQL and Python solutions with outputs |
| `data/customers.csv`, `data/orders.csv` | The sample tables from the assessment |

## How to run the notebook

```bash
conda create -n tunda python=3.11 -y
conda activate tunda
conda install numpy=1.26 pandas matplotlib scipy statsmodels jupyter ipykernel -y
jupyter notebook
```

Open `Tunda_Box.ipynb` and choose **Kernel → Restart & Run All**. The notebook loads the CSVs into an in-memory SQLite database, so the SQL runs as written.

---

## Summary of key findings

- **Nairobi is the top city** by completed revenue (KES 20,650). Kisumu looks higher (187,100) only because of one KES 185,000 order that looks like a data-entry error.
- **The conversion drop is a mix effect.** Both channels held steady, but Paid Social tripled and converts at about a third of the organic rate.
- **The new checkout is not proven better.** The A/B result (p ≈ 0.33) could easily be luck, so I recommend collecting more data.
- **The data has quality problems** (a duplicate, a NULL amount, an outlier, an orphan customer and inconsistent city names), and I handled each one explicitly.

---

## Assumptions used throughout

- Order 1006 is an exact duplicate, so I removed it.
- "Revenue" means **completed orders only**.
- City is standardised with `LOWER(TRIM(city))`.
- Order 1013 (KES 185,000) is a suspected error. I report results both with and without it.

---

## Part 1: Your experience

**Analysis I'm proud of**

*The question.* Can we tell from customer reviews whether users are happy or unhappy, so a company can understand sentiment at scale and personalise the experience? In my SentimentScope project, I classified IMDB reviews as positive or negative.

*What I did.* I cleaned the review data, split it into train and test sets, and trained a classifier for 3 epochs. It reached **76.68% test accuracy**, which I treat as a baseline rather than a finished result. I then went beyond the headline number by looking at which reviews it got wrong.

*What changed.* The errors showed me where the results could be trusted and where a person should still check, so I reported the limits alongside the accuracy and identified longer training as the next improvement. The same approach could turn free-text feedback into a metric a business can track.

*Relevance to Tunda Box.* Customer comments on late deliveries, produce quality and substitutions could be scored the same way and tracked by city, channel or week.

**Conflicting numbers**

1. Don't assume either number is wrong.
2. Compare definitions: which statuses are included, the date range and time zone, whether refunds are netted out, and whether duplicates are removed.
3. Reproduce both numbers from the raw data and find where they diverge.
4. Agree one documented definition with my colleague, then tell stakeholders which number to use and why.

---

## Part 2: SQL and Python

### S1. Orders by status

```sql
SELECT status, COUNT(*) AS orders
FROM (SELECT DISTINCT * FROM orders) AS o
GROUP BY status;
```
**Output**
	status	orders
0	completed	16
1	refunded	2
2	cancelled	2


The raw table has 21 rows. After removing the duplicate there are 20.

### S2. Revenue by city

**(a)**
```sql
WITH o AS (SELECT DISTINCT * FROM orders WHERE status = 'completed')
SELECT LOWER(TRIM(c.city)) AS city, SUM(o.amount_kes) AS revenue
FROM o JOIN customers c ON c.customer_id = o.customer_id
GROUP BY 1 ORDER BY 2 DESC;
```
**Output**
city	revenue
0	kisumu	187100.0
1	nairobi	20650.0
2	mombasa	5150.0
3	nakuru	3300.0

**(b) What I would send my manager in ten minutes**
> "With regards to the data provided, Kisumu leads completed-order revenue at KES 187,100 (June–September sample) and looks higher only because of one KES 185,000 order (that looks like a data-entry error compared to others hence pending confirmation). Nairobi takes the second position with completed-order revenue at KES 20,650. Mombasa with completed-order revenue at KES 5, 150 and Nakuru with completed-order revenue at KES 3,300. I also removed one duplicate order and one order from an unknown customer. Will confirm once checked."


### S3. Customers who never ordered

```sql
SELECT c.*
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;
```
**output**
	customer_id	city	signup_date	channel
0	109	Eldoret	2026-06-21	Organic
1	110	Kisumu	2026-07-05	Paid Social

Customers **109 (Eldoret)** and **110 (Kisumu)**.

### S4. Repeat purchase rate

```sql
WITH o AS (SELECT DISTINCT * FROM orders WHERE status = 'completed'),
per AS (
  SELECT customer_id, COUNT(*) AS n
  FROM o
  WHERE customer_id IN (SELECT customer_id FROM customers)
  GROUP BY customer_id)
SELECT 100.0 * SUM(CASE WHEN n >= 2 THEN 1 ELSE 0 END) / COUNT(*) AS repeat_pct
FROM per;
```

**Result: 50%.** Customers 101 (4 orders), 102 (3), 104 (2) and 107 (2) bought more than once, out of 8 customers with a completed order. If all 10 customers are the base, the rate is 40%.

I used completed orders as the base because cancelled and refunded orders are not real purchases. Removing the duplicate stops customer 105 from looking like a repeat buyer.

### S5. Month-on-month revenue

```sql
WITH o AS (SELECT DISTINCT * FROM orders WHERE status = 'completed'),
m AS (
  SELECT strftime('%Y-%m', order_date) AS month, SUM(amount_kes) AS revenue
  FROM o GROUP BY 1)
SELECT month, revenue,
  ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
        / LAG(revenue) OVER (ORDER BY month), 1) AS pct_change
FROM m;
```
**Output**
	month	revenue	pct_change
0	2026-06	9000.0	NaN
1	2026-07	6800.0	-24.4
2	2026-08	192000.0	2723.5
3	2026-09	10300.0	-94.6


**Approach:** filter to completed orders and remove duplicates, sum revenue by month, then use `LAG` to bring in the previous month's revenue and calculate the percentage change. The first month has no previous month, so its change is NULL. The raw swings are driven entirely by one outlier, so I report both versions.

---

## Part 3: Data quality and spreadsheets

### D1. Data audit

| Issue | What I would do |
|---|---|
| Duplicate order 1006 | Remove it and add a unique constraint on `order_id` |
| Order 1009 is "completed" but has a NULL amount | Ask the source team, and exclude it from revenue until fixed |
| Order 1013 is 185,000, about 70 times a typical order | Verify it, then correct or exclude it and report both ways |
| Order 1020 belongs to customer 999, who is not in `customers` | Treat as an orphan, find the missing record, and exclude it from city analysis |
| City values are inconsistent ("nairobi", "Nairobi ") | Standardise with TRIM and LOWER, and fix it at the source |
| Order 1003 (11 Jun) is before customer 103 signed up (20 Jun) | Check the signup date and the order logic |
| Refunded and cancelled statuses | Define how they affect revenue and document it |
| Small sample covering only Jun–Sep | Treat percentages as indicative, not conclusions |

### D2. Spreadsheet formulas

**Total completed M-Pesa revenue**
```
=SUMIFS(E:E, D:D, "completed", F:F, "M-Pesa")
```
This gives 209,550 on the raw data and **208,050** after removing the duplicate. SUMIFS ignores the blank amount.

**City for each order (in G2, filled down)**
```
=IFERROR(PROPER(TRIM(VLOOKUP(B2, customers!A:B, 2, FALSE))), "Unknown")
```
`XLOOKUP` also works. The `IFERROR` handles the orphan customer 999.

### D3. Mean or median

I would use the **median**. Order values are right-skewed, and one outlier distorts the mean. Across the 15 completed orders with an amount, the median is **KES 2,400**, while the mean is **14,540** (about 2,364 without the outlier). I would report the mean separately where total revenue matters.

---

## Part 4: Statistics

### T1(a). P-value in plain language

Think of a courtroom. We start by assuming the change did nothing, like assuming someone is innocent. The p-value is how surprising our evidence would be if that assumption were true. A small value (usually under 5%) means luck alone is an unlikely explanation. It does not tell you how big or how important the effect is.

### T1(b). Do SMS offers cause the extra spending?

Not necessarily. This is correlation, not proof of cause. Customers who get SMS offers may already be more engaged, or the company may have targeted its best customers. To find the causal effect I would randomly hold out a group who get no SMS and compare, or use a matched or before-and-after design.

### T2. A/B test

| Variant | Users | Conversions | Conversion |
|---|---|---|---|
| Current | 1,000 | 50 | 5.0% |
| New | 1,000 | 60 | 6.0% |

- The lift is 1 percentage point, or 20% relative. The PM's number is accurate but misleading, because the base is small.
- A two-proportion z-test gives **z ≈ 0.98 and p ≈ 0.33**. A gap this size would appear by luck about one time in three.
- The 95% confidence interval for the difference is about **−1.0 to +3.0 percentage points**. It includes zero, so the new checkout could be better, the same, or worse.

**Recommendation:** do not ship on this evidence. Keep the test running, because detecting a 1-point lift needs roughly 8,000 users per group. Before deciding, also check revenue per user, test duration (full weeks) and guardrail metrics such as payment failures and page speed.

---

## Part 5: Business case

### (a) What is happening

| | Sep | Oct |
|---|---|---|
| Organic conversion | 6.0% | 6.1% |
| Paid Social conversion | 2.0% | 2.1% |
| **Overall conversion** | **5.2%** | **4.3%** |
| Paid Social share of sessions | 20% | 44% |

Conversion did not fall inside either channel. The overall drop is a **mix shift**: Paid Social sessions tripled, and it converts at about a third of the organic rate, so the blended average falls. Total orders actually rose from 2,600 to 2,948, and Paid Social added 430 orders.

**What else I would want to know:**
- Paid spend, cost per order, average order value and margin
- Repeat rate and lifetime value of paid customers
- Whether paid orders are incremental or cannibalising organic (organic orders fell by 82)
- Seasonality, and why organic sessions dropped

### (b) Recommendation

> "The conversion drop is a mix effect, not a worse site: Paid Social tripled and converts lower by nature, while both channels held steady. Don't pause it yet. Judge it on cost per order and customer value, and scale or cut it based on that."

---

## Part 6: My questions for the team

- What does success look like in the first 90 days?
- What tools and data stack does the team use, and how clean is the data?
- Who are the main stakeholders for analysis, and how are priorities set?
- How are metric definitions agreed and documented?
- How does the team turn an analysis into a decision?

---

## Thought process

**1. Inspect before analysing.** I loaded the data and checked it first (duplicates, missing values, outliers, orphan keys and inconsistent text) before calculating anything. Several questions are built around these problems, and they change the answers.

**2. Make assumptions explicit.** I wrote down every assumption (duplicates removed, revenue means completed orders, city standardised) so a reader can disagree with a specific choice.

**3. Report the outlier both ways.** I did not silently delete order 1013, because I can't confirm it is an error. I show results with and without it and flag it for verification.

**4. Separate the number from the story.** For the business questions, I looked at what the numbers mean, not only what they say. The conversion drop and the A/B test both look alarming or exciting at first, but the details change the conclusion.

**5. Recommend with caveats.** My recommendations say what to do and what would change my mind.

**What I would do with more time or data**
- Confirm the outlier, NULL amount and orphan customer with the data owner
- Build a calendar table so months with no orders still appear in the month-on-month view
- Run the A/B test to the planned sample size and add revenue per user
- Add cost data to judge Paid Social on profitability

## Limitations

- The sample is very small (10 customers, 20 orders over four months), so percentages are indicative only.
- The statistical tests assume independent users and a fixed sample size, which I could not verify from the extract.

