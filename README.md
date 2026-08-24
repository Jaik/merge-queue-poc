# merge-queue-poc

Synthetic repo for evaluating **GitHub merge queue**. No real code, no company config.

## What this simulates

A repo where merging is slow because verification needs a **single shared environment**:

- `.github/workflows/ci.yml` sleeps ~2 minutes to stand in for "deploy + acceptance tests"
- `concurrency: shared-test-environment` with `cancel-in-progress: false` means only one run
  can be inside that job at a time, the same way a Jenkins lockable resource serialises it
- Linear history plus "require branches up to date" is what creates the rebase treadmill

The question being tested: does a merge queue remove the manual rebasing, and does batching
reduce how many times that serialised check has to run?

## The one setting that matters most

The workflow triggers on **both** `pull_request` and `merge_group`.

`merge_group` is what runs against the temporary `gh-readonly-queue/<base>/pr-N-<sha>` branch
the queue creates. Remove that trigger and the required check never reports on the merge group,
so the queue stalls or merges something nothing verified. A CI system that only discovers PR
refs and named branches has exactly this problem.

## Experiments worth running

1. **Baseline.** Turn the queue off, keep "require branches up to date" on. Open 4 PRs, merge
   one, watch the other 3 go out of date and need a rebase and a fresh run each.
2. **Queue on, batching off** (`max_entries_to_build: 1`). Confirm the manual rebasing is gone
   but the serialised check still runs once per PR.
3. **Queue on, batching on** (`max_entries_to_build: 5`). Confirm several PRs are verified in
   one run of the shared-environment job. This is the throughput claim.
4. **Ejection.** Put the word `BREAK` in a feature file, queue it behind two good PRs, and watch
   it get ejected while the others still merge. Note how many extra runs the re-batching costs.
5. **Drop the strict requirement.** With the queue on, turn off "require branches up to date"
   and confirm merges still land in order on a linear history.

## Settings

Configured as a ruleset on `main`. Check Settings > Rules, and Settings > Branches for the
merge queue panel. Relevant knobs:

| Setting | Why it matters |
| --- | --- |
| Maximum PRs to build | Batch size. Set to 1 and you lose most of the benefit. |
| Minimum PRs to merge / wait time | Forces the queue to actually batch instead of processing singletons. |
| Merge method | Keep rebase or squash to preserve linear history. |
| Only merge non-failing PRs (grouping) | Whether a failure ejects just the culprit or the whole batch. |
| Require branches to be up to date | Should be **off** once the queue is on. The queue is what makes it redundant. |

## Making test PRs

Each PR should touch a different file so they never conflict:

```
for n in 1 2 3 4; do
  git checkout main && git pull
  git checkout -b feat-$n
  echo "feature $n" > features/feat-$n.txt
  git add . && git commit -m "Add feature $n"
  git push -u origin feat-$n
  gh pr create --fill
done
```
