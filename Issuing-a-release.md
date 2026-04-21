# Issuing a release

These instructions are for WCSim managers only (you must have appropriate permissions to perform most of these tasks)

## The release
- Merge the PR(s) you want to include in the release
- Edit `RELEASENOTES.md` to include the new release number, date, and a brief summary of every PR in the release (and what changed)
- Edit `CMakeLists.txt` to update the version number of WCSim in the `PROJECT_VERSION` variable
- Head to https://github.com/WCSim/WCSim/releases/new
  - Tag: type the new version number, and then select "Create a new tag"
  - Target: `develop`
  - Title: The new version number
  - Release notes: I suggest clicking auto-generate, deleting everything but the last line, then pasting in the information from `RELEASENOTES.md` for this release
  - Set as pre-release: unticked
  - Set as latest release: ticked
  - When ready, click "Publish release"

## The CI
A lot of CI will have been spawned & may be running.
- CI from one or more PR merge commits
- CI from your `RELEASENOTES.md` & `CMakeLists.txt` commit
- CI from the release

Some CI steps take a lot of CPU resources, so let's be efficient
- If you find out you need the output of a cancelled CI job, you can rerun it

There are two cases
1. When the new PR(s) haven't changed the output relative to the reference files
2. When the new PR(s) have changed the output relative to the reference files

### 1 reference files unchanged
- Cancel all jobs at https://github.com/WCSim/WCSim/actions/workflows/on_tag.yml.
  - The purpose of this job is to update the reference files in WCSim/Validation. If there are no changes, we don't need it
- Cancel all but the latest job at https://github.com/WCSim/WCSim/actions/workflows/build_and_physics_test.yml (the remaining job should have "Release" in the details e.g. 'Build & Physics CI #541: Release [v1.12.30](https://github.com/WCSim/WCSim/releases/tag/v1.12.30) created by [tdealtry](https://github.com/tdealtry)".' 
  - The purpose of these jobs are to compare the current version of WCSim with the reference files. If there are lots of jobs running with basically the same code (modulo changes to `RELEASENOTES.md` & `CMakeLists.txt` that make absolutely no difference to the code running), then we don't need to run lots
- Check that the `build_and_physics_test.yml` job passes

### 2 reference files changed
- Cancel all jobs at https://github.com/WCSim/WCSim/actions/workflows/build_and_physics_test.yml
  - We'll rerun one of these later (when the reference files have updated)
- Wait for the one job at https://github.com/WCSim/WCSim/actions/workflows/on_tag.yml to finish
  - This should automatically create a PR in [WCSim/Validation](https://github.com/WCSim/Validation)
- Check that all CI jobs have contributed to the WCSim/Validation PR
  - Ensure you have a clone of the WCSim/Validation repo (strongly suggest cloning using `--depth=1`!), and that you have GitHub's CLI tools installed (e.g. https://github.com/cli/cli/blob/trunk/docs/install_linux.md#rpm), then run `./check_commits.sh <PRNUM>`, where `<PRNUM>` is the PR number for the WCSim/Validation PR that was automated created by the CI job
- Check the WCSim/Validation PR on the web
  - `WCSimSHA` should have updated
  - Search for `txt` files. `geofile` & `bad` files should only be changed if you expect it (from the PRs CI)
  - For the `root` files, they have all been changed. But, ones that are identical will have identical sizes. Skim down the list & check that the changed ones are the expected ones
- Merge the WCSim/Validation PR
  - **REMEMBER** to delete the `new_ref` branch afterwards
- From `https://github.com/WCSim/WCSim`, click the red cross (top of the page, next to the latest commit message). From here, rerun the failed jobs (the `build_and_physics_test.yml` job, that you cancelled)
  - If the cross isn't red, then for some reason that job wasn't connected to the current release. Go to https://github.com/WCSim/WCSim/actions/workflows/build_and_physics_test.yml and rerun the top one associated with your release
- Check that the `build_and_physics_test.yml` job passes