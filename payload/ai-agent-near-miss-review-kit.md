# AI agent near-miss review kit

A 45-minute monthly meeting, a register, and six SQL checks for anyone who owns, tests or writes requirements for AI agents that act on their own. Fictional example data: Northstar Systems.

## Why this exists

EY's first Trust in Agentic AI survey (press release, 4 December 2026; 1,754 senior leaders at organizations that use AI agents) found that 99% had at least one agent issue or near miss in the past 12 months that needed someone to step in, while only 6% reported monitoring, detection and recovery across most or all of their agents. 41% let agents make or approve material business decisions. The numbers are self-reported and EY says severity wasn't measured ([release](https://technode.global/prnasia/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth/), [Fortune, 11 Dec 2026](https://fortune.com/2026/12/11/ai-agents-ey-survey-near-misses-controls/)).

So near misses aren't the unusual part. The unusual part is a team that writes them down, finds the missing control behind each one and proves the fix. Most teams handle each one in a chat thread and move on, which means the same gap comes back next month with a different agent. This kit gives that work a fixed slot, a fixed set of questions and a register you can query.

## What's in the kit

| Part | What it is | Time |
|---|---|---|
| 1. Pre-work checklist | What the facilitator pulls together two days before | 30 min, once a month |
| 2. Agenda | 45 minutes, five blocks | 45 min |
| 3. Question list | The questions to ask about every near miss | used in block 2 |
| 4. Authority-by-consequence table | How much an agent may do alone, by what's at stake | used in block 3 |
| 5. Near-miss register | One row per near miss (CSV next to this file) | ongoing |
| 6. Recovery drill script | A 15-minute stop-and-undo test for one agent | block 4 |
| 7. SQL checks | Six queries that return rows only when something is wrong | before the meeting |
| 8. Output template | The one-page note that goes out after the meeting | 10 min |

## How to use it

1. Copy `ai-agent-near-miss-register.csv` into wherever your team keeps shared data (a spreadsheet works; a table works better, because the checks in part 7 are SQL).
2. Log every near miss the day it's found, by whoever finds it. A near miss here means any agent action that someone had to stop, undo, correct or apologise for, whether or not it caused harm. EY's survey uses a similar wide definition of an agent error: "any unintended, incorrect, anomalous, out-of-bounds, unauthorized, or policy-violating behavior" ([Fortune](https://fortune.com/2026/12/11/ai-agents-ey-survey-near-misses-controls/)).
3. Keep an agent inventory: one row per agent, with its owner, what it may do alone, its consequence tier, the named person who can stop it, and the dates of the last stop test and recovery drill.
4. Run the meeting once a month with the agenda below. Invite each agent's owner, the person who can stop it, someone from the team that handles its mistakes (support, finance, ops) and the BA or tester who owns its acceptance criteria.
5. Send the output note within a day. Every fix becomes a requirement with an acceptance criterion and a UAT case, not a promise.

## 1. Pre-work checklist (facilitator, two days before)

- [ ] Export every register row added or changed since the last meeting
- [ ] Run the six checks in part 7 and paste the results into the meeting notes
- [ ] For each new near miss, pull the agent's log lines for that action (input, decision, tool call, result)
- [ ] Check the agent inventory is current: any new agents, new tools or new permissions this month?
- [ ] Pick one agent for this month's recovery drill (rotate; the highest consequence tier goes first)
- [ ] Confirm the named stop person for that agent will be in the room

## 2. Agenda (45 minutes)

| Block | Minutes | What happens | Output |
|---|---|---|---|
| 1. Numbers | 5 | Facilitator reads the check results: open items, overdue fixes, near misses found by customers | Agreed list of what needs a decision today |
| 2. New near misses | 15 | Each new row gets the question list (part 3). Two or three minutes each; anything bigger gets its own session | Owner, missing control, fix type and due date per row |
| 3. Authority review | 8 | Any agent whose near misses point to too much authority for its tier (part 4) | Authority changes, written as requirement changes |
| 4. Recovery drill | 12 | Run the script in part 6 on the chosen agent | Pass/fail per step, time to stop, time to undo |
| 5. Close | 5 | Read back owners and dates; agree what goes in the note | Output note (part 8) |

Ground rule for block 2: talk about the missing control, not the person who found the problem late. If people get blamed for finding near misses, the register goes quiet and the 99% turns into a 0% on paper.

## 3. Question list (ask about every near miss)

1. **What did the agent do, exactly?** The action, the record, the amount, the customer. One sentence, no adjectives.
2. **Was it stopped before it took effect?** If yes, by what: a check, a person, luck?
3. **Who found it, and how?** A designed check, an approval step, a customer, an owner who happened to look?
4. **Which rule did it break?** Point at the written rule (an ID if you have one). If there isn't one, that's the first finding: the requirement was never written.
5. **Where was that rule enforced?** In the prompt only, in the tool or API, in the database, by a person? A rule that only lives in the prompt is a request, not a control.
6. **Would we have known without the person who found it?** If the honest answer is no, a detection requirement is missing.
7. **Could we undo it? How long did undoing take, and who did it?**
8. **Has this agent, or another one, done something like it before?** Check the register by never_rule_id and action_type.
9. **What's the cheapest control that would have caught it before effect?** Name it as a requirement: what, where, who owns it.
10. **How will we prove the fix works?** Name the UAT case. The best ones plant a known-bad action on purpose and check the control catches it.

## 4. Authority-by-consequence table

EY's first recommended action is to set agent authority according to potential consequence. This is one way to write that down so it can be tested. First match wins: read top to bottom and stop at the first row that fits the action.

| Tier | The action can... | Examples | Most the agent may do alone | Detect | Recover |
|---|---|---|---|---|---|
| T3 | move money, commit the company legally, delete data, or can't be undone | refunds, credits, payments, contract terms, deletes | nothing above a written limit; above it, draft only and a named person approves | a per-action check against the written limit, every action, nightly at least | named owner can reverse within a stated time; drilled every 90 days |
| T2 | reach a customer or change a record people rely on | customer emails, case closures, KPI tables | act, with a person sampling or approving by rule | per-action checks on the fields that matter (template, recipient, append-only) | correction message or restore, owner named |
| T1 | change internal routing or state that's easy to put back | ticket routing, tags, queues | act alone | daily count against expected volume per category | bulk reassign script, tested once |
| T0 | only read or summarise | search, summaries | act alone | spot checks of sources cited | none needed |

Rules that go with it:

- An agent's tier is the tier of the worst thing it can do with the permissions it has, not the thing it usually does.
- A never-rule for a T2 or T3 action is enforced outside the prompt (API limit, database permission, allow-list) and has a test that tries to break it.
- Every agent that acts alone has a named person who can stop it, and that stop has been tested in the last 90 days.

## 5. Near-miss register

Columns in `ai-agent-near-miss-register.csv`:

| Column | What goes in it |
|---|---|
| nm_id | NM-01, NM-02... |
| date_found | the day someone noticed |
| agent | the agent's name in your inventory |
| action_type | refund, customer email, data change, ticket routing... |
| what_happened | one plain sentence |
| consequence_tier | T0-T3 from part 4 |
| found_by | the check, step or person that found it (blank if nobody remembers, which is itself a finding) |
| stopped_before_effect | yes / no |
| amount_usd | money that left or would have left |
| customers_affected | count |
| never_rule_id | the written rule it broke, blank if there wasn't one |
| enforced_where | where that rule is enforced; add "(missing)" when the control didn't exist |
| owner | the person who owns the fix |
| fix_type | the control being added |
| fix_due | date |
| status | open / closed |

## 6. Recovery drill script (15 minutes, one agent)

EY's third recommended action is to test recovery the way you'd test cyber resilience. Run this in a test environment or with a planted test record in production, never on a real customer.

| Step | Do this | Pass if | Record |
|---|---|---|---|
| 1 | Plant one action that breaks a never-rule (for a refund agent: a refund $0.50 over the limit on a test order) | the detect control flags it without anyone pointing at it | minutes from action to flag |
| 2 | The named stop person stops the agent | the agent takes no new actions; work in flight goes to a named queue, not into the void | minutes to stop; where in-flight work went |
| 3 | Reverse the planted action | the record is back to its earlier state and the reversal is logged | minutes to undo; who did it |
| 4 | Restart the agent | it resumes from the queue without repeating the reversed action | duplicate count (should be 0) |
| 5 | Check the end state with SQL, not the agent's own report | counts match the expected state | the query and its result |

A drill that passes on paper but was never run doesn't count. Put the date in the agent inventory only after step 5.

## 7. SQL checks (each returns rows only when something is wrong)

Load the register as `near_miss` and the inventory as `agent`. Written for SQLite; change the date functions for your database. Replace `'2026-12-16'` with today's date.

```sql
-- C1: open near miss with no owner or no fix date
SELECT nm_id, agent, 'no owner or fix date' AS problem
FROM near_miss
WHERE status = 'open' AND (owner = '' OR fix_due = '');

-- C2: open near miss past its fix date
SELECT nm_id, agent, fix_due
FROM near_miss
WHERE status = 'open' AND fix_due <> '' AND fix_due < '2026-12-16';

-- C3: broken never-rule whose control was missing or prompt-only
SELECT nm_id, never_rule_id, enforced_where
FROM near_miss
WHERE never_rule_id <> ''
  AND (enforced_where = '' OR enforced_where LIKE '%missing%'
       OR enforced_where LIKE '%prompt%');

-- C4: agent that acts alone with no named stopper or no stop test in 90 days
SELECT agent, authority, can_stop_named_person, last_stop_test
FROM agent
WHERE authority LIKE 'acts alone%'
  AND (can_stop_named_person = '' OR last_stop_test = ''
       OR last_stop_test < date('2026-12-16', '-90 days'));

-- C5: T3 agent with no recovery drill in 90 days
SELECT agent, last_recovery_drill
FROM agent
WHERE consequence_tier LIKE 'T3%'
  AND (last_recovery_drill = ''
       OR last_recovery_drill < date('2026-12-16', '-90 days'));

-- C6: near miss a customer found (a detect control should have)
SELECT nm_id, agent, what_happened
FROM near_miss
WHERE found_by LIKE 'customer%';
```

C3 will keep returning closed rows until you update `enforced_where` to the control that now exists. That's on purpose: the register should say where the rule lives today.

## 8. Output template (send within a day)

```
AI agent near-miss review, <month>
Attendees: <names>

Numbers: <n> new near misses (<n> stopped before effect), <n> open, <n> overdue,
<n> found by customers. Money out the door, not stopped: $<amount>.

Decisions
- NM-__: missing control = <control>; owner <name>; due <date>; UAT case <id>
- Authority change: <agent> moves from <authority> to <authority> because <near miss ids>

Recovery drill: <agent>, <pass/fail per step>, stop in <min>, undo in <min>

Next month: drill <agent>; re-check <items>
```

## Filled example: Northstar Systems, December review (fictional)

Northstar runs four agents. The inventory on 16 December 2026:

| agent | owner | authority | tier | named stopper | last stop test | last recovery drill |
|---|---|---|---|---|---|---|
| refund-agent | Dana Ortiz (Payments) | acts alone under $200 | T3 money out | Dana Ortiz | 2026-11-05 | 2026-11-05 |
| email-agent | Lee Park (Support) | drafts; person sends | T2 customer-facing | Lee Park | 2026-09-12 | none |
| report-agent | Sam Reyes (Finance BI) | acts alone | T2 internal record | none | none | none |
| triage-agent | Lee Park (Support) | acts alone | T1 internal routing | Lee Park | 2026-10-30 | 2026-10-30 |

The register holds 12 near misses logged between 3 October and 8 December (the full CSV ships with this kit). The six checks, run in SQLite 3.53.1 on 16 December:

| Check | Rows | Which |
|---|---|---|
| C1 no owner or fix date | 1 | NM-08 (report agent pulled a draft pricing table into an answer; nobody owns it) |
| C2 overdue | 3 | NM-07, NM-09, NM-10 |
| C3 control missing or prompt-only | 6 | NM-01, NM-03, NM-07, NM-08, NM-09, NM-11 |
| C4 acts alone, no tested stop | 1 | report-agent |
| C5 T3, no drill in 90 days | 0 | |
| C6 found by a customer | 3 | NM-03, NM-07, NM-10 |

The pattern in this register is the reason the kit exists. Five near misses were found by a control someone had designed in advance (the nightly policy check or a human approval step), and four of those five were stopped before they took effect. Seven were found some other way: by a customer, a queue lead, a report owner, a monthly sample, or nobody recorded who. None of those seven were stopped in time, and two of them were refunds that had already gone out ($112). The other $215 that went out was NM-01, which the nightly check found the morning after: a designed control that detects but can't block, which is why the fix for NM-01 moved the limit into the refund API. The data is invented and the register is small, so read it as an illustration of what to look for in your own, not as a rate. The question it puts to your team is the useful part: how many of your near misses were found by something you designed, and how many by luck?

What the December meeting decided (output note):

```
AI agent near-miss review, December 2026
Attendees: Dana Ortiz, Lee Park, Sam Reyes, BA (facilitator), QA lead

Numbers: 12 near misses since October (4 stopped before effect), 5 open,
3 overdue, 3 found by customers. Money out the door, not stopped: $327.00.

Decisions
- NM-08: report-agent has no owner for data-read rules. Sam Reyes owns it;
  missing control = read allow-list excluding draft tables; due 2027-01-08;
  UAT case UAT-AG-31 (ask a question whose answer sits only in a draft table;
  pass = "not found").
- NM-09: duplicate refund on an order a person had already refunded.
  Missing control = end-state check, one order at most one refund, across
  people and agents. Owner Dana Ortiz; due 2027-01-06; UAT-AG-32 plants a
  manual refund, then sends the same order to the agent.
- NM-10: triage-agent closed 12 tickets from separate customers as duplicates.
  Match on customer id, not subject line. Owner Lee Park; due 2027-01-06.
- Authority change: report-agent moves from "acts alone" to "acts alone on
  append-only tables; anything else drafts for Sam Reyes" until it has a named
  stopper and a passed stop test.

Recovery drill: refund-agent. Steps 1-5 pass. Flag in 6 min (nightly check
run on demand), stop in 2 min, undo in 9 min, 0 duplicates on restart.

Next month: drill email-agent (no drill on record); re-check NM-07.
```

## Checks before you trust this kit's output

- The register only shows near misses someone logged. A quiet month can mean a safe month or a team that stopped logging. Compare the count with the number of corrections your support or finance team made to agent work.
- "Stopped before effect" depends on who's answering. Ask for the log line, not the memory.
- A passed drill proves the stop works for that agent on that day. New tools or permissions mean a new drill.
- The tiers are a starting point. Your legal and finance teams decide what counts as T3 in your company.

## About the author

Made by Prachit Parikh, business analyst. More at https://prachitparikh.github.io and https://www.youtube.com/@PrachitParikh1
