# Question 8: A Password Was Already Committed

git rm --cached config.env

git commit -m "Stop tracking config.env"

git push origin main

Why .gitignore alone did not work: .gitignore only prevents untracked files from being staged or tracked; it does not stop Git from tracking files that were already committed to the repository.

What Rahul should do next: Rahul must immediately rotate and change the exposed database password, because it remains visible in the earlier commit history.
