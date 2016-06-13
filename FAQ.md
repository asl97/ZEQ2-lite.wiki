### Is this the official 'insert word here'?
Probably no, the stuff listed in this FAQ are mostly just guesses.

### Should I create issue report here?
Probably no, you should probably report them at the official issue reporting place which at the time of writing this is a forum at http://zeq2.com/lite/forums/viewforum.php?f=1&sid=fa8d4f57f53f59e1e8e8babf62b63f08

How they keep track of issue reported? I don't know.

### Should I create a pull request here?
Probably no, this is meant mostly for read only mirror of the official repo.

### Why was this repo created?
This was created as a backup in case anything happen to the official repo.

It can also be use to point out a specific file in a point of time.

It is also faster to clone the repo and checkout the repo to a specific point of time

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