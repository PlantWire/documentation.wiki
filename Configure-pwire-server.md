To configure the pwire-server go to the directory in which the server executable is stored and have a look at the file `pwire-server.cfg`.

The file looks like this:
```ini
[general]
uuid = {{uuid}}
[redis]
host = 127.0.0.1
port = 6379
password = {{redis_password}}
[lora]
serial_device = /dev/ttyS1
aux_pin = 1
m0_pin = 3
m1_pin = 2
```