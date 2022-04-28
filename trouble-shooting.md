# Running IoT Edge on Raspberry Pi
## 1. Create Azure IoT Resources (IoT Hub) 
Done
## 2. Register my device to IoT Hub as an Edge and get Connection String
Done
## 3. Install IoT Edge
### 3-1. Get Microsoft package for debian and register key on trusted list
Done
### 3-2. Install Moby engine (Container Engine)
Done
### 3-3. Set logging driver as a default logging driver
Not tried
### 3-4. Install aziot-edge
Done 
## 4. Device provisioning using cloud ID
### 4-1. Set config mp using conn string
### 4-2. check status

IoT Edge가 설치된 이후에 어떤 과정이 진행되는지 찾아볼 필요가 있음 


cgroup unkown error -> I create some folder for this
Key error

Apr 27 18:15:50 raspberrypi aziot-keyd[5696]: 2022-04-27T09:15:49Z [ERR!] - !!! caused by: could not load key pair: AZIOT_KEYS_RC_ERR_EXTERNAL

maybe I need to check how key things works
```
GNU nano 5.4                                                                                                /etc/aziot/config.toml
auto_reprovisioning_mode = "OnErrorOnly"

[provisioning]
source = "manual"
connection_string = "HostName=eunk-pnp-hub.azure-devices.net;DeviceId=eunkdevice;SharedAccessKey=3KFfYf1NRqv8lSI+6F2ZHDoJNt9rbB61z2x3p/e9/BU="

[aziot_keys]

[preloaded_keys]

[cert_issuance]

[preloaded_certs]

[agent]
name = "edgeAgent"
type = "docker"
imagePullPolicy = "on-create"

[agent.config]
image = "mcr.microsoft.com/azureiotedge-agent:1.2"

[agent.config.createOptions]

[agent.env]

[connect]
workload_uri = "unix:///var/run/iotedge/workload.sock"
management_uri = "unix:///var/run/iotedge/mgmt.sock"

[listen]
workload_uri = "fd://aziot-edged.workload.socket"
management_uri = "fd://aziot-edged.mgmt.socket"
min_tls_version = "tls1.0"

[watchdog]
max_retries = "infinite"

[moby_runtime]`
uri = "unix:///var/run/docker.sock"
network = "azure-iot-edge"
```
