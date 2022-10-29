# rs-server for R200

## Aim

Create a networked depth camera with R200 and GigaByte (Intel) 12V computer.

Based on this project.
<https://dev.intelrealsense.com/docs/open-source-ethernet-networking-for-intel-realsense-depth-cameras>
  

Running ```rs-server``` built from latest source gives 

```sh
$ . ./run-server.sh 
Rs-server is running
Waiting for Device...
```

Not surprising given that R200 is no longer supported.

Dynamic linking with old library gives

```sh
$ . ./run-server.sh 
bin/rs-server: symbol lookup error: bin/rs-server: undefined symbol: rs2_delete_sensor
```

My initial guess is that adding full support for R200 will be quite a lot of work, but hacking rs-server to use the old library might be easier.

 
