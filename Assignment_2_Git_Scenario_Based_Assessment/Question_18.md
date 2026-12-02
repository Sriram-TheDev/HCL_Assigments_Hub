# Question 18: Conflict in the Middle of a Rebase

Resolved line in pricing.c:
#define DISCOUNT_RATE 15

git add pricing.c

git rebase --continue

Abort command (if cancelling):
git rebase --abort
