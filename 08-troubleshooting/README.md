# Troubleshooting

You don't need to type the code from the videos. Copy it from here.

| Lesson | First version | Finished version |
|---|---|---|
| Why didn't my workflow run? | `start/shop-watch.yml` | `solution/shop-watch.yml` |
| Why was my job skipped? | `start/why-skipped.yml` | `solution/why-skipped.yml` |
| When GitHub can't read your workflow | `start/broken-file.yml` | `solution/broken-file.yml` |
| See a workflow without its anchors | `start/expand-anchors.yml` | the same file |
| Turn on debug logging | `start/debug-the-cart.yml` | the same file |
| Fix common errors: missing pieces | `start/missing-pieces.yml` | `solution/missing-pieces.yml` |
| Fix common errors: wrong values | `start/wrong-values.yml` | `solution/wrong-values.yml` |
| Find runs, logs and files from the terminal | `find-runs-commands.md` | |
| Stop, disable or delete a workflow | `start/long-job.yml` | `solution/long-job.yml` |

## Good to know

Most of the first versions have mistakes in them on purpose. We find the reason and fix them in the lessons, so please don't use them in a real project.

## How to use these files

1. Open the file and copy everything.
2. Create a file with the same name inside `.github/workflows/`.
3. Paste the code and save the file.

Workflows only run from `.github/workflows/`. The files in `start/` and `solution/` do nothing until you copy them there.

## If you don't see a file

Open your fork on GitHub, click **Sync fork**, and then run:

    git switch main
    git pull --ff-only origin main
