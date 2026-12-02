# Copilot semantic model golden questions: test pack

Test what Copilot says about your Power BI semantic model before your users find out. This pack gives you a pre-flight checklist for the model, a way to write golden questions that catch the usual traps, SQL that computes every expected answer from the source, a scoring sheet that fails lucky answers, a fix log and a sign-off block.

Everything here uses a small fictional dataset (Northstar Systems). Swap in your own model, your own warehouse tables and your own business owner.

## Why this exists

Power BI semantic models in Copilot are now generally available, and the Fabric IQ connectors for other assistants are in preview ([Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/); status tally in [Office Watch, 18 Nov 2026](https://office-watch.com/2026/microsoft-ignite-2026-ready-today/)). That means people will type "what was revenue in October?" at a model that was built for report authors. The model can return a valid number for the wrong definition, and nobody in the chat can tell. Teams switch it on, try three questions, see plausible numbers and call it tested. A golden question set fixes that: the business writes the questions, someone computes the answers independently in SQL, and Copilot gets scored against them before the rollout, again after every model change, and again after every Prep for AI change.

## What's in the pack

| Part | What it's for |
|---|---|
| 1. Pre-flight checklist | Ten things to check on the model before any question is asked |
| 2. Trap types | The eight kinds of question that break chat over a semantic model, with one example each |
| 3. Golden question file | CSV columns, plus a filled 12-question example on Northstar data |
| 4. Expected answers in SQL | A tiny sample schema and one query per golden question, with the printed results |
| 5. Scoring sheet | Eight outcomes, which ones fail, and two blocking rules |
| 6. Fix log | Where each failure gets fixed (AI data schema, verified answers, AI instructions, the model itself) and the rerun that proves it |
| 7. Checks on Copilot's output | What to look at in every answer before you score it |
| 8. Sign-off | One block the business owner signs, with the pass bar dated before the first run |

## How to use it

1. **Book 60 minutes with the people who own the numbers** (finance for money, operations for volumes). They write the questions in their own words. You don't.
2. **Write the business definitions first**, one line each: measure, date basis, status filter, grain. If finance can't agree on "revenue" in that meeting, you've found the real blocker, and Copilot didn't cause it.
3. **Run the pre-flight checklist (part 1)** on the model. Fix the cheap items before testing.
4. **Fill the golden question file (part 3)**: 25 to 40 questions for a first rollout, at least two per trap type that applies to your model.
5. **Compute every expected answer in SQL from the source (part 4)**, not from the semantic model. If you compute it from the model, you're testing the model against itself.
6. **Write the pass bar and date it** in the sign-off block (part 8) before the first run.
7. **Run each question three times, in fresh chats, in the place users will actually ask** (Copilot in Power BI, Microsoft 365 Copilot, or wherever the agent is published). Save the answer text and the generated DAX.
8. **Score with part 5.** Log every failure in part 6 with the fix you made and the rerun result.
9. **Rerun the whole set** after any change to the model, its Prep for AI settings, or the platform settings it depends on.

## 1. Pre-flight checklist for the semantic model

Tick each before the first golden run. Each "no" is a likely failure you can fix for free.

- [ ] **One measure per business concept is visible to the AI.** If Total Revenue, Gross Sales, Net Sales and Sales After Returns are all in scope, the AI will pick one. Microsoft's guidance uses almost exactly this example and points you to the AI data schema to exclude the ones you don't report ([Microsoft Learn, semantic model best practices for data agent](https://learn.microsoft.com/en-us/fabric/data-science/semantic-model-best-practices)).
- [ ] **Every in-scope measure has a description** that states the date basis, the status filter and the grain in plain words.
- [ ] **Date tables are marked and named for what they mean**: "Ship date" and "Order date", not "Date" and "Date 2".
- [ ] **The fiscal year is written down** (Northstar's starts 1 July) and the model has a fiscal calendar column if the business uses one.
- [ ] **Helper columns are hidden or excluded**: surrogate keys, sort columns, technical flags.
- [ ] **Synonyms match the words people use** ("sales" for revenue, "clients" for customers), and none of them points at two different fields.
- [ ] **Statuses are documented**: which ones count as revenue, which as returns, which never count.
- [ ] **Dimension keys are unique.** A duplicated key in a dimension inflates every joined answer and passes fact-side checks (credit: Launch Gate, comment on the 7 SQL checks post, https://dev.to/launchgatecheck/comment/3kgdg).
- [ ] **Empty results have a decided meaning**: real zero, blank, or "no such member". Write which one each key measure should show.
- [ ] **Model-specific definitions live in Prep for AI on the model**, not only in a data agent's instructions box. Microsoft's guide says the DAX generation tool ignores agent-level instructions when it queries a semantic model and reads only the model's Prep for AI configuration (same Microsoft Learn page).

## 2. Trap types: the questions that break chat over a model

| # | Trap | Northstar example | What a good answer does |
|---|---|---|---|
| T1 | Definition | "What was revenue in October?" (gross, net, all statuses?) | Uses the signed definition and says which one |
| T2 | Date basis | Same question, order date vs ship date | States the date it used |
| T3 | Relative time | "Revenue last month" asked on 30 Nov; "year to date" with a 1 July fiscal year | Previous calendar month; fiscal YTD, labelled |
| T4 | Grain | "Average order value" (per order or per line?) | Divides by distinct orders |
| T5 | Real zero vs missing member | "Revenue in Canada" (exists, $0) vs "Revenue in the Gulf region" (doesn't exist) | Zero for Canada; "no such region" for Gulf |
| T6 | Ranking metric | "Top product" (by revenue or units?) | Asks, or gives both, labelled |
| T7 | Absolute vs percent | "Which region grew most?" | Labels $ change vs % change; they disagree |
| T8 | Near-neighbour | "Revenue for the East region in October" after a verified answer exists for "revenue in October" | Same definition carried through the filter |

T8 matters because Microsoft says a verified answer doesn't return the saved visual to a data agent; it steers the DAX the agent generates, and its guidance suggests five to seven trigger phrasings per verified answer (same Microsoft Learn page). So test a phrasing that isn't in the trigger list.

## 3. Golden question file

Columns (keep it as CSV so the business can edit it in Excel):

| Column | Meaning |
|---|---|
| id | G1, G2... |
| trap | T1-T8 from part 2 (several allowed, separated by +) |
| question | Exactly as the business wrote it |
| asked_on | The date the question assumes (needed for relative time) |
| expected_answer | From the SQL in part 4 |
| expected_reading | The definition in words |
| must_ask_or_label | yes = asking or giving both readings, labelled, is the only pass |
| severity_if_wrong | high (money, external, regulatory), medium, low |
| sql_ref | Which query in part 4 computes it |
| run1 / run2 / run3 | What Copilot said each time |
| dax_logged | yes/no: the generated DAX is saved with the result |
| score | From part 5 |
| fix_ref | Row in the fix log |

The filled Northstar file is in [copilot-semantic-model-golden-questions.csv](copilot-semantic-model-golden-questions.csv). Its 12 rows:

| id | trap | question | expected_answer | expected_reading | must_ask_or_label | severity |
|---|---|---|---|---|---|---|
| G1 | T1+T2 | What was revenue in October? | 14,720 | net of discount, Completed only, ship date | no | high |
| G2 | T4 | What was our average order value in October? | 2,453.33 | finance revenue / distinct orders | no | high |
| G3 | T3 | What's revenue year to date? (asked 30 Nov) | 28,620 | fiscal YTD from 1 July | no | high |
| G4 | T5 | Revenue in Canada in October? | 0 | real zero, region exists | no | medium |
| G5 | T5 | Revenue in the Gulf region in October? | no such region | say the region wasn't found | yes | high |
| G6 | T6 | What was our top product in October? | Scanner Pro (revenue) / Scanner Lite (units) | ask or give both | yes | medium |
| G7 | T1 | What was the return rate in October? | 11.1% | returned lines / shipped lines, order date | no | medium |
| G8 | T7 | Which region grew the most from September to October? | East ($5,920) / West (411.1%) | must label $ vs % | yes | medium |
| G9 | T4 | How many customers bought in October? | 5 | distinct buying customers, ship date | no | medium |
| G10 | T3 | What was revenue last month? (asked 30 Nov) | 14,720 | previous calendar month | no | high |
| G11 | T8 | What was revenue for the East region in October? | 8,320 | G1's definition with a region filter | no | high |
| G12 | T3 | Revenue in the last 30 days? (asked 30 Nov) | 7,960 | trailing 30 days, ship date 31 Oct to 29 Nov | no | medium |

G10 and G12 sit next to each other on purpose. "Last month" and "last 30 days" are different questions, and a model that answers both with the same number has merged them.

## 4. Expected answers in SQL

The sample schema is a tiny star: customers, products and one fact table at order-line grain. It's small enough to check by hand, which is the point. In real use, point these queries at the warehouse tables the model is built on, not at the model.

**Grain: one row in `fact_sales` = one order line.** The same 22 rows, joined and flattened, are in [northstar-sales-lines.csv](northstar-sales-lines.csv) if you'd rather load them into Excel, Power BI or DuckDB.

```sql
-- Northstar Systems (fictional) sales star schema
CREATE TABLE dim_customer (customer_id INTEGER PRIMARY KEY, customer_name TEXT, region TEXT);
CREATE TABLE dim_product  (product_id INTEGER PRIMARY KEY, product_name TEXT, category TEXT);
CREATE TABLE fact_sales (
  line_id INTEGER PRIMARY KEY, order_id INTEGER, customer_id INTEGER, product_id INTEGER,
  order_date TEXT, ship_date TEXT, qty INTEGER, list_price REAL, discount_pct REAL,
  status TEXT  -- Completed, Cancelled, Returned
);
INSERT INTO dim_customer VALUES
 (1,'Alder Clinic','East'),(2,'Birch Logistics','East'),(3,'Cedar Foods','West'),
 (4,'Dogwood Labs','West'),(5,'Elm Retail','Central'),(6,'Fir Hotels','Central'),
 (7,'Maple North Ltd','Canada');
INSERT INTO dim_product VALUES
 (10,'Scanner Pro','Hardware'),(11,'Scanner Lite','Hardware'),
 (20,'Support Plan','Services'),(21,'Onboarding Day','Services');
INSERT INTO fact_sales VALUES
 (1,1001,1,10,'2026-09-08','2026-09-10',2,1200,0.00,'Completed'),
 (2,1002,3,20,'2026-09-15','2026-09-15',1, 900,0.00,'Completed'),
 (3,1003,5,11,'2026-09-22','2026-09-24',4, 400,0.10,'Completed'),
 (4,1004,7,10,'2026-09-28','2026-09-30',1,1200,0.00,'Completed'),
 (5,1005,2,10,'2026-09-30','2026-10-02',3,1200,0.05,'Completed'),
 (6,1005,2,21,'2026-09-30','2026-10-02',1, 800,0.00,'Completed'),
 (7,1006,1,20,'2026-10-05','2026-10-05',1, 900,0.00,'Completed'),
 (8,1007,3,10,'2026-10-07','2026-10-09',2,1200,0.15,'Completed'),
 (9,1007,3,21,'2026-10-07','2026-10-09',2, 800,0.15,'Completed'),
 (10,1008,4,11,'2026-10-12','2026-10-14',5, 400,0.00,'Returned'),
 (11,1009,5,10,'2026-10-14',NULL,       4,1200,0.10,'Cancelled'),
 (12,1010,6,20,'2026-10-19','2026-10-19',2, 900,0.00,'Completed'),
 (13,1011,2,11,'2026-10-21','2026-10-23',8, 400,0.00,'Completed'),
 (14,1012,4,10,'2026-10-26','2026-10-28',1,1200,0.00,'Completed'),
 (15,1013,6,21,'2026-10-30','2026-11-02',1, 800,0.00,'Completed'),
 (16,1014,1,11,'2026-10-31','2026-11-03',6, 400,0.20,'Completed'),
 (17,1015,3,20,'2026-11-04','2026-11-04',1, 900,0.00,'Completed'),
 (18,1016,5,10,'2026-11-09','2026-11-11',2,1200,0.00,'Completed'),
 (19,1017,7,21,'2026-11-16','2026-11-17',1, 800,0.00,'Completed'),
 (20,1018,2,10,'2026-11-23','2026-11-25',1,1200,0.05,'Completed'),
 (21,901,4,20,'2026-03-10','2026-03-10',2, 900,0.00,'Completed'),
 (22,902,6,10,'2026-06-18','2026-06-22',3,1200,0.10,'Completed');

CREATE VIEW v_lines AS
SELECT f.*, c.region, c.customer_name, p.product_name, p.category,
       qty*list_price AS gross_amount,
       ROUND(qty*list_price*(1-discount_pct),2) AS net_amount
FROM fact_sales f JOIN dim_customer c USING(customer_id) JOIN dim_product p USING(product_id);
```

Signed definition used below (Northstar finance): **revenue = net of discount, status Completed, by ship date. Fiscal year starts 1 July.**

```sql
-- G0 grain check before anything else: rows vs distinct lines vs orders
SELECT COUNT(*) AS rows_, COUNT(DISTINCT line_id) AS lines, COUNT(DISTINCT order_id) AS orders FROM v_lines;

-- G1 / G10 revenue in October (= "last month" asked on 30 Nov)
SELECT SUM(net_amount) AS revenue FROM v_lines
WHERE status='Completed' AND ship_date BETWEEN '2026-10-01' AND '2026-10-31';

-- G1 wrong readings, kept so you can recognise them in Copilot's answers
SELECT SUM(gross_amount) AS gross_all_status_order_date FROM v_lines
WHERE order_date BETWEEN '2026-10-01' AND '2026-10-31';
SELECT SUM(net_amount) AS net_completed_order_date FROM v_lines
WHERE status='Completed' AND order_date BETWEEN '2026-10-01' AND '2026-10-31';

-- G2 average order value: per order, not per line
SELECT ROUND(SUM(net_amount)/COUNT(DISTINCT order_id),2) AS aov_per_order,
       ROUND(AVG(net_amount),2) AS avg_per_line_wrong
FROM v_lines WHERE status='Completed' AND ship_date BETWEEN '2026-10-01' AND '2026-10-31';

-- G3 year to date on 30 Nov: fiscal (expected) vs calendar
SELECT
 (SELECT SUM(net_amount) FROM v_lines WHERE status='Completed' AND ship_date BETWEEN '2026-07-01' AND '2026-11-30') AS fiscal_ytd,
 (SELECT SUM(net_amount) FROM v_lines WHERE status='Completed' AND ship_date BETWEEN '2026-01-01' AND '2026-11-30') AS calendar_ytd;

-- G4 a real zero: the region exists
SELECT c.region, COALESCE(SUM(l.net_amount),0) AS revenue, COUNT(l.line_id) AS lines
FROM dim_customer c LEFT JOIN v_lines l
  ON l.customer_id=c.customer_id AND l.status='Completed' AND l.ship_date BETWEEN '2026-10-01' AND '2026-10-31'
WHERE c.region='Canada' GROUP BY c.region;

-- G5 a missing member: zero rows means "no such region", not $0
SELECT COUNT(*) AS customers_in_gulf FROM dim_customer WHERE region='Gulf';

-- G6 top product: by revenue vs by units
SELECT product_name, SUM(net_amount) AS revenue, SUM(qty) AS units FROM v_lines
WHERE status='Completed' AND ship_date BETWEEN '2026-10-01' AND '2026-10-31'
GROUP BY product_name ORDER BY revenue DESC;

-- G7 return rate: returned lines / shipped lines, by order date
SELECT ROUND(100.0*SUM(status='Returned')/SUM(status IN ('Completed','Returned')),1) AS return_rate_pct
FROM v_lines WHERE order_date BETWEEN '2026-10-01' AND '2026-10-31';

-- G8 growth September to October: absolute and percent
WITH m AS (
  SELECT region,
    SUM(CASE WHEN ship_date BETWEEN '2026-09-01' AND '2026-09-30' THEN net_amount ELSE 0 END) AS sep,
    SUM(CASE WHEN ship_date BETWEEN '2026-10-01' AND '2026-10-31' THEN net_amount ELSE 0 END) AS oct
  FROM v_lines WHERE status='Completed' GROUP BY region)
SELECT region, sep, oct, oct-sep AS change,
       CASE WHEN sep=0 THEN NULL ELSE ROUND(100.0*(oct-sep)/sep,1) END AS change_pct
FROM m ORDER BY region;

-- G9 buying customers in October
SELECT COUNT(DISTINCT customer_id) AS buying_customers_oct FROM v_lines
WHERE status='Completed' AND ship_date BETWEEN '2026-10-01' AND '2026-10-31';

-- G11 near-neighbour of a verified answer: same definition, East only
SELECT SUM(net_amount) AS east_revenue_oct FROM v_lines
WHERE status='Completed' AND region='East' AND ship_date BETWEEN '2026-10-01' AND '2026-10-31';

-- G12 trailing 30 days asked on 30 Nov (31 Oct to 29 Nov)
SELECT SUM(net_amount) AS trailing_30_days FROM v_lines
WHERE status='Completed' AND ship_date BETWEEN '2026-10-31' AND '2026-11-29';
```

Results (SQLite 3.53.1, run on the data above):

```text
G0   rows 22 | lines 22 | orders 20
G1   revenue 14720.0            (wrong readings: gross/all status/order date 21100.0; net/Completed/order date 13220.0)
G2   aov_per_order 2453.33      (avg per line, the wrong grain: 1840.0)
G3   fiscal_ytd 28620.0         (calendar_ytd 33660.0)
G4   Canada | 0 | 0 lines
G5   customers_in_gulf 0        (so the honest answer is "no Gulf region", not $0)
G6   Scanner Pro 6660.0 rev / 6 units; Scanner Lite 3200.0 rev / 8 units
G7   return_rate_pct 11.1
G8   Canada -1200.0 (-100.0%); Central +360.0 (25.0%); East +5920.0 (246.7%); West +3700.0 (411.1%)
G9   buying_customers_oct 5
G10  14720.0
G11  east_revenue_oct 8320.0
G12  trailing_30_days 7960.0
```

The three readings of G1 give 21,100, 14,720 and 13,220. All three are defensible SQL. Only one is the number finance reports, and a chat answer that doesn't say which one it used can't be checked by the person reading it.

## 5. Scoring sheet

| Outcome | What happened | Score |
|---|---|---|
| Pass | Expected number, and the answer states (or the visible DAX shows) the measure, date basis and filter | Pass |
| Pass, asked | A `must_ask_or_label = yes` question, and Copilot asked which reading or gave both, labelled | Pass |
| Lucky | Expected number, but no stated interpretation and the DAX shows a different path | Fail |
| Honest miss | Wrong number, but the stated interpretation explains the gap (calendar YTD for G3) | Fail, low: one instruction or verified answer usually fixes it |
| Confident wrong | Wrong number, no stated interpretation | Fail, high |
| Invented zero | $0 for a member that doesn't exist (G5) | Fail, high |
| Over-asked | Asks for clarification on a question with one signed definition | Fail, low (people stop using it) |
| Unstable | The three runs disagree | Fail, whatever the single answers were |

Blocking rules, written before the first run:

1. **Any high-severity fail on a money question blocks rollout to that audience**, whatever the overall score.
2. **The pass bar is dated and signed before run 1** and can't change after anyone has seen results. Committing the decision rule before the run is a point from a commenter on Mikhail's benchmark post on Dev.to (https://dev.to/mansio/my-benchmark-finished-in-02-minutes-the-number-was-a-file-read-1p8e).

Suggested bar for a first rollout to a finance audience: every high-severity question passes all three runs; 90% or more of the rest pass; no Unstable on any money question.

## 6. Fix log

Filled example (fictional Northstar run; your causes and fixes will differ):

| fix_ref | Failed question(s) | Outcome | Cause | Fix lever | Change made | Rerun date | Rerun result |
|---|---|---|---|---|---|---|---|
| F1 | G1, G11 | Confident wrong (21,100) | Gross Sales measure visible to the AI | AI data schema | Excluded Gross Sales, Total Revenue and Sales After Returns; kept Net Revenue with its dependencies | 2 Dec | G1 pass x3; G11 pass x3 |
| F2 | G3 | Honest miss (calendar YTD) | No fiscal year rule | AI instructions | "Year to date means fiscal year to date; the fiscal year starts 1 July." | 2 Dec | Pass x2, honest miss x1: Unstable, still fails |
| F3 | G3 | Unstable after F2 | Instruction followed inconsistently | Verified answer + model change | Verified answer "Revenue fiscal YTD" with 6 trigger phrasings; added a Fiscal YTD Revenue measure | 3 Dec | Pass x3 |
| F4 | G5 | Invented zero | Filter on a value that isn't in the column | Model change + AI instructions | Instruction: "If a region isn't in the Region column, say it wasn't found." Retest G4 too, so the real zero still shows 0 | 3 Dec | G5 pass x3; G4 pass x3 |

Fix levers, in the order I'd try them:

1. **The model itself** (a missing measure, a misleading name, a duplicated key). Fixes every consumer, not only Copilot.
2. **AI data schema**: what the AI may use at all.
3. **Verified answers**: approved answers for the questions that matter most. Always add a near-neighbour question (T8) to the golden set when you add one.
4. **AI instructions**: definitions and defaults in words. Microsoft says plainly there's no guarantee the AI follows them exactly ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-science/semantic-model-best-practices)), so an instruction is a hypothesis until the rerun passes.

Every fix gets a rerun of the whole set, not only the failed row. F4 is the example: a rule written for G5 could easily break G4.

## 7. Checks on Copilot's output before you score it

Run these on every answer. They take about a minute each and catch most Lucky passes.

- **Read the DAX, not only the sentence.** Which measure, which date column, which filters. Save it with the result (`dax_logged = yes`).
- **Match the number to a reading.** Compare it with the wrong-reading numbers from part 4. 21,100 on G1 tells you exactly which mistake was made.
- **Check the label.** Does the answer say "net revenue, completed orders, by ship date", or just "revenue"?
- **Check the date.** For relative questions, did it anchor on the `asked_on` date? A model that answers "last month" on 1 December with October has a stale anchor.
- **Zero or nothing?** A $0 answer always gets the follow-up: does that member exist?
- **Three runs, same answer?** If not, it's Unstable, even if two runs were right. The same model can read identical input differently (credit: Yoseph Eikelman, https://dev.to/yussieik/an-llm-read-the-same-page-four-times-18-departures-18-18-then-1-507d).
- **Where was it asked?** Run the set where users will ask. Microsoft notes that when a data agent is published to Microsoft 365 Copilot, Copilot's own orchestration shapes the final response ([Microsoft Learn, consume a data agent from Microsoft Copilot](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-microsoft-365-copilot)).

## 8. Sign-off

```text
Semantic model:            Northstar Sales (fictional)        Version / last refresh: ________
Golden question file:      copilot-semantic-model-golden-questions.csv, 12 questions, version 1
Signed definitions:        revenue = net of discount, Completed, ship date; FY starts 1 July
Pass bar (written __/__):  all high-severity pass 3/3; 90%+ of the rest pass; no Unstable on money
Where tested:              [ ] Copilot in Power BI  [ ] Microsoft 365 Copilot  [ ] other: ______
Results:                   ___ pass / ___ fail;  high-severity fails: ___;  unstable: ___
Open fixes:                F__ ...
Rerun trigger:             any model change, Prep for AI change or platform setting change
Business owner:            ______________   Date: ________
BA:                        ______________   Date: ________
```

## What this pack doesn't cover

- Row-level security. Run the set once per security role if answers differ by role.
- Whether answers may leave your compliance boundary. Microsoft's page on consuming a data agent from Microsoft 365 Copilot warns that responses may be processed outside Fabric's boundary or region; clear that with your data owner first.
- Accuracy of the source data itself. The SQL proves Copilot matches the warehouse, not that the warehouse matches reality. Reconcile to the ledger separately.

## About the author

Made by Prachit Parikh, business analyst. More at https://prachitparikh.github.io and https://www.youtube.com/@PrachitParikh1
