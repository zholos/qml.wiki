## With GCC binary packages

Install the native command-line developer tools by running `gcc` or `xcode-select --install` and choosing "Install" at the prompt.

Install GFortran using one of the installers at http://gcc.gnu.org/wiki/GFortranBinaries#MacOS.

OS X includes native BLAS and LAPACK (vecLib), but LAPACK is compiled in such a way that `xerbla()`, the error callback, can't be overridden by qml. This leads to LAPACK error messages being printed before q errors raised by qml. For example:
```
q).qml.minv()
** On entry to DGETRF, parameter number  4 had an illegal value
'type
q)
```

Therefore, building LAPACK (but not necessarily BLAS) from source is recommended.
```
$ ./configure --build-lapack
$ make
```

The GFortran installer includes `gcc` too. It can be used if the system `gcc` (Clang) doesn't work:
```
$ ./configure --build-lapack CC=/usr/local/gfortran/bin/gcc
$ make
```
