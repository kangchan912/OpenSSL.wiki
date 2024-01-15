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

>`gcc -o client client.c -lssl  -lcrypto -lepowercrypto -lepowercrypto -ldl`

참고로 라이브러리 추가에 순서가 중요한데 기억이 안나네;;

>``
>``