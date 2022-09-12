# Idea

Cloud storages (S3, GCS, Azure blob) do support file versioning. **Why don't use cloud versioning instead of DVC cache in the storage level while keeping the DVC cache locally?**

Motivation: Because of DVC name, many users consider DVC as data management and data versioning tool. They expect DVC to work with their existing datasets (for example, an existing directory in S3). They try DVC and stop using it because DVC requires them to convert the dataset to DVC cache.

More details:

1. In order to use DVC, customers have to give up human-readability of input dataset directory (in S3) and convert it to DVC-cache. Or duplicate data (see 2) without data lineage (see 3).
2. Data duplication: the human-readable dataset directory (that's usually still needed) plus DVC cache.
3. They need to support a workflow for synchronizing the directory and DVC cache.

# Core requirements

1. **Cloud only for data.** All data files in cloud looks the same as in local workspace: 1-1 mapping in terms of file names. Git files should NOT be in cloud.
2. **Git only for meta.** All metadata have to be in Git repository. No metadata in cloud: not in files, not in file attributes, not in cloud account settings, no temporary files in cloud.

# User workflow

With a regular dvc repository with data and new remote `myremote` setup on s3 or azure (gs is coming soon), run these two commands:

```sh
dvc remote modify myremote version_aware true  # enables support for versioning
dvc remote modify myremote worktree true  # tells dvc that this remote is like a plain snapshot of your data
```

Now, if you run

```sh
dvc push
```

you'll see that your remote looks like (no cryptic files, everything human-readable)

```
data.xml
datadir/another.zip
```

and your local corresponding dvcfiles have `version_id` field added to them by `dvc push`:

```
$ cat data.xml.dvc
outs:
- md5: 22a1a2931c8370d3aeedd7183606fd7f
  size: 14445097
  path: data.xml
  version_id: '2022-09-12T17:30:56.5561626Z'
```

This allows `dvc pull` to pull from cloud using a human-readable path with a particular `version_id` (e.g. `azure://mybucket/path/data.xml?version_id='2022-09-12T17:30:56.5561626Z'`).