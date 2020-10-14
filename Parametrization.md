Parametrization is an experimental feature, which uses `${var}` syntax, and is interpolated from `params.yaml` where the `dvc.yaml` file is located, or through the files specified in "params" section of the stages.

The interpolated variables are automatically considered as a params dependency, in that it will be rerun when any of the values change.

#### Configuration

It's hidden behind a flag. Do following to enable it:
```console
$ dvc config feature.parametrization true
```

#### Expression Syntax

eg: `${var}`

Nested values can be accessed through `.`(period). eg: `${var.name}`.
List uses similar syntax, eg: `${var.list.0}` (`${var.list[0]}` is planned, but will come at a very late stage).
