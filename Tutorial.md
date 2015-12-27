## To build and start the server
 1. Clone the repo: `git clone https://github.com/stanford-futuredata/macrobase.git`
 2. Build macrobase: `cd macrobase; mvn package`
    - Note: after the first build, `mvn compile` should be sufficient.
    - Note: if you update pom.xml, you can also run `mvn dependency:copy-dependencies` instead of `mvn package`.
    - Note: your IDE should have an option to import an existing Maven project. Point the import tool at `macrobase/pom.xml`.
 3. Load some data. Set up a postgres server on localhost with a database named `postgres`. Then run `python scripts/load_demo.py`.
   - Note: to manually inspect the data: `psql postgres` then run `\d sensor_data;` or `SELECT * FROM sensor_data LIMIT 10;`
 4. Start the MacroBase server: `bin/server.sh`
 5. Open <a href="localhost:8080">http://localhost:8080/</a> in your browser.

