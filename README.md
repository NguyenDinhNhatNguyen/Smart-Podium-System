# SPS - Smart Podium System

Course project for Computer Systems Engineering (CE410, Kỹ thuật hệ thống máy tính), University of Information Technology (UIT), VNU-HCM.

SPS (Smart Podium System) is a smart lecture podium. It authenticates lecturers, controls the devices in a classroom, and lets the IT admin monitor and control each room remotely through the school's local server.

The system is designed to work offline first: if the connection to the server is lost, the device at the podium still authenticates RFID cards and controls the classroom devices as usual.

## 1. Overview

Each classroom has one PCD (Podium Control Device). The PCD is a hybrid system: a Raspberry Pi running Linux, plus an STM32 as the real-time controller.

```text
                         School local server
              Docker: Node API + Web Dashboard + PostgreSQL + Mosquitto
                         | MQTT: telemetry/commands
                         | HTTP: OTA packages
                         v
+----------------------------------------------------------------+
| PCD - Podium Control Device                                    |
|                                                                |
|  Raspberry Pi / Embedded Linux / Qt6                           |
|  +----------------------------------------------------------+  |
|  | appHmi                                                  |  |
|  | Qt/QML kiosk UI on the touch screen                     |  |
|  +----------------------------------------------------------+  |
|              | D-Bus system bus                               |
|  +-----------+------------+------------+------------+-------+  |
|  | svcAuthentication     svcAutoEngine  svcNetworkManager   |  |
|  | RFID + lecturer DB    scenario FSM   MQTT + WoL          |  |
|  |                                                           |  |
|  | svcProtocolRouter     svcOtaManager                      |  |
|  | UART frame to MCU     dual OTA orchestration             |  |
|  +-----------+-----------------------------------------------+  |
|              | UART: 0xAA 0x55 Len Cmd Payload CRC16           |
+--------------+-------------------------------------------------+
               v
+----------------------------------------------------------------+
| STM32 MCU firmware                                             |
| Parse UART frame, dispatch command, control relay, report state |
+----------------------------------------------------------------+
               v
    Lights, curtains, projector screen, projector, air conditioner, lab PC
```

### User interfaces

#### **Web Dashboard**: manages rooms, devices, lecturers and OTA firmware
![Web Dashboard](docs/images/WebUi_RoomMgr.png)

#### **HMI on the PCD**: touch screen for the lecturer at the podium
![HMI](docs/images/Hmi_ControlPanel.png)

The user interfaces are in Vietnamese, since the system is built for a Vietnamese university.

Main components:

| Component | Runs on | Role |
| --- | --- | --- |
| SBC/Raspberry Pi | PCD | Runs the HMI, D-Bus services, networking, OTA and local data |
| STM32 MCU | PCD | Real-time control of relays and sensors |
| Local server | School server | Manages rooms, devices, lecturer DB, MQTT and OTA |
| Touch screen | PCD | Kiosk interface for the lecturer |
| RFID reader | Attached to the Pi | Authenticates lecturers at the edge |

## 2. Source layout

Only the folders that produce a runnable or deployable artifact are listed:

```text
.
|-- firmware/                         # Artifact: STM32 MCU firmware
|
|-- linuxapp/                         # Artifact: Raspberry Pi runtime
|   |-- src/apps/appHmi/              # Executable: appHmi
|   |-- src/services/svcAuthentication/    # Executable: svcAuthentication
|   |-- src/services/svcAutoEngine/    # Executable: svcAutoEngine
|   |-- src/services/svcProtocolRouter/    # Executable: svcProtocolRouter
|   |-- src/services/svcNetworkManager/    # Executable: svcNetworkManager
|   |-- src/services/svcOtaManager/    # Executable: svcOtaManager
|   |-- configs/buildroot/             # Artifact: embedded Linux image for the SBC
|
|-- server/                            # Artifact: local server stack
|   |-- Dockerfile                     # Docker image: sps-api
|   |-- docker-compose.yml             # Containers: sps-api, sps-db, sps-mqtt
|   |-- src/                           # Node.js API + MQTT worker inside sps-api
|   |-- webdashboard/public/           # Static dashboard served at /
|   |-- mosquitto/                     # MQTT broker config for the sps-mqtt container
```

