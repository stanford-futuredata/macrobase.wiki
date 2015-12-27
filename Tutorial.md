## To build and start the server
 1. *Clone the repo:* `git clone https://github.com/stanford-futuredata/macrobase.git`
 2. *Build MacroBase:* `cd macrobase; mvn package`
    - Note: after the first build, `mvn compile` should be sufficient.
    - Note: if you update pom.xml, you can also run `mvn dependency:copy-dependencies` instead of `mvn package`.
    - Note: your IDE should have an option to import an existing Maven project. Point the import tool at `macrobase/pom.xml`.
 3. *Load some data.* Set up a postgres server on localhost with a database named `postgres`. Then run `python scripts/load_demo.py`.
   - Note: to manually inspect the data: `psql postgres` then run `\d sensor_data;` or `SELECT * FROM sensor_data LIMIT 10;`
 4. *Start the MacroBase server:* `bin/server.sh`
 5. *Connect to the GUI:* Open [http://localhost:8080/](http://localhost:8080/) in your browser.

## MacroBase GUI
 1. *Configure the data source.* MacroBase pulls data from a view defined by the 'Base Query' field. For our demo data, set 'Base Query' to `SELECT * FROM sensor_data;` and press `submit`.
<img src="img/tutorial/basequery-demo.png" width="400">
 2. *Explore some sample data.* You can explore a sample of the data by pressing `sample`.
<img src="img/tutorial/explore.png" width="800">
   - Note: you can hide columns by clicking on their header name, or unhide them by clicking on their names in the 'Hidden Columns' list. You can hide all columns by clicking 'mark all' and unhide all by clicking 'clear'.
<img src="img/tutorial/explore-hidden.png" width="800">
   - Note: you can fetch more rows by clicking 'more rows' at the bottom of the page.
3. *Analyze some data.* Let's say we want to find sensors with high power drain. We first select the 'power drain' column and mark it as a "Hi" 'Target Metric' by clicking the corresponding up arrow. We can correlate readings with high power drains with other attributes. Select the 'device_id', 'state', 'model', and 'firmware_version' columns as "Clustering Attributes" to correlate with by clicking the corresponding "+" button. Your screen should look like this:
<img src="img/tutorial/power-selected.png" width="800">


   
