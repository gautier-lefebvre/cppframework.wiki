# Building the framework

To build the framework as a dynamic library, use:
```
$ cd framework/
$ make dll
```

Then use the `framework/dist/cppframework.so` file to link the framework in your project.

# Generating the documentation

To generate the documentation, you need `doxygen`.
```
$ cd framework/
$ make doc
```

The doxygen documentation will be in the `framework/doc/` folder.

# Generating the header file

There are too much header files in the framework itself to be used easily. This is why there is a python script generating a single header file.

```
$ cd framework/
$ make headerify
```

The header file will be generated as `framework/dist/cppframework.hh`. It is generated automatically when compiling the framework.