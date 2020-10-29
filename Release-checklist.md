* Make sure tests on travis pass.
* Bump version at [dvc/version.py](https://github.com/iterative/dvc/blob/master/dvc/version.py). Name your commit as `dvc: bump to 0.54.3`, so it is easier to look for old releases in `git log` by searching for the keyword `bump`.
* Go to [releases](https://github.com/iterative/dvc/releases) and edit an existing release draft, name tag and version the same as in 1), e.g. `0.17.1`.
* GHA will deploy packages to pypi and binary packages to the corresponding github release page automatically.
* Go to [iterative/dvc.org](https://github.com/iterative/dvc.org/blob/master/src/components/DownloadButton/index.tsx) and update `downloadlinks`. Name your commit as `download: update to 0.54.3`.
* Brew guys seem to now update our package automatically, but please keep an eye on it [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core/blob/master/Formula/dvc.rb)
* Our bot will once a day check dvc github releases and will create a PR for [chocolatey-dvc](https://github.com/iterative/chocolatey-dvc), you will only need to merge it. Please keep an eye on the [package page](https://chocolatey.org/packages/dvc), since their test suit is flaky.
* Conda bots will automatically create a PR in [dvc-feedstock](https://github.com/conda-forge/dvc-feedstock) when dvc is updated on pypi. Be sure to follow the instructions in the PR before merging it. For additional info see [conda maintenance](https://github.com/iterative/dvc/wiki/Maintenance-of-Anaconda-package-in-conda-forge-channel).
* Go to [iterative/lambda-latest-version](https://github.com/iterative/lambda-latest-version/blob/master/lambda_function.py), update dvc version and name your commit as `lambda: update to 0.54.3`.
* Travis will deploy deb/rpm to aws automatically.

## Major version transitions

1. request a new channel version-prefix (aka track) at https://forum.snapcraft.io/t/track-request-for-dvc/17735 (e.g. `v2`)
    + otherwise attempting to `snapcraft release --channel=v2` will fail
1. create a new legacy-dev git branch (e.g. `1.x-dev`)
1. (optional) give a warning message: cherry-pick [dvc@6f0a05ad](https://github.com/iterative/dvc/commit/6f0a05adb45526a7334f438b964e7dd4b9b64798). Wait ~30 days before continuing to the next step
    + the idea is to warn & give 2 options: opt-in now, or opt-out permanently. Both options will suppress the warning. Ignoring the warning will result in an auto-upgrade in 30 days
1. uncomment the `echo "unset SNAP_CHANNEL" >>env.sh` line in `scripts/ci/before_install.sh`
