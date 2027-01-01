# Reuse Workflows and Actions

You don't need to type the code from the videos. Copy it from here.

| Lesson | First version | Finished version |
|---|---|---|
| Build a reusable workflow with inputs | `start/check-shop.yml`, `start/our-checks.yml` | see the next lesson |
| Get a result back from a reusable workflow | | `solution/check-shop.yml`, `solution/our-checks.yml` |
| Give a secret to a reusable workflow | `start/send-report.yml`, `start/weekly-report.yml` | `solution/weekly-report.yml` |
| Use a workflow from another repository | `start/borrowed-check.yml` | the same file |
| Build your first composite action | `start/action.yml`, `start/use-our-action.yml` | see the next lesson |
| Improve your action with inputs and outputs | | `solution/action.yml`, `solution/use-our-action.yml` |
| Make a workflow template for your team | `templates/` | the same files |

## Good to know

Two of the first versions have a mistake in them on purpose: `start/action.yml` and `start/weekly-report.yml`. We find the reason and fix them in the lessons.

## How to use these files

1. Open the file and copy everything.
2. Create a file with the same name inside `.github/workflows/`.
3. Paste the code and save the file.

There's one exception. `action.yml` belongs in `.github/actions/set-up-shop/action.yml`.

Workflows only run from `.github/workflows/`. The files in `start/` and `solution/` do nothing until you copy them there.

## If you don't see a file

Open your fork on GitHub, click **Sync fork**, and then run:

    git switch main
    git pull --ff-only origin main
