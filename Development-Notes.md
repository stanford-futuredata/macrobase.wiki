## Git Workflow

From Deepak:

"My workflow looks something like this. (Here I'm assuming that I'm on some branch wip and origin points to stanford-future-data/macrobase)"

    // I'm currently on branch wip; get latest changes from origin
    git fetch origin
    // Rebase change in wip on top of the existing master
    // ... or git pull --rebase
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

The MIT ISTC machines don't have Maven, Java 1.8, or the latest version of Postgres. As a possibly temporary workaround, I have installed binaries locally on the **istc9** host in `/data/pbailis/bin` and have set up a Postgres 9.5 instance in `/data/pbailis/pgdata` running on port 5050. For everything to work correctly, please copy the following to your `.bashrc`, or just copy mine from `~/pbailis/.bashrc` (and make sure to add `source ~/.bashrc` to `.bash_profile`):

    export PATH="/data/pbailis/bin:$PATH"
    export PGDATA=/data/pbailis/pgdata
    export PGPORT=5050
    export PGHOST=localhost
    export JAVA_OPTS="-Ddw.dbUrl=//localhost:$PGPORT/postgres -Xms128m -Xmx16G"

An rwx copy of the `stanford-futuredata/macrobase` repo is in `/data/pbailis/macrobase`.
You should have your own directory in `/data/` from which you can also clone the repo (``git clone git@github.com:stanford-futuredata/macrobase.git /data/`whoami` ``) and work privately.

A description of the Postgres tables is in `/data/pbailis/dataset-descriptions.txt`.

## Parquet Conversion via Spark SQL

PostgreSQL is slow for sparse column accesses, so we use Spark SQL to convert each table to Parquet, a columnar storage format.

In the UNIX shell, run:

    SPARK_CLASSPATH=postgresql-9.4.1207.jre6.jar bin/spark-shell --driver-memory 50G --executor-memory 50G --executor-cores 64

In the Spark shell, run (replacing `List()` with your list of tables):

    for(table <- List("campaign_expenditures", "fed_disbursements", "hubway_trips", "milan_telecom", "sensor_data_demo", "joined_cmt_data", "uk_road_accidents")) {
        println(s"Loading $table")
        var jdbcDF = sqlContext.load("jdbc", Map("url" -> "jdbc:postgresql://localhost:5050/postgres", "dbtable" -> table))
        jdbcDF.select("*").write.format("parquet").save(s"$table.parquet")
    }

## Running benchmarks and producing plots

 1. Running benchmarks is easy: just run `python execute_workflows.py` within the `bench` sub-directory. You can pick the workflows to run in `bench/config_parameters.py`. Please specify where the workflow is a batch or streaming job, its name, what the target attributes are, what the high and low metrics are, and what the base query is. In addition, `execute_workflows.py` sweeps over the parameters provided in `bench/sweeping_parameters.py`. Provide the name of the parameter, along with the range of parameters that you want to explore. (The dict can be left empty if you do not want to sweep over any parameters)

 2. To produce plots, pipe the output of the `execute_workflows.py` script to a file (eg, `results.txt`), then run `python produce_plots.py <results_file> <expected_output_directory>`. Be sure to choose the workloads you're interested in seeing graphs of. A graph will be produced for every swept parameter, with each graph containing as many lines as number of workloads chosen.

Note: All scripts should be run from the `bench/` sub-directory within `macrobase`.
   