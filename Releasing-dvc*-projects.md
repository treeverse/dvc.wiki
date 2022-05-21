1. Check for issues and PRs with https://github.com/iterative/dvc/labels/release-blocker to see if there's anything blocking the current release.
2. Compare the changes to the last release and determine if the next release is going to be a major, minor or patch version.
2. Go to `Releases` tab and click on `Draft a new release` button.
3. From `Choose a tag` dropdown, set the tag as the version number that you want to release with. 
   Do not add any prefix or suffix (eg: `v0.0.1`). Leave it as a plain number.
4. Set the same version number in the "Release title". If there's something interesting in the release,
   you can add that so that users don't have to read through all the release notes. Eg:
   ```
   0.0.1: status optimizations
   ```
5. Click on `+ Auto-generate release notes` button and remove irrelevant entries.
6. Click on `Publish release`.
7. Monitor "GitHub Actions" to see that the packages are built and uploaded correctly.
8. Check `pypi` to confirm.