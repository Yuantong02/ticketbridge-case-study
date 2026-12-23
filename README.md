# TicketBridge — Product Strategy & Evaluation

Atlassian Codegeist 2026 · Yuantong Wu and Safdar Hameed

[Watch the demo](https://youtu.be/7lkFO6rxVBk) · [Team implementation](https://github.com/safdarHameed/ticket-bridge)

## The problem

When a customer reports a bug, engineering may already be tracking it in Jira. A support agent still has to translate the report into search terms, scan similar issues, and work out which one describes the same failure. “CSV export” can describe a download that never starts or a file that downloads successfully but contains garbled text.

## My role and product decisions

I brought the team together and led product direction. I turned our early brainstorming into a focused workflow: read a support report in Jira, rank candidate engineering issues, and explain the best match. I defined the expected behavior, broke the work into deliverables, and coordinated testing, the demo, and submission. Safdar implemented the Forge app and Jira matching workflow.

We focused the demo on live issue retrieval, ranking, and explanation. The submitted build showed prototype actions for linking and commenting.

## Evaluation design

I created three Jira issues with deliberately overlapping wording:

| Issue | Role | Distinguishing evidence |
| --- | --- | --- |
| SCRUM-3 | Simulated customer report | CSV downloads, but names such as José appear garbled in Excel. |
| SCRUM-4 | Expected match | Accented characters display incorrectly in an exported CSV. |
| SCRUM-5 | Similar-looking candidate | Clicking Export CSV never starts a download. |

I defined success as ranking SCRUM-4 above SCRUM-5 and explaining the key difference: the customer already had the file, so the failure concerned its contents. In the live Jira test, TicketBridge scored SCRUM-4 at **93%** and SCRUM-5 at **4%** and gave that explanation. These percentages are the app's scores for this test case. Broader accuracy has yet to be measured.

## What shipped and what I learned

We submitted a working Jira issue panel and a recorded demo. The most useful part of the evaluation was specifying the evidence a support agent should be able to verify. To build on this, I would add ambiguous reports and no-match cases, then evaluate ranking quality and whether the app appropriately declines to recommend a match.
