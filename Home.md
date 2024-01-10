# OpenSSL Install and Use

## Ubuntu 14.04 32bit

### Install build-essential

Remove OpenSSL without KCMVP in Ubuntu

`suao apt-get remove openssl`

Download make and make install in Ubuntu

`sudo apt-get install build-essential`

OpenSSL Download Procedure

`tar -zxvf openssl-1.0.2o_with_KCMVP.tar.gz`

`cd openssl-1.0.2o`

`sudo cp KCMVP/libkdnamicrypto.so /usr/lib`

`./config`

`nano Makefile -> EX_LIBS= -ldl -lkdnamicrypto`

`export LD_LIBRARY_PATH=/usr/lib/libkdnamicrypto.so:$LD_LIBRARY_PATH`

`make`

`sudo make install`

### Using in Ubuntu

``

``