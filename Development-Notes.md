## Profiling

Oracle recently released their Java Mission Control software, which is available on Mac OS X. To find the appropriate command, run `find /Library/Java -name jmc`. To run a Java program with their 'Flight Recorder' enabled, append `-XX:+UnlockCommercialFeatures -XX:+FlightRecorder` to the JVM arguments. `bin/profile/profile_streaming.sh` provides an example.

## Adding Images to Wiki

Clone the repo (`git clone https://github.com/stanford-futuredata/macrobase.wiki.git`), commit images to `img` subdirectory, link to them using relative link in Markdown (`img/myfolder/foo.png`).