## 3. Software architecture on the Raspberry Pi

`linuxapp/` is the core of the runtime. It uses a multi-process architecture: each service is a separate executable, and they talk over the D-Bus system bus. With this split, the HMI does not freeze when a hardware or network service fails.

| Process | D-Bus service | CMake target | Responsibility |
| --- | --- | --- | --- |
| `appHmi` | D-Bus client | `appHmi` | Renders the fullscreen Qt/QML kiosk and calls services over D-Bus |
| `svcAuthentication` | `com.sps.auth` | `svcAuthentication` | Reads RFID, authenticates lecturers, publishes lock/unlock state |
| `svcAutoEngine` | `com.sps.engine` | `svcAutoEngine` | Runs scenarios and sends device commands through the router |
| `svcProtocolRouter` | `com.sps.router` | `svcProtocolRouter` | Builds/parses UART frames, retries, caches device state, sends OTA chunks |
| `svcNetworkManager` | `com.sps.netmgr` | `svcNetworkManager` | MQTT pub/sub, heartbeat, network status, Wake-on-LAN |
| `svcOtaManager` | `com.sps.otamanager` | `svcOtaManager` | Downloads OTA packages, verifies checksums, flashes the MCU through the router, updates service binaries |

Shared base files:

| File | Purpose |
| --- | --- |
| `linuxapp/src/common/sps_service_base.*` | Base class that registers the service/object on D-Bus and manages its lifecycle |
| `linuxapp/src/common/sps_constants.h` | Service/path/interface names, UART constants, OTA constants |
| `linuxapp/src/common/sps_device_models.h` | Models `Device`, `Room`, `Lecturer`, `Scenario`, `UartFrame`, `MqttMessage` |
| `linuxapp/src/common/sps_logger.h` | Singleton logger that writes logs per component |
| `linuxapp/src/common/sps_runtime_config.h` | Helpers that read env variables and config paths for the WSL demo and the embedded runtime |
| `linuxapp/src/interfaces/*.xml` | D-Bus contracts. CMake uses them to generate Qt adaptors and proxies |

## 4. Main flows

### Unlocking the podium with RFID

```text
Lecturer taps a card
-> svcAuthentication reads the RFID
-> checks the local lecturer database
-> emits AuthStatusChanged/LecturerAuthenticated over D-Bus
-> appHmi switches from the lock screen to the dashboard
```

In the current code, `svcAuthentication` reads `/opt/sps/config/lecturers.json` and falls back to demo data when the file does not exist. The target design moves this local data layer to SQLite in WAL mode, so it can still be read while the sync service is writing.

### Lecturer controls devices in the room

```text
appHmi
-> svcAutoEngine ExecuteScenario or ControlDevice
-> svcProtocolRouter SendCommand
-> UART frame to the STM32
-> MCU drives relays/sensors
-> ACK/NACK or status comes back over UART
-> D-Bus signal updates the HMI and other services
```

`svcAutoEngine` loads scenarios from `/opt/sps/config/scenarios.json` and has demo scenarios as a fallback. Each final command maps to a UART command such as `LIGHT_CONTROL`, `PROJECTOR_CONTROL` or `AC_CONTROL`.

### IT admin controls a room from the server

```text
Dashboard/API server
-> REST API /api/rooms/{roomId}/...
-> MQTT topic sps/{room}/cmd/...
-> svcNetworkManager receives the message
-> emits an internal command or calls the related service
-> router/engine drives the devices
-> state/events are published back over MQTT
```

MQTT topics are defined in `mqtt_defines.h`, for example:

| Topic | Meaning |
| --- | --- |
| `sps/{RoomID}/status/devices` | Device state snapshot |
| `sps/{RoomID}/status/connection` | Connection heartbeat/LWT |
| `sps/{RoomID}/event/auth` | Authentication events |
| `sps/{RoomID}/event/ota` | OTA progress |
| `sps/{RoomID}/cmd/projector` | Projector commands |
| `sps/{RoomID}/cmd/relay` | Relay/light/curtain commands |
| `sps/{RoomID}/cmd/ac` | Air conditioner commands |
| `sps/{RoomID}/cmd/sync` | Lecturer/config sync |
| `sps/{RoomID}/cmd/ota` | Start OTA |

