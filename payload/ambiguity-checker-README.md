# Requirements Ambiguity Checker

A free, single-page tool for business analysts, testers and product owners. Paste requirements, user stories or acceptance criteria, one per line, and it marks every phrase that two careful readers could take two ways. Each flag comes with the question to ask before anyone builds or tests the line. It runs in your browser, works offline, and sends nothing anywhere.

**Open it:** [prachitparikh.github.io/tools/requirements-ambiguity-checker.html](https://prachitparikh.github.io/tools/requirements-ambiguity-checker.html), or download `index.html` from this folder and double-click it.

## Why this exists

Requirements get read literally now. Developers and testers always did, and AI agents, rule engines and copilots do it too. A line like "Refunds over $200 need manager approval" sounds settled until someone asks whether a $200.00 refund counts, whether tax is included, and whether two $150 refunds on one order add up. Reviews tend to hunt for vague words like "easy" and "fast". Those matter, but they're the small part. When I ran this checker's rules over 625 real requirements from a public research dataset, only 65 (10.4%) had a classic vague word or escape clause. The common problems were quieter: several obligations in one line (136 requirements), no actor (132) and absolute words (120). This tool puts all ten patterns in front of you in one pass, with the question that settles each one.

## How to use it

1. Open the page. Paste your requirements into the box, one per line. Bullets and numbering are fine; blank lines are ignored.
2. Press **Check requirements** (or Ctrl+Enter). Try **Load the Northstar example** first if you want to see it work.
3. Read the summary. Lines are marked **Clear** (no flags), **Check** (one or two flags) or **Rewrite** (three or more). The bars show which kinds of problem your set has most.
4. Go line by line. Each flagged phrase is highlighted, with its type and the question to ask. Use the filter buttons to see only the Rewrite lines first.
5. Turn checks off under **Which checks to run** when they don't fit. For access rules ("only managers can approve"), switch off **Absolute word**, because "only" is the point there.
6. Press **Download CSV** to get one row per flag with empty **answer** and **owner** columns. Take it to the refinement session or the stakeholder, fill in the answers, then rewrite the lines. **Copy the questions** puts the same list on your clipboard for an email or a Jira comment.
7. Run the rewritten lines again. You're done when every remaining flag has an answer you can point to.

A flag is a question, not a defect. Some flags will be fine once you've asked. Read every one as a person.

## The ten checks

| Check | What it looks for | Example it flags | Question to ask |
|---|---|---|---|
| Vague word | Words with no measure behind them: quickly, easy, intuitive, robust, appropriate, real-time, many, several | "Send the confirmation quickly" | What number or observable result does this stand for, and who decides it? |
| Escape clause | Phrases that let anyone off the hook: where possible, as needed, etc., including but not limited to, TBD | "Where possible, reuse the original payment method, etc." | When exactly does it apply, and who decides? If it's open, who owns it and by when? |
| Weak verb | should, may, could, support, handle, allow for | "The system should log every change" | Mandatory or optional? Say what must happen. |
| And/or | "and/or" and word/word slashes | "View and/or download the history" | Both, either, or exactly one? |
| Unclear boundary | over, under, more than, within, up to, before, after + a number | "Refunds over $200" | Is the boundary value itself included? Write the exact-limit test. |
| Time without a zone or calendar | 5 PM, midnight, end of day, business days, daily, monthly | "Processed within 2 business days" | Which time zone and which calendar (holidays, fiscal vs calendar month)? |
| Absolute word | all, every, always, never, only, none, 100% | "Every request is logged" | Really no exceptions? Name one case that might break it, and how it will be tested. |
| Comparison with no baseline | faster, better, improved, increased, reduced | "Load faster than the current page" | Compared with what number, by how much, measured how? |
| No actor | Passive voice with no "by": is reviewed, are processed, be sent | "Requests are reviewed and approved" | Who or what does it: a user, the system, a named job? |
| Several requirements in one | More than one shall / must / will / should in a line | "Must never refund and must log every decision" | Split it so each line can pass or fail on its own. |

Phrases with an explicit edge, like "$500.00 or more", "no more than 15 minutes" or "at least 3", aren't flagged as boundaries.

## Filled example: the Northstar returns portal

Northstar Systems is a fictional client. These are the ten lines in the tool's example, with what the checker reports.

| # | Requirement | Verdict | Flags |
|---|---|---|---|
| 1 | The system should send the refund confirmation email quickly. | Check | Weak verb "should"; vague word "quickly" |
| 2 | Refunds over $200 need manager approval. | Check | Unclear boundary "over $200" |
| 3 | Refund requests are reviewed and approved within 2 business days. | Rewrite | No actor "are reviewed"; unclear boundary "within 2"; time without a zone or calendar "business days" |
| 4 | The agent must never issue a refund and must log every decision. | Rewrite | Several requirements in one (2 obligations); absolute words "never", "every" |
| 5 | Customers can view their refund history and/or download it as a PDF. | Check | And/or |
| 6 | The returns page shall load faster than the current page. | Check | Comparison with no baseline "faster" |
| 7 | Returns received after 5 PM are processed the next day. | Check | Unclear boundary "after 5"; no actor "are processed" |
| 8 | Where possible, the system will reuse the original payment method, etc. | Check | Escape clauses "Where possible", "etc" |
| 9 | A customer can request a refund for an order delivered in the last 30 days, counted from the delivery date in the customer's time zone. | Clear | none |
| 10 | When a customer submits a refund of $200.00 or more, the system assigns it to the returns manager queue no more than 15 minutes later. | Clear | none |

Totals: 10 lines, 15 flags, 2 Clear, 6 Check, 2 Rewrite.

Here's how three of those lines read after the questions were answered (the answers are fictional too):

| Before | Question asked | After |
|---|---|---|
| Refunds over $200 need manager approval. | Is $200.00 included? Before or after tax? Per refund or per order? | When the refunds on one order reach $200.00 or more before tax, the system sends the next refund on that order to the returns manager queue for approval. |
| Refund requests are reviewed and approved within 2 business days. | Who reviews? Which calendar? What starts the clock? | A returns agent approves or rejects each refund request no later than the end of the second business day (US Eastern, Northstar holiday calendar) after the customer submits the request. |
| The agent must never issue a refund and must log every decision. | Two rules in one line; does "never" include store credit? | (a) The agent cannot call the refund payment API. (b) The system records each agent decision with request ID, decision, reason and time. |

Notice the first rewrite: "$200.00 or more" leaves no doubt about the edge, and the line now names the scope (per order, before tax). That's the part a rule engine or an AI agent would otherwise guess. The second rewrite still gets one calendar flag, because the checker sees "business day" and can't read the bracket that answers it. That's a flag you can close with a note in the CSV.

## What the checker can't do

- It reads word patterns. It doesn't understand your domain, so it can't tell a deliberate "only" from a careless one, or know that "the system" is obviously the actor in a given line.
- It misses vagueness it has no pattern for. "As soon as it exists" passes. A person still has to read the line.
- It counts a requirement plus its fit criterion ("must be readable. 90% of viewers must...") as two obligations.
- It's English only.

In a hand check of 30 randomly picked flagged requirements from the public dataset, 25 had at least one flag a reviewer should raise. So expect about one flagged line in six to need no change.

## The data behind it

The figures above come from running this exact rule engine over the tera-PROMISE NFR dataset: 625 labelled natural-language requirements (255 functional, 370 non-functional) from 15 software projects, collected for the PROMISE Software Engineering Repository (Sayyad Shirabad and Menzies, 2005) and widely used in requirements research. A public copy is in [AleksandarMitrevski/se-requirements-classification](https://github.com/AleksandarMitrevski/se-requirements-classification) (file `1-exploratory-analysis/data/nfr.csv`). Results: 364 of 625 (58.2%) got at least one flag; 65 (10.4%) had a vague word or escape clause; non-functional requirements were flagged far more often (275 of 370, 74.3%) than functional ones (89 of 255, 34.9%). The dataset is older and research-collected, so treat it as a sample of how requirements get written, not as a benchmark.

## Privacy

Everything happens in the page. There are no external scripts, fonts, trackers or network calls, so you can use it on confidential requirements and with your network switched off. Nothing is saved after you close the tab.

## Files

- `index.html`: the whole tool in one file (HTML, CSS and JavaScript inline). Copy it anywhere.

## About the author

Made by Prachit Parikh, business analyst. More at https://prachitparikh.github.io and https://www.youtube.com/@PrachitParikh1
