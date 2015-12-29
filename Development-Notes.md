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