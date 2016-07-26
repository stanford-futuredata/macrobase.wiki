This is a work in progress.

If you're just getting started, please check out the [Tutorial](https://github.com/stanford-futuredata/macrobase/wiki/Tutorial).

## Running from the command line

Many MacroBase features, such as the CSV loader, need to be run from the command line. To run from the command line, from the root of the macrobase source tree, run the command 'bin/batch.sh conf/batch.yaml'.

The file `conf/batch.yaml` (which you can replace with another) describes the actual query; everything that is input in the GUI can be input in this file via a text editor or programmatically via a script.

You can override the configuration file by passing in additional command line arguments to Java; for example, `-Dmacrobase.loader.db.url=localhost:9999`. The MacroBase scripts check for these arguments automatically in the `JAVA_OPTS` environment variable.

## Running the CSV loader

To use the CSV loader, we need to tell MacroBase to use the CSV loader instead of the default SQL loader and we also need to tell it which file to read. The two key lines to accomplish this are:

    macrobase.loader.loaderType: CSV_LOADER
    macrobase.loader.csv.file: /path/to/my.csv

We put these lines in the configuration file as above. You can see an example at:
https://gist.github.com/pbailis/d5fff8d5662ea70e7a053f67da8b44be

MacroBase expects each CSV to begin with a line containing the column titles (called a "CSV header"), followed by one value per line. For example:

    device_name, reading1, reading2, reading3
    d1, 1, 2, 3
    d2, 2, 2, 3
    d3, 2, 2, 3

MacroBase uses the CSV header to know what entries correspond to the metrics and attributes you select in the configuration file.
