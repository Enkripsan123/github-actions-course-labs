# Find runs, logs and files from the terminal

Replace YOUR_USERNAME with your GitHub username, and RUN_ID or JOB_ID with the number you copied.

List the newest runs of our branch:

    gh run list -R YOUR_USERNAME/github-actions-course-labs --branch troubleshooting

Show only the failed ones:

    gh run list -R YOUR_USERNAME/github-actions-course-labs --branch troubleshooting --status failure

Show only the failed runs of one workflow on our branch:

    gh run list -R YOUR_USERNAME/github-actions-course-labs --workflow missing-pieces.yml --branch troubleshooting --status failure

Open one run:

    gh run view RUN_ID -R YOUR_USERNAME/github-actions-course-labs

Read only the logs of the failed steps:

    gh run view RUN_ID -R YOUR_USERNAME/github-actions-course-labs --log-failed

Read the full log of one job:

    gh run view --job JOB_ID -R YOUR_USERNAME/github-actions-course-labs --log

Search the full log for a word:

    gh run view RUN_ID -R YOUR_USERNAME/github-actions-course-labs --log | grep -i "denied"

Find the newest run of Shop files, and download its package:

    gh run list -R YOUR_USERNAME/github-actions-course-labs --workflow shop-files.yml --branch troubleshooting
    gh run download RUN_ID -R YOUR_USERNAME/github-actions-course-labs --name shop-package --dir downloaded-package

Ask the GitHub API for the failed runs of one workflow on our branch:

    gh api "repos/YOUR_USERNAME/github-actions-course-labs/actions/workflows/missing-pieces.yml/runs?branch=troubleshooting&status=failure" --jq '.workflow_runs[] | [.id, .head_branch, .conclusion] | @tsv'
