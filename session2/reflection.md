# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?
An Issue records why a change is needed, what the expected result is and how to check it (acceptance criteria). The pull request contains the actual change from a branch and allows it to be reviewed before it reaches main. By writing Closes #1 in pull request #2 and refs #1 in my commit messages, the change is linked to its reason, and the issue closed automatically when the pull request was merged. This means anyone can trace a change from the request, to the code, to the review and the merge.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
The conflict happened because branch-a and branch-b were both created from the same commit and both changed the same line of session2/conflict-demo.md in different ways (staging and production). Git could merge branch-a, but when merging branch-b it could not decide which line was correct, so I had to choose the final content myself. A team can reduce conflicts by pulling often, keeping branches small and short-lived, merging changes quickly, and communicating so that two people do not edit the same lines at the same time.

## Q3. What would be lost if people merged straight into main without a pull request?
Without a pull request there would be no review, so mistakes like the extra backslash in my template could go straight into main. There would also be no discussion record and no link between the change and its Issue, so it would be harder to know why a change was made. Main could break more easily because nobody checks the change first. The history would show what changed, but not the reason or who approved it.
