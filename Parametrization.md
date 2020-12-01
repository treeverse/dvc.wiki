Parametrization is an experimental feature. Please enable with the following if you want to try:
```console
$ dvc config feature.parametrization true
```
> Warning: The feature is going through rapid development, so the feature might not be very stable or might change in the future without any notice. Also note that this feature is not 100% compatible with all of the DVC commands, especially those that require modifying to the `dvc.yaml`.

The interpolation can be done using `vars` section inside the `dvc.yaml` file, or from `params.yaml` file which is loaded by default, if it exists.

#### Expression Syntax
 ```bash
 ${var}
 # nested values can be accessed through `. (period)
 ${var.name}
 # list uses "[]" syntax, which is just a sugar syntax for "."
 ${var.list[0]}
 # escape parametrization
 \${HOME}
 ```

#### Parametrization
Let's say we have a `params.yaml` with following contents:
```yaml
models:
  us:
    thresh: 10
    filename: "model-us.hdf5"
```

So, if you want to use those values in `dvc.yaml`, you can just do:
```yaml
stages:
  build-us:
    cmd: >- 
      python script.py
      --out ${models.us.filename}
      --thresh ${models.us.thresh}
    outs:
      - ${models.us.filename}
```

This above stage will be interpolated by default from the contents of the `params.yaml` if it exists and will be able to track those values over time from this `${}` expression.

#### Global `vars` section
`vars` section allows you to specify parameters to use for interpolation. `vars` section allows you to have a list of either a path to a params file or a dictionary. If it's a file,
it'll be imported for interpolation and are kept in a global object which is then merged
recursively. If it's a dictionary, it is similarly merged recursively. 

Note that even though it merges them recursively, it does not allow redefining variables
and might throw `OverwriteError`.

Also note that `params.yaml` file is always loaded at first by default, if it exists.
This *global object* will be made available to all the stages later when they are evaluated.

The usage of the values specified locally as dictionary won't be automatically tracked, i.e. won't show up on `params diff` for example.

```yaml
vars:
  - params.yaml
  - models:
      gb:
        thresh: 15
        filename: "model-gb.hdf5"

stages:
  # ... (assume `build-us` stage exists already)
  build-gb:
    cmd: >- 
      python script.py
      --out ${models.gb.filename}
      --thresh ${models.gb.thresh}
    outs:
      - ${models.gb.filename}
```

The params can also be loaded partially with the expressions shown as in the following examples:
```yaml
vars:
  - test_params.yaml:Train  # available as `Train` for interpolation
  - test_params.yaml:models,datasets  # makes `models` and `datasets` available
```

#### foreach `...` do
The syntax is `foreach` and `do` (they come in pairs). Foreach takes an iterable value (list or dictionary) and iterates through it.

```yaml
stages:
  echo:
    foreach:
      - foo
      - bar
      - baz
    do:
      cmd: echo ${item}
```

While iterating through a loop with a list, it makes the value available through `${item}` and can be passed through `${item}` interpolation. The name of the generated stages will have `-${item}` suffix (in above example: `echo-foo`, `echo-bar`, `eco-baz`, etc).

While iterating a dictionary, an additional parameter `${key}` is made available too.
The name of the generated stages will have `-${key}` suffix.

```yaml
stages:
  build:
    foreach:
      gb:
        thresh: 15
        filename: "model-gb.hdf5"
      us:
        thresh: 10
        filename: "model-us.hdf5"
    do:
      cmd: >- 
          python script.py
          --out ${item.filename}
          --thresh ${item.thresh}
      outs:
          - ${item.filename}
```

Here, the `item` variable has whole of the content of the `gb` on one iteration whereas content of the `us` on another iteration. The stage names will be generated as `build@gb` and `build@us` successively. 

Since these values are coming from within the dvc.yaml, these do not need to be auto-tracked, and thus `params diff/show` won't display these.

#### foreach iteration from values in params.yaml
You can also directly access the values from params.yaml in `foreach`, iterate through it and automatically track them too.
```yaml
stages:
  build:
    foreach: ${models}
    do:
      cmd: >- 
          python script.py
          --out ${item.filename}
          --thresh ${item.thresh}
      outs:
          - ${item.filename}
