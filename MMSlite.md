# MMSlite with KCMVP
## Installing and Using
### Install In Ubuntu 20.04 64bit

Install dos2unix

> `sudo apt-get install dos2unix`

OpenSSL Install

> `sudo apt-get purge openssl libssl-dev`
> 
> `sudo apt update`
> 
> `sudo apt-get install openssl libssl-dev`
> 
> `openssl version`

Portforwarding and Firewalld 3782

> `iptables -I INPUT 1 -p tcp --dport 3782 -j ACCEPT`
> 
> `iptables -I OUTPUT 1 -p tcp --dport 3782 -j ACCEPT`

Downloads MMSlite File and unzip in mmslite directory

Install MMSlite and in mvl/usr/scl_srvr

> `nano /home/pin/mmslite/mvl/usr/scl_srvr/scl_srvr.c` -> (727, 734)
> 
> path /usr/sisco => /home/pin/mmslite_secure_6.4000/sisco_ser/
>
> path /usr/sisco/network => /home/pin/mmslite_secure_6.4000/sisco_ser/network/

Install MMSlite and in mvl/usr/client

> `nano /home/pin/mmslite/mvl/usr/client/client.c` -> (708, 731)
> 
> path /usr/sisco => /home/pin/mmslite_secure_6.4000/sisco_cli/
> 
> path /usr/sisco/network => /home/pin/mmslite_secure_6.4000/sisco_cli/network

Install MMSlite and in security/sslengine

> `nano /home/pin/mmslite/security/sslengine/sslemain.c` -> (867, 1014)
> 
> void SSL_CTX_keylog_cb(const SSL *ssl, const char *line) { printf("%s\n", line); }
> 
> SSL_CTX_set_keylog_callback(ssl_ctx, SSL_CTX_keylog_cb);

Install MMSlite and in cmd/gnu_snap

> `cd /home/pin/mmslite/cmd/gnu_snap`
> 
> `dos2unix mmslite_snap_thr.sh init_device_a.sh init_device_b.sh`
> 
> `chmod 777 init_device_a.sh init_device_b.sh`
> 
> `nano /home/pin/mmslite/cmd/gnu_snap/init_device_a.c` ->
> 
> ROOT_DIR="/home/pin/mmslite_secure_6.4000"
> 
> DEVICE_NAME="sisco_cli"  
> 
> Change the path to this : `/usr/sisco` => `${ROOT_DIR}/${DEVICE_NAME}`
> 
> `nano /home/pin/mmslite/cmd/gnu_snap/init_device_b.c` ->
> 
> ROOT_DIR="/home/pin/mmslite_secure_6.4000"
> 
> DEVICE_NAME="sisco_ser"
> 
> Change the path to this : `/usr/sisco` => `${ROOT_DIR}/${DEVICE_NAME}`
> 
> `./init_device_a.sh` and `./init_device_b.sh`
>
>`CC_MODE=64 ./mmslite_snap_thr.sh LINUX`

If the following error occurs ->  sys/cdefs.h: No such file or directory

> `sudo apt-get install g++-multilib libc6-dev-i386`

Install MMSlite and in sisco_ser/network

> `nano sisco_ser/network/siscostackcfg.xml` -> (298)
> 
> SISCO_2016_2048_SSL_B

### Using In Ubuntu 20.04 64bit

Start Client

> find "192" in `nano sisco_cli/network/siscostack.xml` and `nano sisco_ser/network/siscostack.xml` ->
> 
> change your ip address about server and client
> 
> `.mvl/usr/scl_srv/scl_`
> 
> `.mvl/usr/client/cosi -r DeviceB`