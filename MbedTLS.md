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

### Ubuntu

>``