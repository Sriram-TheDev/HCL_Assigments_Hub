# Question 20: Release Week: Feature Branch to Production

git switch -c feature/invoice

git add invoice.c

git commit -m "Add invoice generation"

git fetch origin

git merge origin/main

(Resolve conflict in invoice.c by keeping both changes and removing conflict markers)

git add invoice.c

git commit --no-edit

git push -u origin feature/invoice

git switch main

git merge --no-ff feature/invoice

git push origin main

git branch -d feature/invoice

git push origin --delete feature/invoice
