# 08 · Contractor discrepancy check

**Before:** The contractor tracking sheet and the e-signature platform drifted apart, and a person had to compare them by hand to catch it.

**After:** Every 15 minutes the flow compares the platform with the tracking sheet. A spreadsheet script decides what does not match. When something new turns up, the owner gets one email that lists it. Problems the owner has already seen are not sent again.

```mermaid
flowchart TD
    A[Every 15 minutes] --> B[Read all pages of packets:<br/>id, name, status, folder, update time]
    B --> C[Script: which rows need<br/>their W-9 read? up to 25]
    C --> D[For each row]
    D --> E[Get the packet]
    E --> F{Has a W-9?}
    F -- yes --> G[Read the W-9 answers]
    G --> H[Script: map the form boxes<br/>to named fields]
    H --> D
    F -- no --> D
    D --> I[Script: compare packets, W-9s<br/>and roles with the sheet]
    I --> J{New discrepancies?}
    J -- no --> Z[Stop]
    J -- yes --> K[One email with the list]
```

## How it works

**The script owns the rules.** All the checks live in one TypeScript spreadsheet script with three phases: `w9list` (which rows to read), `w9boxes` (map W-9 form boxes to names) and `check` (compare and report). The flow only fetches data and passes it in. The rules can change without touching the flow.

**Reading is capped.** Reading a W-9 is the slow part. The script asks for at most 25 rows per run, so each run stays short. The rest are read on the next runs.

**New problems only.** The script reports how many items are new. The email goes out only when that count is above zero, so a known problem does not send an email every 15 minutes.

**The email is built by the script.** The script returns the count and a ready HTML list. The flow sends it as is.

**Test runs are labeled.** A `dry` parameter is passed to the script and puts `(TEST)` in the email subject.

## Parts, by role
E-signature platform API · cloud spreadsheet and spreadsheet script (TypeScript) · email · scheduled flow
