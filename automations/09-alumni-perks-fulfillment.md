# 09 · Alumni perks fulfillment

**Before:** Alumni asked for partner perks (discount codes, free passes, memberships) by email. Staff checked each person against the alumni records, looked up which perks were still available, copied the codes and redemption steps into an email and kept a count of what was left.

**After:** Alumni fill out one request form and pick the perks they want. The flow checks that they are eligible, finds which of their picks are still available, sends one branded email with every code and its redemption steps, logs the request and counts down the stock. People who are not eligible get a polite reply. Every outcome is logged.

```mermaid
flowchart TD
    A[Request form submitted] --> B{Confirmed they are an alum<br/>and accepted the terms?}
    B -- no --> N[Send the not-eligible email and log it]
    B -- yes --> C[Look up the email in<br/>the alumni records]
    C --> D{Found?}
    D -- no --> N
    D -- yes --> E[Read the perk catalog<br/>and this person's past requests]
    E --> F[Keep picks that are in stock,<br/>not expired and not claimed before]
    F --> G{Anything to send?}
    G -- yes --> H[One email with every code<br/>and how to redeem it]
    H --> I[Log the request]
    I --> J[Count down each perk's stock]
    G -- no --> K[Log it and tell the owner]
    A -. any failure .-> L[Email the owner]
```

## How it works

**Two checks for eligibility.** The form asks the person to confirm they are an alum and to accept the terms. The flow then looks up their email, and their alternate email, in the alumni records. Both must pass before any code goes out.

**The catalog is a list, not code.** Perks live in a list with title, partner, code, redemption steps, expiration date and quantity. Staff add or retire perks in the list. The flow never changes.

**Each perk goes out once.** The flow reads the person's past requests and drops any perk they already claimed. It also drops expired perks and perks with no stock left. The email lists only what the person can use.

**Stock counts down.** After a send, the flow lowers the quantity of each perk that has a limit. Perks without a limit stay unlimited.

**Nothing goes out by accident.** With `LiveMode` off, every email goes to the owner, with a banner that shows who would get it. A second switch checks against a list of test alumni instead of the real records.

**Status:** In testing. `LiveMode` is off, so no alum gets an email yet.

**Test runs report to GitHub.** When a test submission uses a plus-addressed `example.com` email, the flow opens a GitHub issue at each stage: received, eligibility result, email sent, done. Each issue links to its run. A whole test pass reads as a timeline of issues, and a stage that never shows up points straight to the failed step.

**Failures reach a person.** If the main scope fails, the owner gets an email.

## Parts, by role
Online form · CRM query · lists for the perk catalog and the request log · email · GitHub issues for test progress · event-triggered flow
