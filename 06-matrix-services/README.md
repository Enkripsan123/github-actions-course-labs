# Matrix Builds and Service Containers

You don't need to type the code from the videos. Copy it from here.

| Lesson | First version | Finished version |
|---|---|---|
| One job, many versions: the matrix | `start/matrix-tests.yml` | `solution/matrix-tests.yml` |
| Add, remove and control matrix jobs | `start/matrix-control.yml` | `solution/matrix-control.yml` |
| Keep your matrix small and cheap | `start/smart-matrix.yml` | the same file |
| Read the results and run one job again | `start/matrix-results.yml` | `solution/matrix-results.yml` |
| When the runner changes under you | `start/runner-images.yml` | the same file |
| Test with a real database | `start/database-test.yml` | `solution/database-test.yml` |
| Run the whole job in a container | `start/container-job.yml` | `solution/container-job.yml` |

## Good to know

- **Add, remove and control matrix jobs:** The first version fails on purpose.
- **Read the results and run one job again:** The first version fails on purpose.
- **Test with a real database:** The first version fails on purpose. We fix it in the lesson.
- **Run the whole job in a container:** The first version fails on purpose. We fix it in the lesson.

## How to use these files

1. Open the file and copy everything.
2. Create a file with the same name inside `.github/workflows/`.
3. Paste the code and save the file.

Workflows only run from `.github/workflows/`. The files in `start/` and `solution/` do nothing until you copy them there.

## If you don't see a file

Open your fork on GitHub, click **Sync fork**, and then run:

    git switch main
    git pull --ff-only origin main
