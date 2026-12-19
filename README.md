# repository-workflow-task

DevOps internship task demonstrating a protected GitHub repository workflow, controlled release path ("dev" -> "main") and data validation checks.

## Repository Structure
1)practice-data.csv       :Original reference dataset (kept unmodified).
2)working-data.csv        :Validated working dataset promoted to "main".
3)data-dictionary.csv     : Schema and field definitions for the dataset.
4)workflow-diagram.png    : Visual diagram of the 4-stage repository release workflow.
5)validation-template.csv : Validation test execution log ("T01"–"T03").
6)evidence                :Screenshots proving branch protection and validation test execution.

## Workflow Summary
1) All edits and data updates are committed to the "dev" branch.
2) Changes are reviewed via Pull Request ("base: main"<- "compare: dev") against "data-dictionary.csv".
3) Direct commits to "main" are blocked by the "protect-main" branch ruleset.
