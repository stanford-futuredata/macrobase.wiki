## Git Workflow

From Deepak:

"My workflow looks something like this. (Here I'm assuming that I'm on some branch wip, and I have two remotes -- deepakn94 which is my personal remote, and origin which is *the* remote (pointing to stanford-future-data/macrobase)"

    // I'm currently on branch wip; get latest changes from origin
    git fetch origin
    // Rebase change in wip on top of the existing master
    git rebase -i origin/master
    // Get back to master
    git checkout master
    // Merge wip with master (using the "fast-forward only" option)
    git merge --ff-only wip
    // Now can push to origin/master
    git push origin master

## Profiling

Oracle recently released their Java Mission Control software, which is available on Mac OS X. To find the appropriate command, run `find /Library/Java -name jmc`. To run a Java program with their 'Flight Recorder' enabled, append `-XX:+UnlockCommercialFeatures -XX:+FlightRecorder` to the JVM arguments. `bin/profile/profile_streaming.sh` provides an example.

## Adding Images to Wiki

Clone the repo (`git clone https://github.com/stanford-futuredata/macrobase.wiki.git`), commit images to `img` subdirectory, link to them using relative link in Markdown (`img/myfolder/foo.png`).

## MIT ISTC Setup

The MIT ISTC machines don't have Maven, Java 1.8, or the latest version of Postgres. As a possibly temporary workaround, I have installed binaries locally on the **istc3** host in `/data/pbailis/bin` and have set up a Postgres 9.5 instance in `/data/pbailis/pgdata` running on port 5050. For everything to work correctly, please copy the following to your `.bashrc`, or just copy mine from `~/pbailis/.bashrc`:

    export PATH="/data/pbailis/bin:$PATH"
    export PGDATA=/data/pbailis/pgdata
    export PGPORT=5050
    export PGHOST=localhost
    export JAVA_OPTS="-Ddw.dbUrl=//localhost:$PGPORT/postgres -Xms128m -Xmx16G"

An rwx copy of the `stanford-futuredata/macrobase` repo is in `/data/pbailis/macrobase`.