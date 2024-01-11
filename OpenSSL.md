# OpenSSL Install and Use

## OpenSSL Installing

### Ubuntu

Install build-essential

Remove OpenSSL without KCMVP in Ubuntu

>`suao apt-get remove openssl`

Download make and make install in Ubuntu

> `sudo apt-get install build-essential` 

Install OpenSSL without KCMVP in Ubuntu and go to Downloads folder

OpenSSL Download Procedure

>`tar -zxvf openssl-1.0.2o_with_KCMVP.tar.gz`
>
>`cd openssl-1.0.2o`
>
>`sudo cp KCMVP/libkdnamicrypto.so /usr/lib`
>
>`./config`
>
>`make`
>
>`sudo make install`

## OpenSSL Using

### Ubuntu

>``