[![DVC's release-blocker issues](https://img.shields.io/github/issues/iterative/dvc/release-blocker?label=release-blockers&logo=dvc)](https://github.com/iterative/dvc/labels/release-blocker)
[![Tests](https://github.com/iterative/dvc/actions/workflows/tests.yaml/badge.svg)](https://github.com/iterative/dvc/actions/workflows/tests.yaml)

## Release checklist:

1. **Check for blockers**:
   - Make sure tests are passing.
   - Check if there are any issues with `release-blocker` labels.

2. **Determine the next version number/tag**:
   - Determine if the next release is going to be a major, minor, or a patch version.
   - Do not add any prefix/suffix to the version number(eg: `v0.0.1` :x:, `0.0.1` ✅).
   - Make sure to always have 3 components: major/minor/patch in the version number/tag (eg: `2.33` ❌, `2.33.0` ✅).
3. **Make a release**:
   - [Using GitHub WebUI](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository#creating-a-release)
   - [Using `gh` CLI](https://cli.github.com/manual/gh_release_create):   `gh release create 1.0.0 --generate-notes -R iterative/<repo>`
    > If there's something interesting in the release, you can add that to the title so that users don't have to read all of the release notes. Use `--title <title>` if you are creating from a CLI.

4. **Monitor** GitHub Actions and PyPI to confirm that they are built and uploaded correctly. Some packages may have their respective conda packages too, so please watch out for those too (they are automatically created by a bot, but might need manual merges).

### Post-release steps after releasing `dvc`
* Brew guys seem to now update our package automatically, but please keep an eye on it [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core/blob/master/Formula/dvc.rb)
* Our bot will once a day check dvc github releases and will create a PR for [chocolatey-dvc](https://github.com/iterative/chocolatey-dvc), you will only need to merge it. Please keep an eye on the [package page](https://chocolatey.org/packages/dvc), since their test suite is flaky.
* Conda bots will automatically create a PR in [dvc-feedstock](https://github.com/conda-forge/dvc-feedstock) when dvc is updated on pypi. Be sure to follow the instructions in the PR before merging it. For additional info see [conda maintenance](https://github.com/iterative/dvc/wiki/Maintenance-of-Anaconda-package-in-conda-forge-channel).
* **After all packages in https://github.com/iterative/status#package-builders are deployed**, go to [iterative/lambda-latest-version](https://github.com/iterative/lambda-latest-version/pulls), and merge automatically genenerated PR. Also look for an update PR in [iterative/dvc.org](https://github.com/iterative/dvc.org/pulls?q=is%3Apr+author%3Aapp%2Fgithub-actions+is%3Aopen+dvc) which is used for download links, and merge them.
* GHA will deploy deb/rpm to aws automatically.

## Major version transitions in [`dvc-snap`](https://github.com/iterative/dvc-snap) package

1. request a new channel version-prefix (aka track) at https://forum.snapcraft.io/t/track-request-for-dvc/17735 (e.g. `v2`)
    + otherwise attempting to `snapcraft release --channel=v2` will fail
1. create a new legacy-dev git branch (e.g. `1.x-dev`)
1. (optional) give a warning message: cherry-pick [dvc@6f0a05ad](https://github.com/iterative/dvc/commit/6f0a05adb45526a7334f438b964e7dd4b9b64798). Wait ~30 days before continuing to the next step
    + the idea is to warn & give 2 options: opt-in now, or opt-out permanently. Both options will suppress the warning. Ignoring the warning will result in an auto-upgrade in 30 days
1. uncomment the `echo "unset SNAP_CHANNEL" >>env.sh` line in `scripts/ci/before_install.sh`
