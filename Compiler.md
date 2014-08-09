```
# Compile file to stdout
$ khepri file.kep

# Get help
$ khepri --help

# Compile file to output file
$ khepri file.kep -o build/file.js

# Generate node package code in output
$ khepri file.kep -o build/file.js --package_manager=node

# Compile all *.kep files in a directory to an output directory
$ khepri lib -o dist
```

## Input and Output

### stdin and stdout
The default behavior of the Khepri compiler is to read khepri input from stdin and write ECMAScript output to stdout. This allows the Khepri compiler to be used in standard pipelines.

```
$ echo "\x -> x;" | khepri --package_manager=node | wc
```

### Input File
An Khepri input file may be provided as the first argument to the compiler:

```
# read my_file.kep and write to stdout
$ khepri my_file.kep
```

If the input file is a directory, then all sub `*.kep` files in that directory will be compiled:

```
# read all kep files recursively in lib, writing to stdout
$ khepri lib/
```

### Output File
The `-o` flag specifies an output file

```
# read my_file.kep and write to my_file.js
$ khepri my_file.kep -o my_file.js
```

When the input file is a directory and the output file is a directory, then all input file is written to files in the output directory relative to the input file.

```
# Consider this directory structure
lib/
    file1.kep
    non_kep_file.js
    file2.kep
    other_dir/
        file3.kep
```

```
$ khepri lib -o dist
```

```
# Will generate the following structure for output files.
dist/
    file1.js
    file2.js
    other_dir/
        file3.js
```

## File Watching
Instead of directly compiling input to output, the Khepri compiler can watch a file or directory for changes and auto compile changed files with the `-w` flag.

```
# Auto compile `my_file.kep` to `my_file.js` whenever `my_file.kep` changes
$ khepri -w my_file.kep -o my_file.js
```

All the standard flags and options will work, including watching an input directory and compiling to an output directory

```
# Auto compile any changed file in `lib` to an output file in `dist`
$ khepri -w lib -o dist
```

## Flags

### `--help`
```
$ khepri --help
```

Display help message with command line options overview

### `--version`
```
$ khepri --version
```

Print the version of Khepri used.

### `--package_manager=(node|amd)`
```
$ khepri lib -o dist --package_manager=amd
```

Specify which package manager Khepri should generate output for.