UPDATE: This is now live and documented in:
- https://dvc.org/doc/start/experiments
- https://dvc.org/doc/user-guide/experiment-management
- https://dvc.org/doc/command-reference/exp

This page reflects the current (available in master) status of the in-development experiments feature.
Related to https://github.com/iterative/dvc/issues/2799

**Note: This is an experimental feature under active development. In DVC releases after v1.11.2 experiments can be considered relatively stable.**

Behavior and usage is expected to change significantly between now and whenever the feature is officially released.
Experiments generated at any time while the feature is still under development may not be compatible with future development iterations.

## Breaking changes

**A breaking change was introduced in https://github.com/iterative/dvc/pull/4910 (released in v1.11.0). All experiments generated prior to that PR will no longer compatible with DVC unless they are explicitly migrated.**

* `.dvc/experiments` is no longer used by the experiments feature. Users should preserve this directory until after their existing experiments have been migrated to the latest version.
* `dvc exp checkout` has been removed, experiments are no longer automatically checked out into the user's workspace after reproduction. See `dvc exp apply` for similar functionality.
* `dvc exp run --params` has been replaced with `dvc exp run -S/--set-param`

### Migration

A Python script for migrating experiments which were generated prior to v1.11.2 is available here: https://gist.github.com/pmrowla/bbaea8fd71be49d38ce1bc002c5977c4

## Configuration

* Experiments support is disabled by default in DVC prior to v1.11.2.
* In v1.11.2 and later, experiments support is permanently enabled, and can be considered relatively stable.

To enable the experiments feature, the `core.experiments` configuration option must be enabled.

```
$ dvc config --global core.experiments true
```

Note that the use of `--global` is optional but is recommended for anyone that may be testing this feature to avoid needing to `git commit` DVC configuration changes.

## Workspace runs vs temp dir runs

Single experiments are now run in the user's workspace by default instead of in a separate temp dir.

* Single experiment runs (for both `dvc exp run` and `dvc exp res`) will now be run in the user's workspace by default.
    * User's workspace will contain the changes from the experiment upon completion (reverts behavior to the pre-`checkout`/`apply` change), but workspace HEAD will not be updated
    * This is essentially now `dvc repro` with the results (and intermediate checkpoints) saved in an experiment branch
