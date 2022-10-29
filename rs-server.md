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

It might even be possible to provide an alternate server. In ethernet/ip_device.cpp at line 118 we have

```
 url = std::string("rtsp://" + ip_address + ":" + std::to_string(ip_port) + "/" + sensors_str[sensor_id]);
        sensor_name = sensors_str[sensor_id];

```

```
std::string sensors_str[] = {STEREO_SENSOR_NAME, RGB_SENSOR_NAME};

```

```
const std::string STEREO_SENSOR_NAME("Stereo Module");
const std::string RGB_SENSOR_NAME("RGB Camera");
const std::string L500_SENSOR_NAME("L500 Depth Sensor");
const std::string RS_MEDIA_TYPE("RS_VIDEO");
const std::string RS_PAYLOAD_FORMAT("RS_FORMAT");
```
So maybe rtsp://10.10.10.10:8554/
 
