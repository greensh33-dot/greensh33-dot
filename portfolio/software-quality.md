# Software compliance and software quality assurance

My work across Bausch + Lomb and Nutra/IVC included software change control, regression test review, qualification protocols, and validation summaries. Three examples show how I used that evidence to judge whether a change was ready for its next step.

## Validation work by discipline

At Nutra/IVC, I authored the 401 requests and changes in the original two-site validation register. A separate review of retained test plans identified at least 267 distinct request IDs for which a plan names me as its initial author.

The first column counts register entries by primary discipline. The second counts each request ID once, even if I authored several plans for it. One request ID spanning two disciplines has its own row in the plan review. Execution and approval are documented separately for individual changes.

| Discipline | Requests and changes authored | Request IDs with documented test-plan authorship |
| --- | ---: | ---: |
| Manufacturing operations | 134 | 90 |
| Laboratory and QC | 63 | 35 |
| Supply chain and materials | 45 | 36 |
| Product and specification management | 42 | 30 |
| Discipline undetermined | 34 | 21 |
| Packaging and labeling | 24 | 16 |
| Quality systems and compliance | 23 | 16 |
| IT and business systems | 15 | 9 |
| Engineering, facilities and safety | 13 | 10 |
| Training and qualification | 8 | 3 |
| Cross-discipline (product and manufacturing) | — | 1 |
| **Total** | **401** | **267** |

[Inspect the receiving-rule validation matrix](receiving-rule.md)

## Training records after an interrupted session

At Bausch + Lomb, an interrupted verification session could leave a duplicate incomplete training record. I worked on the training system as a developer and SQA specialist and authored the release validation report. The acceptance check was specific: interrupt the workflow and verify that it records the incomplete verification once.

The system owner executed the change tests. My report documented successful results across three change requests and concluded that the release was ready for production. The retained copy does not establish a deployment date.

## Qualifying a manufacturing workbook

At Nutra/IVC, I authored the protocol and summary for a batch-record workbook. I specified checks for inputs, calculated outputs and the prompt that told a user when to retest. A designated business user executed the tests. The summary recorded passing results. Testing the prompt mattered because the workbook guided the user's next action as well as calculating a value.

## Reviewing a regulated complaint workflow

For an electronic quality management system change, the vendor programmed the complaint form and business users exercised the workflow. I authored the validation summary and signed it after testing alongside IT and Quality. That signed record establishes my role in validation review and approval.

## Applying the same judgment to modernization

Later, as CI Manager, I personally demonstrated a skipped operator step during local testing of an agent-assisted rewrite. The public replay lets you repeat the same action before and after the repair. It uses synthetic records and shows the locally verified behavior. [Replay the acceptance check](https://greensh33-dot.github.io/manufacturing-operations-analytics/workflow.html)

[Project management](project-management.md) · [Back to my portfolio](https://github.com/greensh33-dot)
