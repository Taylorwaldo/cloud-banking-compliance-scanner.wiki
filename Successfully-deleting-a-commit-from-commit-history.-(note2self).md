### On October 2, 2025, I removed a sensitive commit from this repository.

Why:
- The commit contained information that shouldn’t be public (e.g., partial AWS credentials in the workflow file).

How:
1. Reset the branch to a commit before the sensitive one.
2. Cherry-picked subsequent commits to preserve useful changes.
3. Resolved merge conflicts manually.
4. Force-pushed the cleaned branch to GitHub to update the public repo.

Result:
- The sensitive commit is no longer visible locally or on GitHub.
- The repository history is now clean and safe to share.







### Step 1: Commands I used

-git checkout main
-git fetch origin
-git log --oneline --graph --decorate --all  # to see commits

### Reset local branch to the commit just before the one we want to delete

git reset --hard *******

### Cherry-pick the commit I wanted to keep (*******)

git cherry-pick *******

### Open file

nano .github/workflows/compliance-scan.yml

### Stage the resolved file and continue cherry-pick
- git add .github/workflows/compliance-scan.yml
- git cherry-pick --continue


### Push the cleaned-up branch to GitHub (use force)
git push --force origin main