
```
$dvc cloud create --type mem64gb --image python2-base-docker --cloud aws
New instance i-53c8d962 was selected as active
Waiting for a running status.
...............
```

```
$ dvc cloud describe
Active  Id          Type        State       Storage         IP public       IP private      
***    i-53c8d962  mem64gb    running                     54.166.78.104   172.31.59.211
```

```
$ dvc cloud run python model.py Posts.csv -o scores.csv
```

How to run in the cloud?
1. Copy a repository to a cloud machine.
2. Check out a proper branch (on a cloud machine).
3. Find all the dependency and copy to a remote machine.
`$ dvc pull --ssh-host 54.166.78.104 --ssh-dir ~/src/myproj data/Posts-train.tsv data/Posts-test.tsv`
4. Run the command (on a remote machine).

**For cloud run we need to implement ssh pull first.**

Create remote repo:

```
# Copy repository without caches (CAN WE DO THAT BY GIT REMOTE???)
$ dvc cloud remote create 54.166.78.104:~/src
```

Push data files to remote repo:

```
$ dvc push --remote 54.166.78.104:~/src data/Posts.tsv data/Posts.xml
```

Run command:

```
$ dvc cloud run python model.py Posts.csv -o scores.csv
```

Get the command outputs:

```
$ ???
```

Get the outputs from remote to local:

```
$ dvc pull --remote 54.166.78.104:~/src data/changed.txt
```