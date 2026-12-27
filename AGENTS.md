# AGENTS.md

GitHub profile README for [itsjoshpark](https://github.com/itsjoshpark). `README.md` is the page; its images are in `assets/`.

## Commits

`main` always has exactly one commit, with the message `docs!: profile`. There are no branches or pull requests. When asked to commit, commit on `main`, fold the change into that one commit, and force-push.

Other sessions push to `main` too, and each push replaces the one commit, so your local `main` and `origin/main` are unrelated commits whenever either side has pushed. `git pull` can't reconcile them. Sync before you start, and again right before you push:

```sh
git fetch origin
git stash                      # only if you have uncommitted work
git reset --hard origin/main
git stash pop                  # only if you stashed
```

Then commit and push, pinning the lease to the `origin/main` you just synced to. If anyone pushes in the meantime, the push fails instead of overwriting their work. A bare `--force-with-lease` after a fetch doesn't protect you, because the fetch moves the lease. If the push fails, sync again and retry.

```sh
git add <files>
git commit --amend -m "docs!: profile"
git push --force-with-lease=main:$(git rev-parse origin/main) origin main
```

Run the last line straight after the sync. Don't fetch in between, or the lease moves again.

If the history ever has more than one commit, squash it back to one:

```sh
git reset --soft $(git rev-list --max-parents=0 HEAD) && git commit --amend -m "docs!: profile"
```
