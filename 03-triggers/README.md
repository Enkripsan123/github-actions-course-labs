# Triggers and Events

You don't need to type the code from the videos. Copy it from here.

| Lesson | First version | Finished version |
|---|---|---|
| Run workflows only when they matter | `start/trigger-filters.yml` | the same file |
| React to pull request activity | `start/pr-activity.yml` | the same file |
| Run workflows on a schedule | `start/nightly-shop-check.yml` | the same file |
| Run a workflow by hand, with inputs | `start/prepare-release.yml` | the same file |
| Start a workflow from outside GitHub | `start/stock-alert.yml` | the same file |
| Connect workflows | `start/after-shop-ci.yml` | the same file |
|  | `start/shop-tests.yml` | the same file |
|  | `start/call-shop-tests.yml` | the same file |
| pull_request and pull_request_target | `start/pr-welcome.yml` | the same file |
| Choose the right event and permissions | `start/pr-comment.yml` | `solution/pr-comment.yml` |

"Control who and what can start your workflows" uses commands only, so it has no file here.

## Good to know

- **Run workflows on a schedule:** Change `Asia/Kathmandu` to your own time zone.
- **Connect workflows:** `call-shop-tests.yml` needs `shop-tests.yml`, so copy both.
- **pull_request and pull_request_target:** Never check out or run code from a pull request in this workflow.
- **Choose the right event and permissions:** The first version fails on purpose. We fix it in the lesson.

## How to use these files

1. Open the file and copy everything.
2. Create a file with the same name inside `.github/workflows/`.
3. Paste the code and save the file.

Workflows only run from `.github/workflows/`. The files in `start/` and `solution/` do nothing until you copy them there.

## If you don't see a file

Open your fork on GitHub, click **Sync fork**, and then run:

    git switch main
    git pull --ff-only origin main
