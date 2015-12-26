To build the project, get the last version on the *master* branch, then `$ cd framework`, and use one of the following commands:

- `make` or `make debug` to build the project with the logging module activated.
- `make nodebug` to build the project without the logging module.
- `make dll` to build the project as a `.so` dynamic library to be used more freely.

To build the documentation the easiest way is to use the doxywizard (doxygen) using the `cppframework/framework/` folder as root folder.