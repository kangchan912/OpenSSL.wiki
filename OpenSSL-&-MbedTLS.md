# OpenSSL & MbedTLS with KCMVP Install and Use

## OpenSSL with KCMVP Installing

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

## OpenSSL with KCMVP Using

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

## MbedTLS with KCMVP Installing

### Ubuntu 64bit

Install build-essential

Remove MbedTLS without KCMVP in Ubuntu

>`suao apt-get remove libmbedtls-dev`

Download make and make install in Ubuntu

> `sudo apt-get install build-essential` 

Install MbedTLS with KCMVP in Ubuntu and go to Downloads folder

Download libepowercrypto in Downloads Folder

Copy and Paste libepowercrpto file in /usr/local/lib

> `cp /home/pin/Downloads/libepowercrypto.so /usr/local/lib`
>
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

## MbedTLS with KCMVP Using

### Ubuntu 64bit

>`export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH`
>
>`gcc -o server server.c -lmbedtls -lmbedcrypto -lmbedx509 -lepowercrypto`
>
>`gcc -o client client.c -lmbedtls -lmbedx509 -lmbedcrypto -lepowercrypto`

# OpenSSL & MbedTLS without KCMVP Install and Use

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
>

Directory 'server'

>`openssl ecparam -out server.key -name prime256v1 -genkey`
>
>`openssl req -new -nodes -key server.key -outform PEM -out server.csr`
>
>`openssl x509 -days 365 -req -out server.crt -signkey server.key -CA ../ca/ca.crt -CAkey ../ca/ca.key -CAcreateserial -in server.csr`

Make Client and Server code

>`gcc -o client client.c -lssl  -lcrypto -ldl`

## MbedTLS Install

### Ubuntu 64bit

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

MbedTLS Download Procedure

> `tar -zvxf mbedtls-2.26.0-gpl.tgz`
> 
> `cd mbedtls-2.26.0`
> 
> `make`
> 
> `sudo make install`

or

> `sudo apt-get install libmbedtls-dev`

## MbedTLS Using

### Ubuntu 64bit



========================================================================================

mkdir certs

cd certs

export OPENSSL_CONF=/etc/ssl/openssl.cnf

make ca pem

openssl genrsa -out ca.key.pem 4096

openssl req -new -key ca.key.pem -out ca.csr.pem

openssl x509 -req -days 3650 -sha256 -extensions v3_ca -signkey ca.key.pem -in ca.csr.pem -out ca.cert.pem

make server pem

openssl genrsa -out server.key.pem 2048

openssl req -new -key server.key.pem -out server.csr.pem

openssl x509 -req -days 365 -sha256 -CA ca.cert.pem -CAkey ca.key.pem -CAcreateserial -in server.csr.pem -out server.cert.pem

make client pem

openssl genrsa -out client.key.pem 2048

openssl req -new -key client.key.pem -out client.csr.pem

openssl x509 -req -days 365 -sha256 -CA ca.cert.pem -CAkey ca.key.pem -CAcreateserial -in client.csr.pem -out client.cert.pem
