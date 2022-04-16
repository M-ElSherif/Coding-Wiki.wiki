# Steps to fix .gitignore file not initially applied

After you added the .gitignore file, run this command to clear the cache, then stage and commit again:

```bash
git rm -r . --cached
```

# Clearing Remote Repo

No need to delete it.

From your new local repo create directory or remote simple the .git, if you want upload (without history) an existing repo:

```bash
 rm -rf .git
```

Recreate the repos from the current content only

```bash
 git init
 git add .
 git commit -m "Initial commit"
```

Then simply push to the github remote repos ensuring you overwrite history:

```bash
 git push --force -u origin master
```

That will replace the history of your BitBucket master branch by the new one you have done locally.

Now, if you had pushed other branches before, you might want to [delete them](http://gitready.com/beginner/2009/02/02/push-and-delete-branches.html).

```bash
git push origin :oldBranch
```