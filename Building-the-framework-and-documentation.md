# Dependencies

To build the framework, you need:
- python 3.4.1+ (to create the header file)
- ssl
- curl
- pthread (by default on UNIX)

# Building the framework

To build the framework as a dynamic library, use:
```
$ cd framework/
$ make dll
```

Then use `dist/cppframework.so` file to link the framework in your project.

# Generating the documentation

To generate the documentation, you need `doxygen`.
```
$ cd framework/
$ make doc
```

The doxygen documentation will be in the `doc/` folder.

Note that this entire wiki is not exhaustive. It gives a global vision of what the framework offers by giving short examples, but to completely use it, you should use the documentation.

# Generating the header file

There are too much header files in the framework itself to be used easily. This is why there is a python script generating a single header file.

```
$ cd framework/
$ make headerify
```

The header file will be generated as `dist/cppframework.hh`. It is generated automatically when compiling the framework.