On the server side, `mqttWorker` subscribes to `sps/+/event/#` and `sps/+/status/#` and stores events and status in PostgreSQL. The control APIs publish commands to `sps/{roomId}/cmd/{commandType}`.

### Dual OTA

```text
Server sends URL + checksum
-> svcOtaManager downloads the package over HTTP
-> verifies SHA-256 if a checksum is given
-> MCU firmware: calls svcProtocolRouter StartOTA/SendOTAChunk/EndOTA
-> Linux app: stop service, back up binary, replace binary, start service
-> emits UpdateProgress/UpdateCompleted over D-Bus
```

Runtime binaries go in `/opt/sps/bin`, downloads in `/opt/sps/updates`, and the version file is `/opt/sps/config/version.json`.

## 5. Internal protocols

### D-Bus

D-Bus is the IPC backbone between processes on the Pi. The contracts are in `linuxapp/src/interfaces/*.xml`. Each C++ service registers the matching service name and object path.

| Service | Object path | Interface | Role |
| --- | --- | --- | --- |
| `com.sps.auth` | `/com/sps/auth` | `com.sps.auth` | RFID authentication, HMI lock/unlock |
| `com.sps.engine` | `/com/sps/engine` | `com.sps.engine` | Runs scenarios and dispatches commands |
| `com.sps.router` | `/com/sps/router` | `com.sps.router` | Bridge from D-Bus to the MCU UART |
| `com.sps.netmgr` | `/com/sps/netmgr` | `com.sps.netmgr` | MQTT, network status, Wake-on-LAN |
| `com.sps.otamanager` | `/com/sps/otamanager` | `com.sps.otamanager` | Coordinates OTA for MCU firmware and the Linux app |

Main methods and signals, from the XML:

| Interface | Methods | Signals |
| --- | --- | --- |
| `com.sps.auth` | `GetAuthStatus() -> i`, `UnlockScreen(s rfidData) -> b`, `LockScreen() -> b`, `GetAuthenticatedLecturer() -> s` | `AuthStatusChanged(i)`, `LecturerAuthenticated(s,x)`, `AuthenticationFailed(s)` |
| `com.sps.engine` | `GetAvailableScenarios() -> as`, `ExecuteScenario(s) -> b`, `GetScenarioStatus(s) -> s`, `StopScenario(s) -> b`, `GetScenarioInfo(s) -> s,s,i`, `ControlDevice(y,s) -> b`, `RegisterContextTrigger(s,s) -> b`, `GetEngineStatus() -> s` | `ScenarioStarted(s)`, `ScenarioCompleted(s)`, `ScenarioError(s,s)`, `CommandExecuting(s,i,s)`, `ContextTriggered(s,s)` |
| `com.sps.router` | `ControlLight(y,b) -> b`, `ControlCurtain(y,y) -> b`, `ControlProjector(b) -> b`, `ControlAC(y,b) -> b`, `IncreaseACTemperature(y) -> b`, `DecreaseACTemperature(y) -> b`, `SendCommand(y,ay) -> b`, `GetDeviceStatus(y) -> y`, `GetConnectionStatus() -> s`, `ResetConnection() -> b`, `StartOTA(u) -> b`, `SendOTAChunk(q,ay) -> b`, `EndOTA() -> b` | `ConnectionStatusChanged(s)`, `CommandAcknowledged(y)`, `CommandError(y,y)`, `DeviceStatusChanged(y,y)`, `PresenceDetected(b)`, `OTAProgress(i)` |
| `com.sps.netmgr` | `GetNetworkStatus() -> s`, `GetMqttStatus() -> s`, `PublishEvent(s,ay,i) -> b`, `GetRoomId() -> s`, `SetRoomId(s) -> b`, `SendWakeOnLAN(s,s) -> b`, `SyncLecturerList() -> b`, `GetConnectionDetails() -> s,s,s`, `RequestOTAUpdate(s) -> b`, `IsPcControlEnabled() -> b`, `GetPcMacAddress() -> s` | `NetworkConnected(s)`, `NetworkDisconnected(s)`, `MqttConnected()`, `MqttDisconnected(s)`, `MqttMessageReceived(s,ay)`, `CommandReceived(s,ay)`, `LecturerListUpdated(i)`, `OTAUpdateAvailable(s,s)` |
| `com.sps.otamanager` | `GetOtaStatus() -> s`, `StartMcuFirmwareUpdate(s,s) -> b`, `StartAppServiceUpdate(s,s,s) -> b`, `StartFullUpdate(s,s,s,s) -> b`, `GetUpdateProgress() -> i`, `GetCurrentVersion() -> s`, `CancelUpdate() -> b` | `UpdateStatusChanged(s)`, `UpdateProgress(i,s)`, `UpdateCompleted(b,s)`, `McuFirmwareUpdateRequired(s,s)` |

