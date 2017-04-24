> Wiki

# Slocum Glider Utilities

Repository of miscellaneous utilities for managing and processing Slocum glider data.

An in-depth discussion of the Slocum glider native file format and conversion process can be found [here](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer).

See the [Cookbook](https://github.com/kerfoot/slocum-utils/wiki/Cookbook) for working examples or the [Cheatsheet](https://github.com/kerfoot/slocum-utils/wiki/convertDbds.sh-Cheatsheet) to get started quickly.

## Contents

- [convertDbds.sh](#converting-and-merging-binary-data-files): bash script for converting and merging Slocum glider binary data files to ascii.
- [sortDbds.sh](#chronological-sorting-of-binary-data-files): bash script for chronologically sorting Slocum glider binary data files.

### Converting and Merging Binary Data Files

[convertDbds.sh](https://github.com/kerfoot/slocum-utils/blob/master/dbd/convertDbds.sh) is a bash script used to convert Slocum binary data files to ascii and merge the flight and science datasets.  

Detailed documentation can be found using:

    > convertDbds.sh -h

Default usage is as follows:

    > convertDbds.sh BINARY_SOURCE_DIR ASCII_DEST_DIR

This will convert all binary files in <b>BINARY_SOURCE_DIR</b>, merge the flight and science data sets (if found) and write the individual ascii segment files to <b>ASCII_DEST_DIR</b>.

The script has a number of options to allow for the filtering of unwanted sensors, which can result in significantly smaller file sizes, as well as creating Matlab-compatible files.

### Chronological Sorting of Binary Data Files

[sortDbds.sh](https://github.com/kerfoot/slocum/blob/master/sortDbds.sh) is a bash script that parsed the header lines of one or more Slocum glider binary data files and displays the results to STDOUT.  This output can then be sorted and passed to awk to provide the chronologically ascending sorted file order, i.e.:

    > sortDbds.sh | sort | awk '{print $2}'

See:

    > sortDbds.sh -h

for a full description of the script and options.

