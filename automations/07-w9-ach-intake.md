# 07 · W-9 and ACH intake

**Before:** Vendors sent their W-9 (and sometimes ACH banking form) through an online form. Each submission arrived as an email with a PDF. Someone in finance saved the PDF, renamed it to the house format, filed it in the W-9 folder, filed a copy in the ACH folder when needed and deleted the email.

**After:** The flow fires when one of these emails arrives. It reads the vendor's name and request type from the subject line, files the PDF under the standard name in the correct folder or folders, and deletes the email. Emails it cannot read stay in the inbox for a person.

```mermaid
flowchart TD
    A[New form email arrives] --> B[Read the subject:<br/>vendor name and request type]
    B --> C{PDF attached and<br/>subject in the expected format?}
    C -- no --> X[Stop and leave the email<br/>in the inbox]
    C -- yes --> D{Same vendor's W-9 already filed<br/>by the e-signature flow recently?}
    D -- yes --> G[Skip, it is a duplicate]
    D -- no --> E[Save as Name_W9_Vendor ID.pdf]
    E --> F{ACH requested too?}
    F -- yes --> H[Save as Name_ACH_Vendor ID.pdf]
    F -- no --> G
    H --> G
    G --> I[Delete the email]
```

## How it works

**The subject line is the data.** The form sends a subject with three parts separated by `|`. The flow splits it. The second part is the vendor's name. If the third part mentions ACH, an ACH copy is filed too.

**File names are safe and consistent.** The flow strips the characters that the document library does not accept, then builds `Name_W9_Vendor ID.pdf` and `Name_ACH_Vendor ID.pdf`. Finance can find any vendor by name.

**Nothing gets overwritten.** Before it saves, the flow lists the folder. If a file with the same name exists, the new copy gets a date and time suffix instead of replacing it.

**Two intake paths, one copy.** Some vendors also sign a W-9 through the e-signature process, and that copy is saved to the same folder by its own account. The intake flow looks for a W-9 that this account saved for the same name within a set number of days. If it finds one, it skips the save, so finance does not get two copies.

**Bad input fails loudly.** No PDF, or a subject in an unexpected format, ends the run as failed with a clear reason and leaves the email in the inbox. Nothing is lost and the failure shows in the run history.

**The inbox stays clean.** Only after the files are saved does the flow delete the email.

## Parts, by role
Mailbox trigger · document library API · online form service (sends the emails) · event-triggered flow
