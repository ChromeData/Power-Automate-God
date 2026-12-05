# 10 · Alumni help desk triage

**Before:** Every message to the alumni network's help desk was read and handled by hand: profile corrections, new account requests, locked accounts, password resets, bug reports, deletion requests and general questions. Staff checked each person against the alumni records, typed the same replies again and again, made the profile edits and closed the tickets one at a time.

**After:** Every 15 minutes the flow pulls new tickets, sorts each one into a tracking workbook by type and checks the person against the alumni records. Simple, safe fixes happen on their own. Anything that sends a reply or creates an account waits for one approval per batch. The owner approves a whole group in one click instead of answering tickets one by one.

```mermaid
flowchart TD
    A[Every 15 minutes] --> B[Pull new help desk tickets]
    B --> C[Skip tickets already tracked]
    C --> D{What kind?}
    D -- profile change --> E[Log the old and new value]
    D -- account request --> F[Check the alumni roster, log a verdict]
    D -- anything else --> G[Score keywords into a sub-type, log it]
    E --> H[Weekdays: apply the change when<br/>exactly one account matches,<br/>add an audit note, close the ticket]
    F --> I[Daily report]
    G --> I
    I --> J[Check each person against<br/>the roster and the CRM]
    J --> K[Group by outcome:<br/>has an account, grant, turn away,<br/>needs a check, locked, reset, bug, deletion]
    K --> L[One approval per group]
    L -- approved --> M[Reply, or create the account<br/>and send a welcome]
    L -- send none --> N[Leave for a person]
    A -. any failure .-> X[Email the owner]
```

## How it works

**The workbook is the memory.** Every ticket gets one row with its type, verdict and status. The flow never picks up a ticket it has already logged, so reruns are safe.

**Sorting is explicit.** Profile changes and account requests have their own branches. Everything else is scored against keyword signals and given a sub-type (locked, reset, bug, ID check, deletion, community question). The row records why it landed there, so a wrong sort is easy to spot.

**Changes apply only on an exact match.** A name or location change goes through only when the requester matches exactly one account and the value really differs. The flow writes the change, leaves an audit note on the ticket and closes it. No match means a person looks at it.

**Two sources decide eligibility.** Account requests and access problems are checked against the alumni roster and the CRM, by email and by name. The verdict and the evidence are saved with the row.

**Batches, not tickets, need approval.** For each group the owner gets one approval that lists every ticket in it. Approve and the flow sends the matching reply to each person, or creates the accounts and sends welcomes. Choose "send none" and nothing goes out. Approvals expire, so a stale batch never fires days later.

**Re-checked right before sending.** Just before it replies, the flow re-reads each ticket. If someone already solved or closed it, the flow skips it.

**Questions get followed up.** Community questions are forwarded to the right team. The flow watches for a reply and closes the ticket once one arrives. What is still waiting appears in the report.

**Junk closes itself.** Known spam patterns and tickets that turn out to be already fixed are closed and marked, without a reply.

**Every switch is a setting.** Approvals, member messages, account requests and the community launch can each be turned on or off. Caps limit how many tickets, lookups and forwards one run handles. Reply wording lives in settings, not in the steps.

**Failures reach a person.** If the intake fails, the owner gets an email.

## Parts, by role
Help desk API · alumni network platform API · cloud spreadsheet (tracking workbook and roster) · CRM query · approvals · email · scheduled flow
