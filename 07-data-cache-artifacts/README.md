# Passing Data, Caching and Artifacts

You don't need to type the code from the videos. Copy it from here.

| Lesson | First version | Finished version |
|---|---|---|
| Send data to the next job | `start/pass-data.yml` | `solution/pass-data.yml` |
| Share values inside one job | `start/job-environment.yml` | `solution/job-environment.yml` |
| Make a report people can read | `start/shop-report.yml` | `solution/shop-report.yml` |
| Save files and share them between jobs | `start/shop-files.yml` | `solution/shop-files.yml` |
| Make workflows faster with a cache | `start/shop-cache.yml` | `solution/shop-cache.yml` |
| Keep your cache safe | `start/cache-rules.yml` | the same file |
| Decide how long to keep things | `clean-up-commands.md` | |
| Show your status with a badge | you make this file in the lesson | |

## Good to know

- **Share values inside one job:** The first version fails on purpose. We fix it in the lesson.
- **Make a report people can read:** The first version fails on purpose. We fix it in the lesson.
- **Save files and share them between jobs:** The first version fails on purpose. We fix it in the lesson.

## How to use these files

1. Open the file and copy everything.
2. Create a file with the same name inside `.github/workflows/`.
3. Paste the code and save the file.

Workflows only run from `.github/workflows/`. The files in `start/` and `solution/` do nothing until you copy them there.

## If you don't see a file

Open your fork on GitHub, click **Sync fork**, and then run:

    git switch main
    git pull --ff-only origin main
