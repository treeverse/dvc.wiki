1. Make sure tests on travis pass.
2. Bump version at https://github.com/iterative/dvc/blob/master/dvc/__init__.py. Name your commit as `dvc: bump to 0.54.3`, so it is easier to look for old releases in `git log` by searching for the keyword `bump`.
3. Go to https://github.com/iterative/dvc/releases.
    1. click “Draft a new release”.
    2. name tag and version the same as in 1), e.g. `0.17.1`.
    3. add a changelog to the comments to the release. See https://github.com/iterative/dvc/releases/tag/0.53.2 for an example. Be sure to insert links to the issues closed and be sure to give kudos to outside contributors.
    4. click “Publish release”.
4. Wait until build on travis is passing successfully.
5. Travis will deploy packages to pypi and binary packages to the corresponding github release page automatically if all tests and pkg builds pass.
6. Go to https://github.com/iterative/dvc.org/blob/master/src/DownloadButton/index.js and update `downloadlinks`. Name your commit as `download: update to 0.54.3`.
7. Go to https://github.com/iterative/homebrew-dvc/blob/master/Formula/dvc.rb, update `url` and name your commit as `formula: update to 0.54.3`.
8. Update https://github.com/Homebrew/homebrew-core/blob/master/Formula/dvc.rb . Don't forget to update sha256. Proceed to the next step only after the PR is merged!
9. Go to https://github.com/iterative/lambda-latest-version/blob/master/lambda_function.py, update dvc version and name your commit as `lambda: update to 0.54.3`. Travis will deploy to aws automatically.
10. Our deb and rpm repos will be updated automatically by travis once a day based on dvc.org/latest.
11. Conda bots will automatically create a PR in [dvc-feedstock](https://github.com/conda-forge/dvc-feedstock) when dvc is updated on pypi. Be sure to follow the instructions in the PR before merging it. For additional info see https://github.com/iterative/dvc/wiki/Maintenance-of-Anaconda-package-in-conda-forge-channel
