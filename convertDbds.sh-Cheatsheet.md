> [Wiki](https://github.com/kerfoot/slocum-utils/wiki) ▸ **convertDbds.sh Cheatsheet**

No frills usage examples of convertDbds.sh

# Contents
+ [Assumptions](#assumptions)
+ [Default Usage](#default-usage)
+ [Specify Alternate Output File Extension](#specify-alternate-output-file-extension)
+ [Filter Sensors in Output Files](#filter-sensors)
+ [Specify Sensor List .cac Directory Location](#specify-sensor-list-cac-directory-location)

## Assumptions

1. <b>SOURCEDIR</b> contains the binary flight and (optionally) science data files
2. <b>DESTDIR</b> is a pre-existing location to which you would like to write the converted and merged ascii table files

## Default Usage  

The default form of convertDbds.sh is:

    convertDbds.sh SOURCEDIR DESTDIR

and will result in the binary flight/science data file pairs in <b>SOURCEDIR</b> will be converted, merged and written to SOURCEDIR.  The ascii table files will have a '.dat' extension.

## Specify Alternate Output File Extension

Same as the [default usage](#default-usage), but change the ascii table file extension to '.mrg':

    convertDbds.sh -e mrg SOURCEDIR DESTDIR

## Filter Sensors

Same as the [default usage](#default-usage), but limit the sensors to those contained in a newline separated sensor list such as [this example](https://github.com/kerfoot/slocum-utils/blob/master/resources/ctd-sensor-list.txt):

    convertDbds.sh -f /PATH/TO/ctd-sensor-list.txt SOURCEDIR DESTDIR

## Specify Sensor List .cac Directory Location

Same as the [default usage](#default-usage), but let the user specify the location of the sensor list .cac directory that either contains the sensor list .cac or will be the location that the sensor list .cac file will be written if contained in the source flight and science binary files:

    convertDbds.sh -c /PATH/TO/USER/SPECIFIED/CAC/DIRECTORY SOURCEDIR DESTDIR
