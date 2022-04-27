Downloading and installing all required packages using apt-get 
![2022-04-26-182152_1920x1080_scrot](https://user-images.githubusercontent.com/16282358/165267852-9fc31023-979f-4acd-8529-a100cf76ec01.png)
Downloading Azure IoT related packages
![2022-04-26-182152_1920x1080_scrot](https://user-images.githubusercontent.com/16282358/165268028-753656b5-29f7-4710-bb83-3cacff64948e.png)

Issues
![2022-04-26-182409_1920x1080_scrot](https://user-images.githubusercontent.com/16282358/165268281-899300c1-d038-46cc-9a82-b6743204e229.png)
![2022-04-26-182426_1920x1080_scrot](https://user-images.githubusercontent.com/16282358/165268408-8c12b651-ff50-47dc-a450-98c581022f87.png)
:48Z [INFO] - Listener  edgeAgent already started, removing old listener
Apr 26 18:30:48 raspberrypi systemd[1]: Started Azure IoT Certificates Service.
Apr 26 18:30:48 raspberrypi aziot-certd[11307]: 2022-04-26T09:30:48Z [INFO] - Starting service...
Apr 26 18:30:48 raspberrypi aziot-certd[11307]: 2022-04-26T09:30:48Z [INFO] - Version - 1.2.6
Apr 26 18:30:48 raspberrypi aziot-certd[11307]: 2022-04-26T09:30:48Z [INFO] - Starting server...
Apr 26 18:30:48 raspberrypi aziot-certd[11307]: 2022-04-26T09:30:48Z [INFO] - <-- GET /certificates/aziot-edged-ca?api-version=2020-09-01 {"host": "2f72756e2f617a696f742f63657274642e736f636b:0"}
Apr 26 18:30:48 raspberrypi aziot-certd[11307]: 2022-04-26T09:30:48Z [INFO] - <-- GET /certificates/aziot-edged-ca?api-version=2020-09-01 {"host": "2f72756e2f617a696f742f63657274642e736f636b:0"}
Apr 26 18:30:48 raspberrypi aziot-certd[11307]: 2022-04-26T09:30:48Z [INFO] - <-- GET /certificates/aziot-edged-ca?api-version=2020-09-01 {"host": "2f72756e2f617a696f742f63657274642e736f636b:0"}
Apr 26 18:30:48 raspberrypi aziot-certd[11307]: 2022-04-26T09:30:48Z [INFO] - --> 200 {"content-type": "application/json"}
Apr 26 18:30:48 raspberrypi aziot-certd[11307]: 2022-04-26T09:30:48Z [INFO] - --> 200 {"content-type": "application/json"}
Apr 26 18:30:48 raspberrypi aziot-certd[11307]: 2022-04-26T09:30:48Z [INFO] - --> 200 {"content-type": "application/json"}
Apr 26 18:30:48 raspberrypi aziot-edged[11281]: 2022-04-26T09:30:48Z [INFO] - Listening on fd://aziot-edged.workload.socket with 1 thread for workload API.
Apr 26 18:30:48 raspberrypi aziot-edged[11281]: 2022-04-26T09:30:48Z [INFO] - Listening on unix:///var/lib/aziot/edged/mnt/edgeAgent.sock with 1 thread for workload API.
Apr 26 18:30:48 raspberrypi aziot-edged[11281]: 2022-04-26T09:30:48Z [INFO] - Listening on unix:///var/lib/aziot/edged/mnt/edgeAgent.sock with 1 thread for workload API.
Apr 26 18:30:49 raspberrypi aziot-edged[11281]: 2022-04-26T09:30:49Z [WARN] - Could not start module edgeAgent
Apr 26 18:30:49 raspberrypi aziot-edged[11281]: 2022-04-26T09:30:49Z [WARN] -         caused by: OCI runtime create failed: container with id exists: e524b4456d4d1ee7319b8f348b2b8da67c2f8e431579285c3a1187f4dd367618: unknown
Apr 26 18:30:49 raspberrypi aziot-edged[11281]: 2022-04-26T09:30:49Z [WARN] - Error in watchdog when checking for edge runtime status:
Apr 26 18:30:49 raspberrypi aziot-edged[11281]: 2022-04-26T09:30:49Z [WARN] - A module runtime error occurred.
Apr 26 18:30:49 raspberrypi aziot-edged[11281]: 2022-04-26T09:30:49Z [WARN] -         caused by: Could not start module edgeAgent
Apr 26 18:30:49 raspberrypi aziot-edged[11281]: 2022-04-26T09:30:49Z [WARN] -         caused by: OCI runtime create failed: container with id exists: e524b4456d4d1ee7319b8f348b2b8da67c2f8e431579285c3a1187f4dd367618: unknown

https://github.com/Azure/iotedge/issues/4861