# Session 2 Reflection

## Q1. How do Issues and pull requests support change control?

Issue #1 explained the purpose of the task and its required checklist, while pull request #2 documented the changes, review and merge process. The `Closes #1` keyword linked the pull request to the Issue. My review comment helped me identify that the Merge result field needed improvement. I added a hint to that field to address the feedback before completing the merge.

## Q2. Why did the conflict happen, and how could a team reduce such conflicts?

Both branches started from commit `e5c64d2` and modified the same line, resulting in a merge conflict. The `branch-a` branch changed the line to "Deployment target: staging", while the `branch-b` branch changed it to "Deployment target: production". Since both branches modified the same line differently, Git could not automatically resolve the conflict. This situation could be reduced by using smaller branches, pulling changes frequently and coordinating which files each person edits.

## Q3. What would be lost without a pull request?

Without a pull request, changes could be merged without proper review. There would also be no recorded discussion or clear connection to the original Issue, increasing the risk of errors being introduced into the shared repository. A missing link to the Issue would make it difficult to understand why the changes were made months later. The Issue provides the original requirements and reasons for the changes, making it easier for developers to trace decisions and understand the project's history.
