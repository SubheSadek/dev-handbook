[← Back to index](../README.md)

# 🚑 Git: release a hotfix without releasing `main`

Ships an urgent fix to production while `main` holds unfinished work that is still being tested on staging.

It works when a merge to `main` deploys **staging**, a version tag such as `v1.4.1` deploys **production**, and the deploy builds the exact commit the tag points to.

## 🧭 How it works

Start the fix from the **last production tag**, not from `main`:

```mermaid
gitGraph
    commit id: "release" tag: "v1.4.0"
    branch hotfix/login-error
    checkout main
    commit id: "big feature 1"
    commit id: "big feature 2"
    checkout hotfix/login-error
    commit id: "fix login" tag: "v1.4.1"
    checkout main
    merge hotfix/login-error
```

`v1.4.1` contains `v1.4.0` and the fix. The big feature stays on `main`.

## ⚡ Quick reference

| Task | Command |
|---|---|
| 🔍 Find the newest tag | `git fetch --tags && git tag --sort=-v:refname \| head -3` |
| 🌱 Start the hotfix | `git switch -c hotfix/login-error v1.4.0` |
| 🍒 Copy a fix that is already on `main` | `git cherry-pick -x <commit>` |
| 👀 See what will be released | `git log --oneline v1.4.0..hotfix/login-error` |
| 🚀 Release | `git tag v1.4.1 hotfix/login-error && git push origin v1.4.1` |

## 1️⃣ Branch from the production tag

```bash
git fetch origin --tags
git tag --sort=-v:refname | head -3      # newest first: v1.4.0
git switch -c hotfix/login-error v1.4.0
```

Check on the CI page that this tag's production deploy succeeded. The newest tag isn't live if its deploy failed.

## 2️⃣ Add the fix

**Example A: the fix isn't written yet.** Make the change, test it on this branch, then commit:

```bash
git add src/login.ts
git commit -m "fix(login): show an error when the password is wrong"
```

**Example B: the fix is already on `main`.** Copy only that commit:

```bash
git log --oneline v1.4.0..origin/main    # find it, for example a1b2c3d
git cherry-pick -x a1b2c3d
```

`-x` notes the original commit in the message. If the fix depends on the unfinished work, the cherry-pick may conflict or the app may break, so test it here too.

## 3️⃣ Open a PR into `main`

```bash
git push -u origin hotfix/login-error
gh pr create --base main --fill
```

Wait for CI to pass. The PR also brings the fix into `main`, so the next normal release keeps it.

> [!NOTE]
> CI on a pull request usually tests the fix **combined with `main`**, not the hotfix alone. Your own test in step 2 is the one that covers what production will get.

## 4️⃣ Tag the hotfix branch

First check what will be released. Only the fix should be listed:

```bash
git log --oneline v1.4.0..hotfix/login-error
# 9f8e7d6 fix(login): show an error when the password is wrong
```

Then tag it. Pushing the tag starts the production deploy:

```bash
git tag v1.4.1 hotfix/login-error
git push origin v1.4.1
```

> [!CAUTION]
> Never tag `main` or the PR's merge commit for a hotfix. Both contain the unfinished work and its database migrations.

## 5️⃣ Merge the PR

Merge it into `main` once production looks right. Skip this and the next release brings the bug back.

## 🧯 Troubleshooting

### ❌ The PR conflicts with `main`

Don't merge `main` into the hotfix branch, because that brings in the unfinished work. Resolve the conflict on a separate branch and open the PR from there:

```bash
git switch -c merge/login-error origin/main
git merge hotfix/login-error             # fix the conflicts, then commit
git push -u origin merge/login-error
```

### ❌ The deploy says CI never passed for this commit

Some pipelines refuse a tag unless CI passed on that exact commit. GitHub doesn't run pull request CI while the PR has conflicts. To run CI on the hotfix itself, add its branches to the CI workflow **on the hotfix branch**, commit and push:

```yaml
on:
  push:
    branches:
      - main
      - 'hotfix/**'
```

Check first that your staging deploy runs only for `main`. Once CI passes, tag the new last commit. If the refused tag is already pushed, use the next number, such as `v1.4.2`.

### ❌ The hotfix made production worse

Re-run the **previous** tag's deploy (`v1.4.0`) from the CI page. This puts the old code back but doesn't undo database migrations.

## ✅ Checklist

- [ ] The branch started from the live production tag
- [ ] The fix was tested on the hotfix branch
- [ ] `git log v1.4.0..hotfix/login-error` lists only the fix
- [ ] The tag is on the hotfix branch, not on `main`
- [ ] With several repos: the backend was released before the front end that needs it
- [ ] The fix is merged into `main`
