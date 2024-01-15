# OpenSSL & MbedTLS Install and Use

## OpenSSL Installing

### in Ubuntu 14.04 32bit

Install build-essential

Remove OpenSSL without KCMVP in Ubuntu

>`suao apt-get remove openssl`

Download make and make install in Ubuntu

> `sudo apt-get install build-essential` 

Install OpenSSL with KCMVP in Ubuntu and go to Downloads folder

OpenSSL Download Procedure

>`tar -zxvf openssl-1.0.2o_with_KCMVP.tar.gz`
>
>`cd openssl-1.0.2o`
>
>`sudo cp KCMVP/libkdnamicrypto.so /usr/lib`
>
>`./config`
>
>`nano Makefile` ->
>
>EX_LIBS= -ldl -lkdnamicrypto
>
>`export LD_LIBRARY_PATH=/usr/lib/libkdnamicrypto.so:$LD_LIBRARY_PATH`
>
>`make`
>
>`sudo make install`

## OpenSSL Using

### in Ubuntu 14.04 32bit

Make CA

>`mkdir openssl`
>
>`cd openssl`
>
>`mkdir ca client server`
>
>`cd ca`
>

Directory 'ca'

>`openssl ecparam -out ca.key -name prime256v1 -genkey`
>
>`openssl req -x509 -new -key ca.key -out ca.crt -outform PEM -days 365`
>
>`cd ../client`
>

Directory 'client'

>`openssl ecparam -out client.key -name prime256v1 -genkey`
>
>`openssl req -new -nodes -key client.key -outform PEM -out client.csr`
>
>`openssl x509 -days 365 -req -out client.crt -signkey client.key -CA ../ca/ca.crt -CAkey ../ca/ca.key -CAcreateserial -in client.csr`
>
>`cd ../server`

Directory 'server'

>`openssl ecparam -out server.key -name prime256v1 -genkey`
>
>`openssl req -new -nodes -key server.key -outform PEM -out server.csr`
>
>`openssl x509 -days 365 -req -out server.crt -signkey server.key -CA ../ca/ca.crt -CAkey ../ca/ca.key -CAcreateserial -in server.csr`

Make Client and Server code

>`gcc -o client client.c -lssl  -lcrypto -lepowercrypto -ldl`
>
>`gcc -o server server.c -lssl  -lcrypto -lepowercrypto -ldl`

# MbedTLS Install and Use

## MbedTLS Installing

### Ubuntu

Install build-essential

Remove MbedTLS without KCMVP in Ubuntu

>`suao apt-get remove libmbedtls-dev`

Download make and make install in Ubuntu

> `sudo apt-get install build-essential` 

Install MbedTLS without KCMVP in Ubuntu and go to Downloads folder

> `wget https://tls.mbed.org/download/mbedtls-2.26.0-gpl.tgz`
> 
> or
> 
> `curl -O https://tls.mbed.org/download/mbedtls-2.26.0-gpl.tgz`

Download libepowercrypto in Downloads Folder

> `nano programs/Makefile` ->
>
>LDFLAGS ?= -lepowercrypto -> LDFLAGS ?= -L/home/<user>/Downloads -lepowercrypto
>
> `nano tests/Makefile` ->
>
>LDFLAGS ?= -lepowercrypto -> LDFLAGS ?= -L/home/<user>/Downloads -lepowercrypto

If you have not a python

> `sudo apt-get install python2.7`
> 
> `sudo ln -s /usr/bin/python2.7 /usr/bin/python2`

MbedTLS Download Procedure

> `tar -zvxf mbedtls-2.26.0-gpl.tgz`
> 
> `cd mbedtls-2.26.0`
> 
> `make`
> 
> `sudo make install`
> 
> `cp -r include/KDN/ /usr/local/include/mbedtls`

## MbedTLS Using

### Ubuntu

>`export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH`
>
>`gcc -o server server.c -lmbedtls -lmbedcrypto -lmbedx509 -lepowercrypto`
>
>`gcc -o client client.c -lmbedtls -lmbedx509 -lmbedcrypto -lepowercrypto`