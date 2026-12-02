# Question 15: Resolving a Merge Conflict in the Website Title

git merge feature/footer

git diff --name-only --diff-filter=U

Resolved line in index.html:
<title>TechSoft Student Portal</title>

git add index.html

git commit -m "Merge feature/footer into main"
