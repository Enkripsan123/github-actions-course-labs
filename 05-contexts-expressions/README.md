# Contexts and Expressions

You don't need to type the code from the videos. Copy it from here.

| Lesson | First version | Finished version |
|---|---|---|
| What a workflow knows about itself | `start/read-contexts.yml` | the same file |
| Read results from steps and jobs | `start/job-contexts.yml` | the same file |
| Look inside the event | `start/read-the-event.yml` | the same file |
| Compare, search and build values with expressions | `start/expression-toolbox.yml` | the same file |
| Choose a value with case | `start/choose-with-case.yml` | the same file |
| When does GitHub read each value? | `start/when-is-it-read.yml` | `solution/when-is-it-read.yml` |
| Keep secrets out of your logs | `start/keep-secrets-safe.yml` | `solution/keep-secrets-safe.yml` |

## Good to know

- **When does GitHub read each value:** The first version has an error on purpose. We fix it in the lesson.
- **Keep secrets out of your logs:** The first version shows a made-up value on purpose. Never use a real password here.

## How to use these files

1. Open the file and copy everything.
2. Create a file with the same name inside `.github/workflows/`.
3. Paste the code and save the file.

Workflows only run from `.github/workflows/`. The files in `start/` and `solution/` do nothing until you copy them there.

## If you don't see a file

Open your fork on GitHub, click **Sync fork**, and then run:

    git switch main
    git pull --ff-only origin main
