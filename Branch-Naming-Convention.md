# Branch Naming Convention
## Basic Rules
1. Use Lowercase Alphanumerics, Hyphens, and Dots: Always use lowercase letters (a-z), numbers (0-9), and hyphens(-) to separate words. Avoid special characters, underscores, or spaces.
2. No Consecutive, Leading, or Trailing Hyphens or Dots: Ensure that hyphens and dots do not appear consecutively (e.g., feature/new--login, release/v1.-2.0), nor at the start or end of the description (e.g., feature/-new-login, release/v1.2.0.).
3. Keep It Clear and Concise: The branch name should be descriptive yet concise, clearly indicating the purpose of the work.
## Branch Naming Prefixes
|Branch Type|Branch Prefix|Example|
|-|-|-|
|Feature Branch|feature/|feature/dashboard-student|
|Bugfix Branch|bugfix/|bugfix/fix-navbar|
|Hotfix Branch|hotfix/|hotfix/broken-ui|
|Test|test/|test/cypress-init|
|Release Branch|release/|release/v.1.0.0|
|Documentation Branch|docs/|docs/installation-guide|
|Refactoring Branch|refactor/|refactor/iteration-x|
|Miscellaneous|None|initialize|
## References
https://conventional-branch.github.io/