```

DVC will automatically figure out what `item.filename` means, and will track `models.{gb, us}.{filename,thresh}` and will show on `params diff`.

#### set and set-ladder

> Note that this is not expected to be in the final release, and is provided as-is without considerations.
> If having a way to declare an interpolated variable is important for your workflow or the feature, it'd be great to open a new feature request.

DVC currently does not allow nested interpolation. So, to workaround this, DVC provides a `set` keyword, that allows you to add values or make an alias to different values coming from `params.yaml`/`vars`, etc.

The `set` keyword is only supported inside stage definition or inside `do` keyword.

1. Passing values to a stage
```yaml
stages:
  build-us:
    set:  # optional
      base_url: http://yann.lecun.com/exdb/mnist
      download_loc: data/downloads
    cmd: wget ${base_url} -O ${download_loc}/us
```

```yaml
stages:
  build:
    set: # optional
      # here, it might affect all of the stages generated by the foreach
      base_url: http://yann.lecun.com/exdb/mnist
    foreach: ${models}
    do:
      set:  # optional
        # this will only affect one instance/iteration of a stage
        download_loc: data/downloads
      cmd: >- 
          python script.py
          --out ${item.filename}
          --thresh ${item.thresh}
        --url ${base_url}
      outs:
          - ${item.filename}
```


2. Making an alias to already existing values
```yaml
stages:
  build-us:
    set:
      # now, `us` will be available to the stage definition
      us: ${models.us}
    cmd: >- 
      python script.py
      --out ${us.filename}
      --thresh ${us.thresh}
    outs:
      - ${us.filename}
```

  You can have multiple aliases too.
```yaml
stages:
  build-us:
    set:
      # now, `us` and `filename` are both available
      us: ${models.us}
      gb: ${models.gb}
      filename: ${us.filename}
```

Remember that the order of alias matters, you have to first create an alias to create further aliases from it:
```
set:
  # This is illegal, order matters
  filename: ${us.filename}
  us: ${models.us}
```

Also note that `set` only allows a single interpolation string, or a non-interpolated + flat list/dict (not nested).

####  Stage-Local `vars` section 
The local `vars` section works similar to the global `vars` section. The data is loaded recursively (which is branched-out from the global object). The merged object is made available to the local stage only. And, the DVC is able to keep track of the parameters that were used in the expansion.

```yaml
stages:
  build-us:
    set:
      # now, `us` will be available to the stage definition
      us: ${models.us}
    cmd: >- 
      python script.py
      --out ${us.filename}
      --thresh ${us.thresh}
    outs:
      - ${us.filename}
    vars:
      - params.json
      - out: "output.txt"
```

Here, `params.json` is also merged together with `params.yaml` and `vars`/`set` (if they exist).

#####  `wdir` and caveats

There's an interesting ~~confusing~~ thing if  `wdir` is templatized. The `vars` section depends on `wdir`. So, if `wdir` is itself templatized, the `wdir` can only be interpolated using `params.yaml`/ global `vars` section, **as the values from local `vars` has not been loaded yet**.

Also, `foreach` can only interpolate the values from the global context (`params.yaml` or from `vars` or from `foreach` itself). The `vars` section is not loaded when `foreach` is evaluated.

#### Limitations on auto-tracking right now

- Autotracking is limited to primitive values from a dictionary/list (i.e. set/list/number/strings/bool, etc.)
- `key` of the dictionary cannot be tracked.
- A dictionary or a list on itself cannot be tracked.


#### Known Issues

1. [#5006](https://github.com/iterative/dvc/issues/5006) - If the interpolated value is not a string in the params file, DVC will fail with a validation error.
Let's say, you have params with the following values:
```yaml
# params.yaml
msg: true

# dvc.yaml
stages:
  echo:
    cmd: ${msg}
```

It might fail with the error similar to the following:

```console
Running stage 'echo' with command:
        True
ERROR: failed to reproduce 'dvc.yaml': expected str, bytes or os.PathLike object, not bool
```

The workaround for `cmd` is to add an empty space (if possible) and in `deps/outs`, add a "./" before the syntax.
Is there any need for the value to be not a string? 

#### Order of the Evaluation
1. If `params.yaml` exists next to the `dvc.yaml`, it is loaded.
2. The `vars` section is read in order. If it's a file, it is read and merged _recursively_.
    The `vars` section also allows a dictionary, which is also merged _recursively_.
3. DVC proceeds to evaluate stage.
4. If `set` keyword exists, it is evaluated first.
5. If `foreach` exists, the value in it is evaluated. Then `item` and `key` is made available to the stages.
6. In case of `foreach`,  if `set` exists inside the `do`, it is evaluated.
7. `wdir` is evaluated if it's interpolated. This will now affect the location where files in `vars` section is read.
8. The `vars` section is read, similarly to the step 2).
9. The rest of the stage items are evaluated.