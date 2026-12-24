# Git & Team Workflow interview questions

package-lock conflicts, GitHub merge buttons, husky and lint-staged, .git-blame-ignore-revs, Changesets, preview deployments, leaked .env keys. Junior · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/frontend-git-workflow/)** · [All React topics](../README.md#all-topics)

### 1. After `git switch feat/search`, the Vite dev server fails on a missing module. What did the switch change (commits, branch, `HEAD`), and what did it leave alone?

`git switch` pointed **`HEAD`** at the `feat/search` branch and rewrote every tracked file that differs in that branch's latest commit, `package.json` and the lockfile included, while untracked and ignored folders such as `node_modules/` stayed exactly as they were.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/after-git-switch-feat-search-the-vite-dev-server-fails-on-a-missing-module/)

### 2. What does VS Code's Sync Changes button run, and how do `git fetch`, `git pull` and `git pull --rebase` differ?

Sync Changes pulls and then pushes; underneath, **`git fetch`** only downloads commits and moves `origin/main`, `git pull` fetches and merges them into your branch, and `git pull --rebase` fetches and replays your local commits on top instead.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/what-does-vs-codes-sync-changes-button-run/)

### 3. GitHub offers Create a merge commit, Squash and merge, and Rebase and merge. What does each do to the history of `main`, and when would you pick each?

A merge commit keeps every branch commit plus a commit joining the two histories, **squash and merge** turns the whole pull request into one new commit on `main`, and rebase and merge replays each branch commit onto `main` with new hashes and no merge commit.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/github-offers-create-a-merge-commit-squash-and-merge-and-rebase-and-merge/)

### 4. Both branches edited `Checkout.tsx`: one renamed the `onPay` prop to `onSubmit`, the other added a new call site. How do you resolve the conflict?

Resolve by **intent**: the result must use the new prop name everywhere, including the call site the other branch added, so keep both changes, rename the new usage, delete the markers and let `tsc` and the tests confirm it.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/both-branches-edited-checkout-tsx/)

### 5. Mid-refactor you must switch to a hotfix branch. Which `git stash` flag would also sweep up `node_modules`, and how does `git cherry-pick` bring a fix over from `main`?

**`git stash -u`** shelves tracked changes plus new untracked files, while `--all` also takes ignored files, which would sweep all of `node_modules/` and `dist/` into the stash, so avoid it. After switching, `git cherry-pick -x <sha>` copies one fix commit from `main`.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/mid-refactor-you-must-switch-to-a-hotfix-branch/)

### 6. Which files of a React project go into `.gitignore`, where do `.env` files fit, and how do you stop committing `.DS_Store` in every repository?

Ignore installed and built output such as `node_modules/`, `dist/`, `.next/` and `coverage/` plus local env files like `.env.local`, commit the **lockfile** and a `.env.example`, and put OS junk such as `.DS_Store` in your global excludes file instead of every project.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/which-files-of-a-react-project-go-into-gitignore-where-do-env-files-fit/)

### 7. `package.json` and `package-lock.json` both conflict after a merge. How do you resolve them, and why not delete the lockfile and reinstall?

Fix `package.json` by hand, keeping both sides' dependencies, then run `npm install --package-lock-only`: npm reads the conflicted lockfile, merges both sides and writes a clean one. Deleting the **lockfile** instead upgrades the whole dependency tree to today's newest versions.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/#q-76207)

### 8. Starting from the branch below each time, what does each command do to commits and files, and which one throws work away?

```shell
# feat/search, three local commits, none pushed yet:
#   c3 wip              <- HEAD
#   b2 add debounce
#   a1 add search box
# origin/feat/search still points at the commit before a1

git reset --soft HEAD~3                 # A
git reset --hard origin/feat/search     # B
git revert --no-commit HEAD~3..HEAD     # C
git restore --source=HEAD~3 -- src/     # D
```

A undoes the three commits and keeps all their changes staged, ready to become one commit; B, a **hard reset** to `origin/feat/search`, throws all three away; C stages the inverse of the three without committing; D returns only the files under `src/` to their old content and moves no branch.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/#q-76208)

### 9. Reviewers left comments on two commits of your PR. How do you address them with `--fixup` commits and `--autosquash`, and what do reviewers see after your force-push?

