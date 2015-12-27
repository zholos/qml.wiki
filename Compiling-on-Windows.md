## With Cygwin

Run either `setup-x86.exe` or `setup-x86_64.exe` (either works on **w64**) from http://cygwin.com to install Cygwin.

Required packages:
  - `make`
  - `patch`
  - `python`
  - `curl` or `wget`
  - `mingw-gcc-fortran` or  
    `mingw64-i686-gcc-fortran` (for **w32**)
  - `mingw64-x86_64-gcc-fortran` (for **w64**)

```
$ cd /cygdrive/c/Users/.../qml
$ ./configure --build-blas
$ make
```

## With MSYS and MinGW

MSYS and MinGW come from the same project. The compiler is only for **w32**.

Run `mingw-get-setup.exe` from http://www.mingw.org to install MSYS and MinGW.

Required packages (`bin` class):
  - `msys-base`
  - `msys-patch`
  - `msys-wget`
  - `msys-openssl` (for `sha256sum`)
  - `mingw32-gcc-fortran`

Run `C:\MinGW\msys\1.0\msys.bat` to start the shell.

```
$ mount C:/MinGW /mingw
$ cd /C/Users/.../qml
$ ./configure --build-blas
$ make
```


## With MSYS and MinGW-w64

MinGW-w64 is a separate project. The compilers are for both **w32** and **w64**.

Run `mingw-get-setup.exe` from http://www.mingw.org to install MSYS.

Required packages (`bin` class):
  - `msys-base`
  - `msys-patch`
  - `msys-wget`
  - `msys-openssl` (for `sha256sum`)

Run `mingw-w64-install.exe` from http://mingw-w64.sourceforge.net to install MinGW-w64. Choose the appropriate architecture.

Run `C:\MinGW\msys\1.0\msys.bat` to start the shell.

```
$ mount C:/MinGW /mingw
$ mount C:/Progra~1/mingw-w64/.../mingw?? /mingw-w64  # no spaces
$ export PATH=$PATH:/mingw-w64/bin:/mingw-w64/opt/bin
$ cd /C/Users/.../qml
$ ./configure --build-blas
$ make
```


## With MSYS2

MSYS2 is an independent rewrite of MSYS. It includes MinGW-w64 compilers for both **w32** and **w64**.

Follow instructions at https://msys2.github.io to install MSYS2. Choose 32-bit or 64-bit to match Windows, not q.

Required packages:
  - `tar`
  - `make`
  - `patch`
  - `mingw-w64-i686-gcc-fortran` (for **w32**)
  - `mingw-w64-x86_64-gcc-fortran` (for **w64**)

```
$ export PATH=$PATH:/mingw32/bin:/mingw64/bin
$ cd /C/Users/.../qml
$ ./configure --build-blas
$ make
```
