# 06 · Contractor packet sync

**Before:** Each signed contractor packet (contract, W-9, ACH form, photo release) came back from the e-signature platform. A person downloaded every document, saved each one to the role's folder, typed the payee's name and address into the payment sheet and kept track of which packets were done.

**After:** The flow runs every 5 minutes. It finds packets that were completed since the last run. It files every document in the correct role folder, saves the full packet, reads the W-9 and ACH answers into a new payment row and logs the packet as done. If a contractor signs a second, corrected packet, only the newest one stays on the sheet.

```mermaid
flowchart TD
    A[Every 5 minutes] --> B[Read the log: which packets are done?]
    B --> C[Read all pages of packets]
    C --> D[Keep completed packets<br/>for a known role]
    D --> E{New packets?}
    E -- no --> Z[Stop]
    E -- yes --> F[One heads-up email<br/>with the roles in this batch]
    F --> G[For each new packet]
    G --> H{A newer copy<br/>for the same person?}
    H -- yes --> I[Log it as superseded]
    H -- no --> J[Save each document<br/>to its role folder]
    J --> K[Save the full packet]
    K --> L[Read W-9 and ACH answers<br/>into a payment row]
    L --> M[Log it as added]
    M --> N[Remove any older copy's row<br/>and mark it superseded]
    G -. step fails .-> P[Log it as needs a look<br/>and email the owner]
    D --> Q[Single documents sent<br/>outside a packet]
    Q --> R[Sort by kind: contract,<br/>W-9, ACH or other]
    R --> S[Save, add a row, log it]
```

## How it works

**The log is the memory.** The flow reads its own log first and drops every packet it has already handled. Most runs find nothing new and end there in under a minute.

**The role decides the folder.** A lookup table maps each signing folder to a role and its subfolders. When the folder name is not in the table, the flow works out the role from the packet name, for example a batch number or a role keyword. A new role needs one table entry, not a new branch.

**Re-sends replace, not duplicate.** A contractor sometimes signs a corrected packet. The flow compares packets with the same name by their update time. It files only the newest one. When the newest arrives after an older one was already added, the flow deletes the old payment row and marks it superseded in the log.

**W-9 answers become a payment row.** The flow reads the form fields from the signed W-9 and ACH documents. It splits the city, state and ZIP line into separate columns. The finance team gets a row they can pay from without opening the PDF.

**Documents outside a packet are caught too.** Some contracts, W-9s and ACH forms are sent on their own. A second pass finds completed single documents for the roles that use them, skips any document that belongs to a packet, sorts it by kind from its name, and files and logs it the same way.

**One bad packet does not stop the run.** Each packet runs inside its own scope. If a step fails, a safety-net scope logs the packet as "needs a look" and emails the owner. The next packet carries on.

**Tests stay small.** One parameter limits a run to a list of packet ids, so a change can be tested on one packet against live data.

## Parts, by role
E-signature platform API · document library · cloud spreadsheet for the payment sheet and the log · email · scheduled flow
