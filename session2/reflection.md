\# Session 2 Reflection



\## Q1. How do Issues and pull requests together support change control?

The Issue records why a change is needed and what the acceptance criteria are. The pull request then proposes the actual change from a branch and carries the review discussion. Because the PR says "Closes #1", the reason, the change, the review and the merge are all linked together. This makes it easy to trace any change back to its reason later.



\## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The conflict happened because branch-a and branch-b both started from the same commit and changed the same line of conflict-demo.md differently. Git could not decide which version was correct, so I had to choose the final content myself. A team can reduce conflicts by pulling often, keeping branches short-lived, and agreeing on who works on which files. Communicating before editing the same part of a file also helps.



\## Q3. What would be lost if people merged straight into main without a pull request?

There would be no review, so mistakes could go into main without anyone checking them. There would also be no discussion record explaining why the change was made. It would be harder to link each change to its Issue, and main could become unstable for everyone using it.

