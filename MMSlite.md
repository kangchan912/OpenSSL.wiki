# MMSlite with KCMVP
## Installing and Using
### Install In Ubuntu 20.04 64bit

Install dos2unix

> `sudo apt-get install dos2unix`

OpenSSL Installing

> `sudo apt-get purge openssl libssl-dev`
> 
> `sudo apt update`
> 
> `sudo apt-get install openssl libssl-dev`
> 
> `openssl version`

Firewalld

> `iptables -I INPUT 1 -p tcp --dport 3782 -j ACCEPT`
> 
> `iptables -I OUTPUT 1 -p tcp --dport 3782 -j ACCEPT`

Installing MMSlite

> `dos2unix mmslite_snap_thr.sh`
> 
> `nano cmd/gnu_snap/init_device_a.c` ->
> 
> ROOT_DIR="/home/pin/mmslite_secure_6.4000"
> 
> DEVICE_NAME="sisco_cli" and change path about ${ROOT_DIR}/
> 
> ${DEVICE_NAME}
> 
> `nano cmd/gnu_snap/init_device_b.c` ->
> 
> ROOT_DIR="/home/pin/mmslite_secure_6.4000"
> 
> DEVICE_NAME="sisco_ser"
> 
> `dos2unix init_device_a.sh init_device_b.sh`
> 
> `chmod 777 init_device_a.sh init_device_b.sh`
> 
> `./init_device_a.sh` and `./init_device_b.sh`
> 
> `nano mvl/usr/scl_srvr/scl_srvr.c` -> (756, 763)
> 
> path /usr/sisco => /home/pin/mmslite_secure_6.4000/sisco_ser/
>
> path /usr/sisco/network => /home/pin/mmslite_secure_6.4000/sisco_ser/network/
> 
> `nano mvl/usr/client/client.c` -> (711)
> 
> path /usr/sisco => /home/pin/mmslite_secure_6.4000/sisco_cli/
> 
> path /usr/sisco/network => /home/pin/mmslite_secure_6.4000/sisco_cli/network
> 
> `nano security/sslengine/sslemain.c` -> (880, 1014)
> 
> void SSL_CTX_keylog_cb(const SSL *ssl, const char *line) { printf("%s\n", line); }
> 
> SSL_CTX_set_keylog_callback(ssl_ctx, SSL_CTX_keylog_cb);
> 
> `nano sisco_ser/network/siscostackcfg.xml` -> (300)
> 
> SISCO_2016_2048_SSL_B

### Using In Ubuntu 20.04 64bit

Start Client

> `.mvl/usr/client/cosi -r DeviceB`