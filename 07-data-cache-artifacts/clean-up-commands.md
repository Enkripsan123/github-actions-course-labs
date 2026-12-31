# Clean-up commands

Copy each command from here. Use them only in your own practice fork, because a deletion can't be undone. If you gave your fork a different name, change the repository name too. If you aren't sure about an ID, don't run the command.

Before you run a command, replace the words in capital letters:

| Words | Replace them with |
|---|---|
| `YOUR_USERNAME` | your GitHub username |
| `RUN_ID` | the ID of a workflow run |
| `ARTIFACT_ID` | the ID of an artifact |
| `CACHE_ID` | the ID of a cache |

## 1. Read the retention setting

```bash
gh api repos/YOUR_USERNAME/github-actions-course-labs/actions/permissions/artifact-and-log-retention
```

## 2. List the runs of Shop files

```bash
gh run list -R YOUR_USERNAME/github-actions-course-labs --workflow shop-files.yml
```

## 3. List the artifacts of one run

```bash
gh api --paginate repos/YOUR_USERNAME/github-actions-course-labs/actions/runs/RUN_ID/artifacts --jq '.artifacts[] | [.id, .name, .expires_at] | @tsv'
```

## 4. Delete one artifact

Use the ID of `test-report.txt` from the list above. It isn't the ID of the run. Then run command 3 again to check.

```bash
gh api --method DELETE repos/YOUR_USERNAME/github-actions-course-labs/actions/artifacts/ARTIFACT_ID
```

## 5. List the caches

```bash
gh cache list -R YOUR_USERNAME/github-actions-course-labs
```

## 6. Delete one cache

Use the ID of the cache whose key starts with `prices-`. Then run command 5 again to check.

```bash
gh cache delete CACHE_ID -R YOUR_USERNAME/github-actions-course-labs
```

## 7. Delete one workflow run

Use the ID of the failed run called "Pack the shop". Don't use the ID of the successful run, because its artifacts are deleted too.

```bash
gh run delete RUN_ID -R YOUR_USERNAME/github-actions-course-labs
```
