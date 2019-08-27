Some links that @mroutis thought they were cool and relevant to DVC (this is a quick dump to share, might not be that useful, who knows):

- [git for windows - symlinks](https://github.com/git-for-windows/git/wiki/Symbolic-Links)
- [gnu coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.pdf#Common%20options)
- [dependency graph](https://en.wikipedia.org/wiki/Dependency_graph)
- [mtime](https://apenwarr.ca/log/20181113)
- [difference between mtime and ctime](https://www.quora.com/What-is-the-difference-between-mtime-atime-and-ctime)
- [data storage](https://en.wikipedia.org/wiki/Computer_data_storage)
- [Content-addresable Storage](https://en.wikipedia.org/wiki/Content-addressable_storage)
- [debunking make](https://github.com/SCons/scons/wiki/FromMakeToScons)

- [git from bottom up, might be interesting a DVC from bottom up](http://ftp.newartisans.com/pub/git.from.bottom.up.pdf)

- [Sake documentation](http://tonyfischetti.github.io/sake/sake-doc.html): Good documentation about workflows.
- [git-lfs Wiki](https://github.com/git-lfs/git-lfs/wiki)
- [Attaca - Hashsplitting](https://sdleffler.github.io/Hashsplitting/)
- [Python - File and directory access](https://docs.python.org/3/library/filesys.html)
- [Python - OS interface](https://docs.python.org/3.7/library/os.html#module-os)

Other projects:
- [sacred](https://github.com/IDSIA/sacred)
- [randopt](https://github.com/seba-1511/randopt)
- [Sumatra](https://pythonhosted.org/Sumatra/)
- [Git-annex](https://git-annex.branchable.com/)
- [Git-LFS](https://git-lfs.github.com/)
- [Attaca](https://github.com/sdleffler/attaca)
- [Dagster](https://medium.com/@schrockn/introducing-dagster-dbd28442b2b7)


**Other stuff / notes / observations**:

- Key value cache/revisions storage
  + `key`: MD5 checksum of an object/file
  + `value`: Plain content of the object/file

- Git is no suitable for huge files:
  + Large binary files tend to be not very deflatable
  + `xdelta` tries to load the entire content of a file into memory at once
  + GitHub currently enforces a 2 GiB size limit per-object
  + Windows client corrupts files > 4Gb (using `git-lfs`)

- Race conditions can cause data lost
- Hashsplitting works great for hashing large files