D-Bus type codes: `s` string, `b` boolean, `i` int32, `u` uint32, `q` uint16, `y` byte, `x` int64, `ay` byte array, `as` string array.

`svcNetworkManager` still has a few compatibility methods in its C++ header that are not in the XML: `ConnectToMqtt`, `DisconnectFromMqtt`, `PublishDeviceStatus`, the `PublishEvent(roomId,eventType,eventJson)` overload and `SendWoL`. To use a Qt proxy generated from the XML, add these methods to `com.sps.netmgr.xml`.

### UART between SBC and MCU

UART frame between the Raspberry Pi and the STM32:

```text
[0xAA][0x55][Length][CmdId][SeqId][Payload...][CRC16 low][CRC16 high]
```

Current settings:

| Property | Value |
| --- | --- |
| Baud rate | `115200` |
| Serial format | `8N1`, parity `None`, flow control `None` |
| Default port on the Pi | `/dev/ttyS0`, override with `SPS_UART_PORT` |
| `Length` | Number of payload bytes, not counting header/cmd/seq/crc |
| `SeqId` | Transaction sequence ID, incremented in `svcProtocolRouter` to match ACK/NACK |
| CRC | CRC-16/CCITT, init `0xFFFF`, polynomial `0x1021` |
| CRC coverage | `Length + CmdId + SeqId + Payload` |
| CRC byte order on the wire | Little-endian: low byte first, then high byte |
| Max payload on the linuxapp side | `255` bytes |
| Minimum frame | `7` bytes |
| OTA chunk | `128` bytes |

Main command IDs:

| Command | Hex | Meaning |
| --- | --- | --- |
| `PING_HEARTBEAT` | `0x10` | Checks that the MCU is alive |
| `ACK_ALIVE` | `0x11` | MCU acknowledges a command |
| `NACK_ERROR` | `0x12` | MCU reports an error |
| `LIGHT_CONTROL` | `0x21` | Light/relay control |
| `CURTAIN_CONTROL` | `0x22` | Curtain/screen control |
| `PROJECTOR_CONTROL` | `0x23` | Projector control |
| `AC_CONTROL` | `0x24` | Air conditioner control |
| `AC_TEMP_UP` | `0x25` | Raises the AC temperature by one step |
| `AC_TEMP_DOWN` | `0x26` | Lowers the AC temperature by one step |
| `QUERY_RELAY_STATUS` | `0x32` | Reads relay state |
| `PRESENCE_ALERT` | `0x41` | Presence sensor event |
| `OTA_START`, `OTA_DATA_CHUNK`, `OTA_END` | `0x50`-`0x52` | MCU firmware update |

Main payload contracts:

