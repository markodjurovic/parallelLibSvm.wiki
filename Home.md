# NOTICE:
For some reasons on CENTOS 7 it doesn't work with AMD APP SDK version 3. So please use version 2.9

# Parallel libSVM

This is port of libSVM project where OpenCL is used to speed up calculations. This version requires OpenCL 1.2 capable device.
Required input is compatible with libSVM. Output is also compatible with libSVM. 

## Limitations

* Only training mode is supported (svm-train)
* One class is NOT supported
* Custom kernel is NOT supported
* All records in training file must have same number of features
* Skipping features is not supported
* Features must be ordered

## Example of training file records (two lines = two records)

0 1:0.180392 2:0.152941 3:0.00153664 4:0.00180556 5:0.0045098 6:0.141176 7:0.0980392 8:0.00195195 9:0.00277778 10:0.00542986 11:0.12549 12:0.145098

1 1:0.14902 2:0.133333 3:0.00512821 4:0.00571429 5:0.0042577 6:0.12549 7:0.0784314 8:0.00606061 9:0.00952381 10:0.00597572 11:0.113725 12:0.131373

## Performances

**Training file 500K records each record 12 features:**

Using parallelLibSvm: 2430s

Using libSVM with OpenMP 4 threads: 5729s

**Training file 500K records, each record 28 features:**

Using parallelLibSvm: 5316s

Using libSVM with OpenMP 4 threads: 15880s

**Comparison performed on:**

CPU: AMD Athlon II 651 X4, 3Ghz

Graphic card: Radeon R9 270

## Usage

In project root folder there is Configuration.xml file. Edit it, specify mode and kernel type you want to use. Specify platform and device ID you want to use. Then start it with:

`./parallelLibSvm -training <input_file> <output_file>`

List of supported devices you can get with:

`./parallelLibSvm -list`


## Build

### Requirements

* You need appropriate SDK for your OpenCL device.
* 64bit *nix operating system
* CMake version 3.0 or above
* gcc supporting c++11 features (tested with 4.9.2)
* Make

### Compile

Easiest way to do configuration is using terminal based UI for cmake called ccmake. Configuration for AMD platform and SDK installed in default path, looks something like this:

![Example](http://i969.photobucket.com/albums/ae180/markodjurovic/shadowdetection/snapshot1_zpsq9at5itu.png)

Do configuration (c), then generate make files (g)

quit ccmake and then perform:

`make`

# Updates
10/10/16 removed dependencies to opencv

# Contact:
Please fill free to contact me on markodjurovic@yahoo.com
