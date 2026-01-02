The original repository contains a lot of files with the `.BAK` file extension. Evidently, these files a backup-files containing previous versions of the corresponding actual source code file (named with the same name).

Nowadays, this practice of having backup-files in the repository is arguably an anti-pattern. Using `git` developers would instead version the actual source file and let git take care of tracking the changes.

## Source code changes

As the `.BAK` files have no influence on making the source code compile they are considered redundant for this project and are deleted. Because this change is irrelevant for the build, this change is adopted into the `baseline` branch.