Commit each fix with **`git commit --fixup=<sha>`** aimed at the commit it corrects and push, so reviewers see small follow-ups; once approved, `git rebase -i --autosquash origin/main` folds them in, and `git push --force-with-lease` publishes the clean history.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/reviewers-left-comments-on-two-commits-of-your-pr/)

### 10. You ran `git commit --amend` and pushed, then noticed the amend dropped `src/hooks/useCart.ts`. How do you find the commit from before the amend?

An amend writes a new commit and leaves the old one in the repository, so **`git reflog`** shows it as the entry right below `commit (amend)`; `git restore --source=HEAD@{1} src/hooks/useCart.ts` then brings the file back for a follow-up commit.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/#q-76210)

### 11. A Vitest test for the cart total started failing after a busy week of merges. How do you find the commit with `git bisect run` when dependencies change between commits?

Run **`git bisect run`** with a script that first installs the exact dependencies of each checked-out commit with `pnpm install --frozen-lockfile`, then runs the one failing test; its exit code tells Git good or bad, and the range halves each step.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/#q-76211)

### 12. In a pnpm monorepo of published packages, how do Changesets compare with Conventional Commits for versions and changelogs?

With **Changesets** the author adds a small `.changeset/*.md` file to the pull request that names each changed package, its bump and a sentence for the changelog, while Conventional Commits derive the same information from commit subjects such as `feat:`, `fix:` and `!`.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/in-a-pnpm-monorepo-of-published-packages-how-do-changesets-compare/)

### 13. Your PR updates 40 Playwright screenshot baselines along with a CSS refactor. How do you make it reviewable, and what else do reviewers check in a frontend PR?

Put the regenerated **baselines** in their own commit that says why they changed, link the preview deployment and attach before-and-after shots of the screens that matter, so reviewers judge pixels deliberately instead of scrolling through 40 images.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/your-pr-updates-40-playwright-screenshot-baselines-along-with-a-css-refactor/)

### 14. A React app deploys to production on every merge to `main`. Why do such teams prefer trunk-based development with feature flags over GitFlow's long-lived branches?

When every merge ships, **trunk-based development** is the cheapest flow: branches live a day or two, unfinished UI merges behind a feature flag and each pull request gets a preview deployment, while GitFlow's `develop` and release branches add merges continuous deployment never needs.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/a-react-app-deploys-to-production-on-every-merge-to-main/)

### 15. You add Prettier, husky and lint-staged to a three-year-old repository. How do you land the mass reformat without ruining `git blame`, and what should the hook run?

Land the reformat as one commit containing nothing else, list its hash in **`.git-blame-ignore-revs`** so `git blame` and GitHub skip it, and let the pre-commit hook run Prettier and ESLint on staged files only, through lint-staged.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/you-add-prettier-husky-and-lint-staged-to-a-three-year-old-repository/)

### 16. What are preview deployments for pull requests, and what do you have to get right so they are safe and useful?

A **preview deployment** builds every pull request into its own copy of the site at a unique URL, so reviewers, QA and designers click through the change instead of imagining it from the diff; it stays safe only while previews never see production secrets or data.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/#q-76216)

### 17. A `.env` holding a Stripe secret key and a `VITE_MAPS_KEY` was committed and pushed. What do you do, and why was the `VITE_` key public anyway?

**Roll the Stripe secret** in the Stripe dashboard first: it stays in every clone's history, and a delete commit only hides it from the latest version; then purge `.env` from history. The `VITE_` key was public all along, since Vite inlines every `VITE_` variable into the bundle.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/#q-76217)

### 18. PR #142, a new checkout page, was reverted on `main` after conversion dropped. A fix from the same branch merged later, yet production still shows the old checkout. Why?

```shell
git switch main
git merge --no-ff feat/checkout-v2      # PR #142: eight commits
git revert -m 1 HEAD                    # conversion dropped: back it out
git push                                # deploys the old checkout

git switch feat/checkout-v2
git commit -am "fix: widen the mobile breakpoint to 400px"
git switch main
git merge feat/checkout-v2              # src/styles/breakpoints.css | 2 +-
```

The **revert** removed the new checkout's code but left its eight commits in `main`'s history, so Git treats them as merged and the later merge brings only the breakpoint fix; the deploy therefore keeps serving the old checkout.

[Full answer →](https://irbisa.com/topic/frontend-git-workflow/#q-76218)