* Running multiple experiments via `--queue` and `--run-all` will continue using temp directories for parallel execution
* `exp run/res --temp` will force temp dir execution for single experiments, and results for an experiment run will not be automatically applied to the user's workspace 
* DVC will now use `.dvc/tmp/exps` as the base directory for temp directory execution (instead of system's default TMPDIR).
    * This makes it more likely that the temp dir will be in the "correct" filesystem to get the user's desired reflink/symlink/etc behavior

### Checkpoints

Checkpoint resume (`dvc exp res`) workflow has been changed to require an explicit `dvc exp apply` prior to resuming from an intermediate checkpoint. (Starting checkpoints from scratch with `dvc exp run` is unchanged, other than running in the workspace by default). To resume from an intermediate checkpoint the user must run:

```
$ dvc exp apply [--force] <intermediate checkpoint rev>
$ dvc exp res -r <intermediate checkpoint rev>
```

* Note that the same intermediate checkpoint revision must be specified for both `exp apply` and `exp res`.
    * If the revision used for `exp res` does not match the most recently `exp apply`-ed revision, the command will error out.
    * Any checkpoint run in the workspace (via `exp run` or `exp res`) will also count as `exp apply`-ing that run, so `exp res` with no argument can still be used immediately following a checkpoint run.

The main benefit of this change is that user's can now make workspace edits (including code changes) and have those edits applied to the resumed checkpoint. Previously, the only supported way to apply changes to a resumed checkpoint was via CLI `-S/--set-param`. (CLI params will also be applied to the resumed experiment).

This behavior is subject to change after testing.

## Usage

`dvc exp` is aliased to `dvc experiments`.

### run

* `dvc exp run` - creates a new experiment.
    * Experiment is derived from the current HEAD commit in the user's repo and contains any changes in the user's current workspace.
    * Experiment will be reproduced, and the results will be checked out into the user's workspace.
    * Experiment can be named using `-n/--name <name>` option. If no name is specified, a name will be auto-generated.
    * For `--no-exec`-like behavior, see the `--queue` option.
    * Accepts the same arguments as `dvc repro` with some additional experiments specific options
* `dvc exp run -S/--set-param` can be used to specify experiment parameters via the command line. `--set-param` option takes a single param in the format `[filename:]key=value`. `--set-param` can be specified more than once to set multiple parameters:

    ```dvc exp run -S[params.yaml:]foo=1 -S stage.bar=2 -S stage.baz=1.234 ...```

    * Filename is optional, if omitted the default params file will be used.
    * Specified params are used in addition to any changes made in the user's current workspace, but command line values take priority over workspace changes.
    * `-p` cannot be used to specify params in this way since it collides with `dvc repro --pipeline`.
    * Currently only accepts single values per parameter (so you cannot specify multiple values to test at once for hyper parameter search yet).
* `dvc exp run --queue` - creates an experiment based on the current changes in user's workspace, but does not reproduce it. Experiment will be added to the queue for future execution (via `--run-all`).
    * Queued experiments are listed in the `dvc exp show` table and denoted with `*`
* `dvc exp run --run-all` will run all experiments currently in the queue
* `-j/--jobs` can be used in conjunction with `--run-all` to run queued experiments in parallel (on the user's local machine), currently defaults to 1 (run sequentially).

### show

* `dvc exp show` - show experiment table. By default, table includes the user's workspace, the current HEAD commit and any experiments derived from HEAD. `--all-commits/--all-tags/--all-branches` can be used to display more experiments.
    * `--no-pager` can be used to output table directly to console instead of through the pager (similarly to `git --no-pager`)
    * `-n <number>` can be used to output experiments derived from the last N commits from the current branch starting from `HEAD` (defaults to 1)
    * `--include-metrics/--exclude-metrics` and `--include-params/--exclude-params` can be used to explicitly show or hide columns in the table
        * If `--include...` is used, only columns specified in the list will be displayed. If `--exclude...` is used, all columns except those specified in the list will be displayed.
        * Matches nested metrics/params, so `--include-params featurize` will match `featurize.max_features`, `featurize.ngrams`, etc
        * Params and metrics columns lists are handled separately, so `dvc exp show --include-params=foo` will display all metrics columns plus the single param column `foo`.
        * Columns will be displayed left-to-right in the order specified by the --include option.
    * `--sort-by <column_name>` and `--sort-order asc|desc` can be used to sort related experiments on the specified metric or param column.
        * Only nested experiments will be sorted, baseline (formal) commits will still be displayed in the git history order.
        * `--sort-order` defaults to ascending
        * Only sorting by a single column is supported
* `dvc exp diff` - diff 2 experiments. Currently just concats the output from `dvc metrics diff` and `dvc plots diff`.

### apply

* `dvc exp apply <experiment>` - applies the changes from the specified experiment to the user's current workspace. If the specified experiment is derived from any commit other than the currently active workspace commit, `checkout` will fail.

### branch

* `dvc exp branch <experiment> <branch_name>` - promotes the specified experiment to a traditional Git branch.

### plots

`dvc plots show` can be used like normal, after applying the changes from an experiment to your workspace.

```
$ dvc exp apply <experiment_rev>
$ dvc plots show ...
```

`dvc plots diff` will accept experiment revisions when the `-e/--experiment` option is provided. By default, if only a single experiment revision is provided, the diff will be against the experiment baseline.

### gc

`dvc exp gc` can be used to remove experiments which are no longer needed.

**This command will not remove any objects from DVC cache. To remove unused cache objects, regular `dvc gc` should be used.**

* `--workspace`/`--all-branches`/`--all-tags`/`--all-commits` are equivalent to the regular `dvc gc` flags - experiments derived from the specified set of commits will be preserved and all other experiments will be removed
* If `--queued` is specified, experiments queue will preserved, otherwise all queued experiments (or failed runs) will be removed

###  Checkpoint experiments

* `dvc exp run` can be used to reproduce a checkpoint experiment
    * Stages containing checkpoint outputs can be defined by setting `checkpoint: true` in `dvc.yaml` or via `dvc run -c/--checkpoints <checkpoint_output>`
    * When running a checkpoint experiment, a new commit in the experiment branch will be generated each time the running stage calls `dvc.api.make_checkpoint()` (or generates the appropriate `.dvc/tmp/DVC_CHECKPOINT`) signal file
    * Reproduction and checkpoint generation will run forever until the user code exits or is killed via Ctrl+C
    * If the current workspace contains a previously run or applied checkpoint experiment, `exp run` will resume from that applied checkpoint by default.
        * To force DVC to re-run an existing checkpoint experiment from scratch, use `dvc exp reset`
* `dvc exp reset` will force a checkpoint experiment to be reset and restarted from scratch (instead of resumed).
* Checkpoint experiments can be viewed as normal in `dvc exp show

Example `dvc.yaml`:
```yaml
stages:
  foo:
    cmd: python checkpoint.py
    params:
    - start
    outs:
    - foo:
        checkpoint: true
    metrics:
    - scores.yaml:
        cache: false
```
In this example, `foo` is an intermediate "checkpoint" output

Example stage code:
```py
#!/usr/bin/env python
"""
Continuously increment an integer value in "foo". Initial value will be read
from "start" parameter. After each iteration, a DVC checkpoint will be created.
"""

import os

from ruamel.yaml import YAML

from dvc.api import make_checkpoint


def main():
    output_file = "foo"
    yaml = YAML()

    with open("params.yaml") as fobj:
        params = yaml.load(fobj)
    start = params.get("start", 0)

    while True:
        try:
            if os.path.exists(output_file):
                with open(output_file, "r") as fobj:
                    try:
                        data = fobj.read()
                        iter_ = int(data) + 1
                    except ValueError:
                        iter_ = start
            else:
                iter_ = start

            with open(output_file, "w") as fobj:
                fobj.write(f"{iter_}")

            make_checkpoint()
        except KeyboardInterrupt:
            return


if __name__ == "__main__":
    main()
```

## Sharing

Experiments can now be shared by pushing and pulling to or from a Git remote. They can be pushed to either a central Git server (i.e. Github, Gitlab, etc) or to a remote clone (over SSH).


### list

`dvc exp list [--rev <rev>] [--all] [<git_remote>]` can be used to list available local or remote experiments.

* Experiments will be organized according to their parent/baseline commit (same as in `exp show`).
* If `git_remote` is provided, command will list remote experiments, otherwise it will list local experiments. `git_remote` should be either a Git remote name (i.e. `origin`) or a full Git repo URL (i.e. `https://github.com/my/repo.git`, supports all Git URL specs, HTTP/SSH/etc)
* If `--rev <revision>` is provided, all experiments derived from the specified revision will be listed (defaults to current HEAD).
* If `--all` is provided, all experiments (derived from any revision) will be listed.

### push

`dvc exp push [-f] <git_remote> <experiment>` can be used to push a single experiment to a Git remote.

* `git_remote` should be a Git remote or full Git URL.
* `experiment` should be the name of a local experiment
* If `-f/--force` is provided, the remote experiment will be overridden if it already exists. Otherwise, a pre-existing remote experiment will only be updated if it can be fast-forwarded. 
    * This is essentially the same as `git push origin <branch>` vs `git push --force origin <branch>`.
    * Fast-forwarding only applies to checkpoints in the event that I run some checkpoints, push them, then `resume` locally to generate more checkpoints, and then push again.
* Cached outputs and dependencies for the given experiment will be pushed to DVC remote storage by default. To skip this and only push to git, use `--no-cache`.
    * `-r/--remote`, `-j/--jobs`, `--run-cache` behave the same as with `dvc push` and can be used to control behavior when pushing DVC cache.

### pull

`dvc exp pull [-f] <git_remote> <experiment>` can be used to pull a single experiment from a Git remote.

* Args work the same as `dvc exp push`.
* Cached outputs and dependencies for the given experiment will be pulled from DVC remote storage by default. To skip this and only pull from git, use `--no-cache`.
    * `-r/--remote`, `-j/--jobs`, `--run-cache` behave the same as with `dvc push` and can be used to control behavior when pulling from DVC cache.


### Notes on sharing
 
* Github/Gitlab/etc do not support automatically triggering CI builds on pushed custom refs. To trigger a CI (i.e. CML) build, experiments must be converted to Git branches (via `dvc exp branch`) and then `git push`ed the usual way to trigger a build on branch push/pull request/etc.

## Known issues

See also: https://github.com/iterative/dvc/labels/experiments

## Examples

### Initial POC
[![asciicast](https://asciinema.org/a/ikIHTJZPgpOfMR6uGM9UXblyX.svg)](https://asciinema.org/a/ikIHTJZPgpOfMR6uGM9UXblyX)

### Parallel repro execution
[![asciicast](https://asciinema.org/a/aLTmgl4nL34MQ4NbeV8o2cU9c.svg)](https://asciinema.org/a/aLTmgl4nL34MQ4NbeV8o2cU9c)

### repro with command-line params
[![asciicast](https://asciinema.org/a/o8QginKcrSIolaSDiXmY3h6ST.svg)](https://asciinema.org/a/o8QginKcrSIolaSDiXmY3h6ST)

### Column ordering & sorting

```
❯ dvc exp show --include-params=train.seed,featurize --sort-by=featurize.max_features --sort-order desc --all-commits --no-pager
┏━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━┳━━━━━━━━━┳━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━┓
┃ Experiment            ┃ Created      ┃     auc ┃ train.seed ┃ featurize.max_features ┃ featurize.ngrams ┃
┡━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━╇━━━━━━━━━╇━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━┩
│ workspace             │ -            │ 0.58164 │ 20170428   │ 1500                   │ 3                │
│ executor-tree         │ Aug 28, 2020 │ 0.50822 │ 20170428   │ 1500                   │ 4                │
│ └── *41a9f4b          │ Aug 28, 2020 │       - │ 20170428   │ 456                    │ 5                │
│ 6d18fc1               │ Aug 24, 2020 │ 0.58164 │ 20170428   │ 1500                   │ 3                │
│ ├── 5840202           │ Aug 24, 2020 │ 0.50822 │ 20170428   │ 1500                   │ 4                │
│ ├── 3c8db11           │ Aug 24, 2020 │ 0.50298 │ 20170428   │ 500                    │ 4                │
│ └── *3b6e442          │ Aug 25, 2020 │       - │ 20170428   │ 123                    │ 5                │
│ 0562956               │ Aug 24, 2020 │ 0.61314 │ 20170428   │ 1500                   │ 2                │
│ ├── e6d1716           │ Aug 24, 2020 │ 0.58164 │ 20170428   │ 1500                   │ 3                │
│ └── *c34fd7e          │ Aug 25, 2020 │       - │ 20170428   │ 456                    │ 5                │
│ acd59eb               │ Jul 22, 2020 │ 0.61314 │ 20170428   │ 1500                   │ 2                │
...
│ 0-git-init            │ Jun 20, 2020 │       - │ 20170428   │ 1500                   │ 3                │
└───────────────────────┴──────────────┴─────────┴────────────┴────────────────────────┴──────────────────┘
```

### Checkpoints POC
[![asciicast](https://asciinema.org/a/OglsZBFwoIALfwsd98DdoipTn.svg)](https://asciinema.org/a/OglsZBFwoIALfwsd98DdoipTn)

### Sharing example
[![asciicast](https://asciinema.org/a/k3REVSPaiSiiSz5lYjTJZRpQJ.svg)](https://asciinema.org/a/k3REVSPaiSiiSz5lYjTJZRpQJ)