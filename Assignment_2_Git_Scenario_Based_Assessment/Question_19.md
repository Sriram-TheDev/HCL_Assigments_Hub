# Question 19: Merge or Rebase on a Shared Branch?

Decision: Merge main into feature/api instead of rebasing. Because feature/api is already pushed and teammates Arun and Kavya are actively committing to it, rebasing and force-pushing would rewrite shared history and cause conflicts for them. Merging preserves existing commits safely.

git fetch origin

git merge origin/main

git push origin feature/api