| Command | Payload |
| --- | --- |
| `PING_HEARTBEAT` | Empty |
| `ACK_ALIVE` | `[originalCmdId][originalSeqId]` |
| `NACK_ERROR` | `[originalCmdId][originalSeqId][errorCode]` |
| `LIGHT_CONTROL` | `[lightId][value]`, `value`: `0x00` off, `0x01` on |
| `CURTAIN_CONTROL` | `[curtainOrScreenId][action]`, `action`: `0x00` close, `0x01` open, `0x02` stop |
| `PROJECTOR_CONTROL` | `[value]`, `0x00` off, `0x01` on |
| `AC_CONTROL` | `[acId][value]`, `0x00` off, `0x01` on |
| `AC_TEMP_UP` | `[acId]` |
| `AC_TEMP_DOWN` | `[acId]` |
| `QUERY_RELAY_STATUS` | Request `[deviceId]`, response `[deviceId][status]` |
| `PRESENCE_ALERT` | `[isPresent]`, `0x00` false, non-zero true |
| `OTA_START` | `[firmwareSize uint32 little-endian]` |
| `OTA_DATA_CHUNK` | `[chunkNumber uint16 little-endian][128 bytes data]` |
| `OTA_END` | Empty |

Device IDs and error codes in use:

| Group | Values |
| --- | --- |
| Light IDs | `LIGHT_PODIUM=0x01`, `LIGHT_CLASS=0x02`, `LIGHT_ALL=0xFF` |
| Curtain/screen IDs | `CURTAIN=0x01`, `SCREEN=0x02` |
| AC ID | `AC_ID=0x01` |
| Error codes | `CRC_ERROR=0x01`, `INVALID_PARAM=0x02`, `UNSUPPORTED_CMD=0x03`, `BUSY=0x04`, `OTA_WRITE_FAILED=0x05`, `TIMEOUT=0x06` |

The Linux-side contract lives in `linuxapp/src/common/sps_uart_protocol.h` and `linuxapp/src/services/svcProtocolRouter/uart_frame.*`. `firmware/sps_protocol.h` is still a simpler firmware contract: it has no `SeqId` and does not yet cover all projector, AC and OTA commands. When integrating the real MCU, the firmware must be updated to match the Linux contract above.

## 6. Backend server

`server/` is the stack that runs on the school's local server:

| Container | Technology | Role |
| --- | --- | --- |
| `sps-db` | PostgreSQL 16 | Master DB for lecturers, rooms, devices and events |
| `sps-mqtt` | Eclipse Mosquitto | MQTT broker for telemetry and commands |
| `sps-api` | Node.js/Express | REST API, web dashboard, MQTT worker and OTA package server |

The server has a minimal PostgreSQL schema that is created when the API starts:

| Table | Contents |
| --- | --- |
| `lecturers` | Lecturers, RFID, whether they are authorized |
| `rooms` | Demo rooms, names and locations |
| `devices` | Devices per room, device type, state, metadata such as relay channel |
| `events` | Events and status received over MQTT, for the dashboard or API to read later |

Main modules:

| File | Role |
| --- | --- |
| `server/src/server.js` | Express app, REST API, serves the dashboard at `/` and OTA files at `/ota` |
| `server/src/db.js` | Creates the schema, seeds demo rooms/devices, lecturer CRUD, room/device queries |
| `server/src/mqttWorker.js` | Connects to Mosquitto, stores events/status in the DB, publishes command/sync/OTA messages |
| `server/webdashboard/public/index.html` | Admin dashboard for rooms, devices, lecturers and OTA, using the main API |

Main REST API:

| Endpoint | Role |
| --- | --- |
| `GET /health` | Status of the API, PostgreSQL and MQTT |
| `GET /api/lecturers` | List of lecturers |
| `POST /api/lecturers` | Adds or updates a lecturer with `id`, `name`, `rfid` |
| `PUT /api/lecturers/:lecturerId` | Updates a lecturer |
| `DELETE /api/lecturers/:lecturerId` | Deletes a lecturer |
| `GET /api/rooms` | List of rooms and the number of devices switched on |
| `GET /api/overview` | IT admin overview: PCDs, MQTT runtime, RFID sync, OTA and latest errors |
| `GET /api/events?roomId=&limit=` | Latest events/audit entries from the events table |
| `GET /api/rooms/:roomId/config` | Room configuration with its device list |
| `GET /api/rooms/:roomId/devices` | Devices in a room |
| `POST /api/rooms/:roomId/commands` | Publishes an arbitrary command over MQTT |
| `POST /api/rooms/:roomId/devices/:deviceId/control` | Sends a remote intervention command, writes an audit entry, waits for a status event to confirm the physical state |
| `POST /api/rooms/sync` | Sends the current lecturer list to every PCD |
| `POST /api/rooms/:roomId/sync` | Sends the current lecturer list to one PCD |
| `GET /api/ota` | Lists OTA files in `OTA_DIR` |
| `POST /api/rooms/:roomId/ota` | Publishes an OTA command with `version`, `url`, `checksum` |
| `GET /ota/:file` | Downloads an OTA package over HTTP |

