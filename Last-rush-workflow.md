# Last rush workflow

## 1) Branch creation

### Description

Let´s say we find a new norma issue, or a memory leak issue. Those are the steps to fix this.
1. Check if we have previous work. In this case, we will need to stash the changes.

```bash
git stash
//...[Here you can run any command]
//...[After you pushed the 2nd step, run the next command to recover the previous state]
git stash pop
```

2. Create a new branch from the `main` one by using this command:

```bash
git checkout -b fix/[insert a brief description here]
```

4. Make all neccesary changes in order to fix the problem.
5. Push the branch to the remote repo.

```bash
git push --set-upstream origin [here your branch name]
```