# Question 7: Keeping Passwords and Build Files Out of Git

.gitignore:
config.env
build/
*.log
!audit.log

git status

git add .

git commit -m "Add source files and gitignore"
