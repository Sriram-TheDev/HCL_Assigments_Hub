# Question 10: Fixing the Last Commit Before Pushing

git add login.css

git commit --amend -m "Add login page"

git log --oneline

Why not on a pushed shared branch: Amending rewrites commit history by creating a new commit hash, which causes history divergence and merge conflicts for teammates who have already pulled the original commit.
