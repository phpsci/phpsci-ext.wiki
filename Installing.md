#### Compiling

Clone the repository, `cd` to the source folder and:
```commandline
$ phpize
$ ./configure
```
Change the `CFLAGS` within Makefile from
```cmake
CFLAGS = -g -O0
```
to
```cmake
CFLAGS = -g -O0 -lopenblas
```
```commandline
$ make clean
$ make
$ make install
```
> Don't forget to check if the extension is enabled in your php.ini file.

> **Apache/NGINX Users:** Don't forget to restart your services.
