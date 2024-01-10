# OpenSSL Install and Use

## Ubuntu 14.04 32bit

### Install build-essential

remove OpenSSL without KCMVP in Ubuntu

`suao apt-get remove openssl`

`sudo apt-get install build-essential`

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