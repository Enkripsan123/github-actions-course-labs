# Workflow Structure

You don't need to type the code from the videos. Copy it from here.

| Lesson | First version | Finished version |
|---|---|---|
| Jobs side by side, or one after another | `start/job-order.yml` | `solution/job-order.yml` |
| What to do after a success or a failure | `start/status-checks.yml` | the same file |
| Shells and folders | `start/shells-and-folders.yml` | `solution/shells-and-folders.yml` |
| Environment variables at three levels | `start/environment-levels.yml` | the same file |
| Make your logs talk | `start/log-messages.yml` | the same file |
| Time limits and queues | `start/time-and-queues.yml` | `solution/time-and-queues.yml` |
| Run steps at the same time | `start/parallel-steps.yml` | the same file |
| Write it once: YAML anchors and aliases | `start/yaml-anchors.yml` | the same file |

"Lock your actions" continues with `job-order.yml`, so it has no file of its own.

## Good to know

- **Shells and folders:** The first version checks a file that does not exist, on purpose. We fix it in the lesson.

## How to use these files

1. Open the file and copy everything.
2. Create a file with the same name inside `.github/workflows/`.
3. Paste the code and save the file.

Workflows only run from `.github/workflows/`. The files in `start/` and `solution/` do nothing until you copy them there.

## If you don't see a file

Open your fork on GitHub, click **Sync fork**, and then run:

    git switch main
    git pull --ff-only origin main