## 7. STM32 firmware

`firmware/` holds the contract and headers for the STM32F4 firmware:

| File | Role |
| --- | --- |
| `sps_protocol.h` | Parser state machine, frame format, ACK/NACK, error codes |
| `command_dispatcher.h` | API that takes a parsed frame and dispatches the command |
| `relay_service.h` | Device/action/status for light, curtain and screen relays |
| `main.h`, `gpio.h`, `usart.h` | STM32 HAL/LL pin and peripheral declarations |
| `FreeRTOSConfig.h` | FreeRTOS configuration |

The firmware receives frames from `svcProtocolRouter`, acts on relays and sensors, and sends back ACK/NACK or state.

## 8. Build and quick start

### Native build of the Linux app

On Ubuntu/Debian:

```bash
cd linuxapp
./scripts/setup_dev_env.sh --build
```

Or build by hand:

```bash
cmake -S linuxapp -B linuxapp/build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build linuxapp/build --parallel
```

The executables are written to `linuxapp/build/bin/`.

### WSL demo without a Raspberry Pi

Build linuxapp first:

```bash
cmake -S linuxapp -B linuxapp/build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build linuxapp/build --parallel
```

Run all services in a temporary D-Bus session:

```bash
bash linuxapp/scripts/run_wsl_demo.sh --no-hmi
```

Drop `--no-hmi` to also open the Qt/QML interface. By default the script opens a tmux dashboard with 6 small log panes and 1 pane for demo commands. The command pane provides:

```bash
fake-rfid RFID001
scenario-startup
router-status
stop-demo
```

Add `--no-tmux` to run in a plain terminal instead.

Defaults used by the script:

| Environment variable | Default | Meaning |
| --- | --- | --- |
| `SPS_CONFIG_DIR` | `linuxapp/config/demo` | Demo config for lecturers, scenarios and network |
| `SPS_LOG_DIR` | `./logs` | Runtime log folder |
| `SPS_UART_PORT` | `/dev/ttyUSB0` | USB-TTL adapter connected to the MCU |
| `SPS_ENABLE_PC_CONTROL` | `0` | Wake-on-LAN off in the WSL demo |
| `SPS_PC_MAC` | empty | MAC address of the classroom PC when WoL is on |
| `SPS_TMUX_SESSION` | `sps-wsl-demo` | Name of the tmux dashboard session |

To fake one RFID tap from another terminal, use the D-Bus address the script prints:

```bash
DBUS_SYSTEM_BUS_ADDRESS='<copy-from-run-script>' \
python3 linuxapp/scripts/fake_rfid_auth.py --uid RFID001
```

Or use `qdbus` in the same D-Bus session:

```bash
qdbus --system com.sps.auth /com/sps/auth com.sps.auth.UnlockScreen RFID001
```

Follow the logs:

```bash
bash linuxapp/scripts/tail_sps_logs.sh
```

To turn Wake-on-LAN back on when the hardware is ready:

```bash
SPS_ENABLE_PC_CONTROL=1 SPS_PC_MAC='aa:bb:cc:dd:ee:ff' bash linuxapp/scripts/run_wsl_demo.sh
```

### Server

```bash
cd server
docker compose up --build
```

Once it is running:

| Service | Port |
| --- | --- |
| API | `3000` |
| PostgreSQL | `5432` |
| MQTT | `1883` |

Health check:

```bash
curl http://localhost:3000/health
```

The web dashboard is served by the API at:

```text
http://localhost:3000/
```

A few quick API calls:

