# Git Cheat Sheet — Week 4
1. git --version — check Git is installed
2. git config --global user.name "Maroun Saliba" — set your name
3. git config --global user.email "emuxhaven@gmail.com" — set your email
4. git config --list — show your settings
5. git init — turn a folder into a repo
6. git status — what has changed
7. git add <file> — stage a file
8. git commit -m "message" — save a snapshot
9. git log --oneline — one line per commit
10. git branch -m main — rename the branch
11. git branch — list branches
12. git switch -c feature — create and switch to a branch
13. git switch main — switch branches
14. git log --graph --oneline — history as a graph
15. git merge feature — merge a branch into the current one
16. git diff — show unstaged changes
17. git restore <file> — discard unstaged changes
18. git reset --soft HEAD~1 — undo the last commit, keep changes staged
19. git branch -d <branch> — delete a merged branch
20. git stash — park uncommitted changes
21. git stash list — list parked changes
22. git stash pop — bring the parked change back
23. git tag v0.1 — mark a commit with a version name
24. git tag — list tags
25. git log --oneline --decorate — show branches and tags in the log
26. git clone <source> <folder> — copy a repo
27. git remote add origin <url> — link the local repo to GitHub
28. git remote -v — show the remote address
29. git push -u origin main — push and set the tracking link
30. git pull — fetch and fast-forward main with the merged PR
31. git push -u origin <branch> — push a new branch and set its tracking
32. git clone https://github.com/<user>/<repo>.git <folder> — clone a repo from GitHub
33. rm -rf <folder> — delete a whole folder tree, no undo
34. git log --oneline | nl — numbered commit list
