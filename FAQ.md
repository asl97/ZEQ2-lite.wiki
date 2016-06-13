### Is this the official 'insert word here'?
Probably no, the stuff listed in this FAQ are mostly just guesses.

### Should I create issue report here?
Probably no, you should probably report them at the official issue reporting place which at the time of writing this is a forum at http://zeq2.com/lite/forums/viewforum.php?f=1&sid=fa8d4f57f53f59e1e8e8babf62b63f08

How they keep track of issue reported? I don't know.

### Should I create a pull request here?
Probably no, this is meant mostly for read only mirror of the official repo.

It's a pain when you just want to check a single file from the past using svn

### High cpu usage
The main cause seem to be the fps setting, check your `zeq2config.cfg` and reduce the `seta com_maxfps`.

### How to build it
I don't know, the current head doesn't build for me (asl97).

however the latest stable does build for me (asl97), first checkout the git repo then just run the build script.

windows:
```
IDK
```

Linux:
```bash
git checkout Revision-1536
make
```