```bash
curl http://localhost:3000/api/rooms
curl http://localhost:3000/api/rooms/room101/config
curl -X POST http://localhost:3000/api/lecturers \
  -H 'Content-Type: application/json' \
  -d '{"id":"L001","name":"Demo Lecturer","rfid":"RFID001","authorized":true}'
curl -X POST http://localhost:3000/api/rooms/room101/devices/room101-device-a/control \
  -H 'Content-Type: application/json' \
  -d '{"state":"on"}'
```

Common server environment variables:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORT` | `3000` | HTTP port for the API and dashboard |
| `DB_HOST`, `DB_PORT` | `localhost`, `5432` | PostgreSQL address when running outside Docker |
| `DB_USER`, `DB_PASSWORD`, `DB_NAME` | `sps`, `sps_secret`, `sps_db` | Database credentials (development defaults) |
| `MQTT_HOST`, `MQTT_PORT` | `localhost`, `1883` | MQTT broker |
| `OTA_DIR` | `server/ota` | Folder of OTA files served at `/ota` |
| `DASHBOARD_DIR` | `server/webdashboard/public` | Static dashboard served by Express |

The team also used a device simulator (`tools/device-simulator.py`, which fakes several PCDs over MQTT) and an integration test CLI (`tests/integration/sps_integration_tester.py`, which checks the D-Bus, MQTT and UART flows end to end). Neither is included in this repository.

## 9. Current status of the code

Done:

- CMake build for the 6 main executables in `linuxapp/`.
- D-Bus XML interfaces for auth, engine, router, network and OTA.
- UART frame builder/parser with CRC-16, receive buffer and a retrying command queue.
- Fullscreen Qt/QML HMI kiosk with a lock screen and a basic control dashboard.
- OTA manager that downloads files, checks checksums, flashes the MCU through the router and replaces service binaries.
- `svcNetworkManager` with a basic TCP MQTT client, topic pub/sub, heartbeat/LWT, and Wake-on-LAN that can be switched on or off in config.
- Docker Compose for PostgreSQL, Mosquitto and the Node API/dashboard.
- Backend with a minimal PostgreSQL schema, REST API for lecturers/rooms/devices, MQTT worker and OTA static file server.
- Static web dashboard served directly by the API at `/`.

Still scaffolding or unfinished:

- `svcAuthentication` uses demo JSON instead of SQLite WAL.
- The MQTT client in `linuxapp` is a minimal implementation on `QTcpSocket`. It needs more testing against a real broker, long-term reconnects, QoS, edge cases and security.
- The backend has no dashboard login/session, admin roles, migration framework, event history API or realtime dashboard yet.
- `appHmi` still has a demo login/fake RFID flow for WSL. It needs to be tested again on the real touch screen.
- `firmware/` is mostly headers and contracts. The full `.c` sources are not in the repository.
- The Buildroot config is named `sps_pi_3_64_defconfig`. If the final target is a Raspberry Pi 4, the defconfig, kernel DTS and firmware packages need to be checked.

## 10. Team workflow

- Develop new features on their own branch, for example `feature/ir_task`.
- Once the code builds and small bugs are fixed, open a merge request into `develop`.
- When the web, firmware, Linux app and docs are stable, merge `develop` into `main` for a release.

## 11. Project documents

`project-docs/` holds the team's documents, with the same folder layout as the team's Google Drive. Most documents are in Vietnamese.

| Folder | Contents |
|---------|----------|
| `00. REPORTS - NỘP` | Submitted reports and slides: proposal, first progress report, final report |
| `02. PRESENTATION - PRIVATE` | Slides for the proposal, first progress report and mid-term report |
| `10. RESEARCHES` | Research on devices, protocols (ESP-NOW, HUB75), OTA, and how to verify device state |
| `30. NOTES` | Meeting minutes, ideas and notes |
| `40. USE CASE ANALYSIS` | Use case diagram and use case specifications |
| `50. SYSTEM REQUIREMENT ANALYSIS` | System requirements specification (SyRS) and the main flows |
| `60. DESIGN` | Web dashboard, system architecture, hardware (schematic), firmware, software and network design |
| `70. TEST` | Integration test plan and summary |
