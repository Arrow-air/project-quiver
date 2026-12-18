# Quiver SDK Developer Guide

**Version:** December 2026. Matches [Quiver Hub v0.0.2](https://github.com/Pan-Robotics/Arrow-Quiver-Hub/releases/tag/v0.0.2) and its companion suite.

---

## 1. System Overview

Quiver Hub is the Quiver's ground station and data-pipeline platform. It runs **locally on the operator's laptop** as a web app (`http://localhost:3000`, desktop launchers for Linux and Windows). It uses an embedded SQLite database and local file storage, and needs no cloud account or external service. The companion computer (a Raspberry Pi) runs Python services that connect the flight controller, the payloads and the Hub. Operators work in the Hub UI, and the companion handles all local hardware communication.

The system runs these pipelines side by side, each with its own companion service, REST endpoint or job type, and live Socket.IO channel:

| Pipeline | Companion service | Hub app |
|---|---|---|
| Telemetry (MAVLink + DroneCAN battery) | `telemetry-forwarder` (+ `hublink` in pull mode) | Flight Telemetry |
| Mission planning and flight commands | `mission-planner` | Mission Planner |
| Camera video and gimbal | `go2rtc`, `camera-stream`, `siyi-camera` | Camera Feed |
| FC logs, firmware, diagnostics, remote logs | `logs-ota` | Logs & OTA |
| Point cloud (LiDAR) | external relay | RPLidar Terrain Mapping |
| Custom payload apps | your relay script | App Builder apps |

All MAVSDK services reach the FC through one shared link held by `mavlink-router`.

---

## 2. Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│          QUIVER HUB  (operator laptop, Linux or Windows)          │
│  React UI · tRPC · REST API · Socket.IO · SQLite · ./data/storage │
└───────────────┬───────────────────────────────▲──────────────────┘
   pull mode:   │ Hub dials HubLink :8765         │ jobs, log uploads, camera
   (tailnet)    ▼                                 │ registration (HTTP, tailnet)
┌──────────────────────────────────────────────────────────────────┐
│          COMPANION COMPUTER  (Raspberry Pi)  192.168.144.49       │
│                                                                    │
│  hublink              pull-mode stream service, control lease      │
│  telemetry-forwarder  MAVLink + DroneCAN → HubLink (or → Hub)      │
│  quiver-hub-client    file delivery / config jobs                  │
│  logs-ota             FC logs, firmware, diagnostics, remote logs  │
│  mission-planner      mission upload, arm, start, pause, RTL       │
│  siyi-camera          camera functions (SIYI SDK, UDP)             │
│  go2rtc, camera-stream RTSP → WebRTC, stream registration          │
│  mavlink-router       ONE link to the FC, shared over local UDP    │
│                       (udpout://127.0.0.1:14550 for each service)  │
└───────┬──────────────────────────┬────────────────────┬──────────┘
        │ Ethernet: MAVLink TCP    │ CAN bus            │ Ethernet
        │ :5760, HTTP :8080        │ (DroneCAN)         │
┌───────┴────────────┐   ┌─────────┴──────────┐   ┌─────┴─────────────────┐
│ FLIGHT CONTROLLER  │   │ DroneCAN nodes     │   │ PAYLOADS / CAMERA     │
│ 192.168.144.51     │   │ GPS, smart battery,│   │ .100–.199 payloads    │
│ ArduPilot          │   │ Remote ID, CubeNode│   │ .25 SIYI A8 mini      │
│ net_webserver_put  │   └────────────────────┘   └───────────────────────┘
│ .lua (port 8080)   │── serial (mount driver) ──▶ gimbal pointing
└────────────────────┘
```

---

## 3. Network Configuration

The Quiver network is flat. No DHCP runs on the Pi, because SIYI firmware conflicts with DHCP servers. All IPs are static on the `192.168.144.0/24` subnet. The Pi, the CubeNode and every Ethernet device that the Pi must reach (camera, SIYI air unit, payloads) need to share one Ethernet segment, e.g. through the integrated switch.

### Reserved Addresses (Do Not Use)

| IP | Device |
|---|---|
| 192.168.144.11 | SIYI air unit |
| 192.168.144.12 | SIYI ground unit |
| 192.168.144.20 | Android GCS (SIYI reserved) |
| 192.168.144.25 | SIYI A8 mini camera |
| 192.168.144.60 | SIYI camera reserved |
| 192.168.144.49 | Raspberry Pi (companion computer) |
| 192.168.144.50 | CubeNode ETH adapter (the FC's PPP gateway) |
| 192.168.144.51 | Flight controller |

### Payload Port Assignments

Developer-assigned static range: `192.168.144.100` – `192.168.144.199`

| Port | Recommended IP |
|---|---|
| Bottom (J31) | 192.168.144.100 |
| Side 1 (J29) | 192.168.144.101 |
| Side 2 (J30) | 192.168.144.102 |

### Key Connections

| Path | Protocol | Details |
|---|---|---|
| Hub → Companion | WebSocket (HubLink) | Pull mode: the Hub dials `hublink` on the Pi's tailnet address, port `8765` |
| Companion → Hub | HTTP + Socket.IO | Jobs, log and firmware transfers, diagnostics, camera registration, at the Hub's **tailnet** address (or drone-subnet address on the bench) |
| Companion → FC | MAVLink over TCP | `192.168.144.51:5760` (the FC's `NET_P1` server), held by `mavlink-router` and shared with every companion service |
| Companion → FC web server | HTTP | `http://192.168.144.51:8080` (`net_webserver_put.lua`: log listing and download) |
| Companion → FC (CAN) | DroneCAN | `can0` at 1 Mbit/s; the telemetry forwarder is node 111 (110 and 125 are reserved for the Tattu battery bridge and BMS) |
| Companion → payloads | Ethernet | `192.168.144.100–.199` via the integrated switch |
| Companion → SIYI camera | Ethernet | `192.168.144.25`: RTSP `:8554`, SIYI SDK UDP `:37260` |
| FC → gimbal | Serial | ArduPilot's SIYI mount driver (`MNT1_TYPE=8`) points the gimbal |
| ArduPilot Mission Planner (GCS) → FC | TCP (MAVLink) | `192.168.144.51:5760` from any host on the drone subnet, or UDP `192.168.144.12:19856` through the SIYI ground unit, or remote over Tailscale through the Pi (Initial Configuration Guide §16.6). **The FC's TCP server accepts only two clients and the companion's router holds one**, so only one GCS can use this port at a time |
| GCS → FC | RF telemetry | 915 MHz / 433 MHz radio (MAVLink), only if one is installed. The first units carry none; their RC link (SIYI HM30) carries telemetry on `SERIAL1` at 115200 |

### Hub ↔ Drone Networking (Tailscale)

In the field, the drone has its own 4G or Wi-Fi uplink, so the Hub and the drones share a **Tailscale tailnet**.
- **Pull mode (default):** the drone runs HubLink, and Hubs dial into it. Many Hubs can watch one drone, but only the one holding the **control lease** can send commands.
- **Drone to Hub:** the drone connects to the Hub only for jobs, file transfers and camera registration.
- **Shared nodes:** if the drone and the Hub's laptop are in different Tailscale networks, node sharing works one way only. The Hub's machine must also be shared back to the drone's tailnet. Give the Pi the Hub's **tailnet IP** (e.g. `http://100.x.y.z:3000`), because MagicDNS names of shared-in machines don't resolve on the receiving side.

---

## 4. Companion Services

The whole suite installs and updates with one command served by the Hub (see §7). Every service is a systemd unit that restarts on failure and logs to journald. All services share one configuration file, **`~/quiver/.env`**. Full settings reference: [Quiver Hub companion_scripts/COMPANION_SERVICES.md](https://github.com/Pan-Robotics/Arrow-Quiver-Hub/blob/main/companion_scripts/COMPANION_SERVICES.md).

The drone's job queue is shared by all companion services. **Each service claims only the job types it handles** and leaves the rest pending for the right service.

### 4.1 Hub Client (`raspberry_pi_client.py`, unit `quiver-hub-client`)

Polls the Hub's job queue (5 s by default, backing off on errors), claims its own job types with a mutex (`lockedBy` companion ID), runs them and reports the result.

**Job types:** `upload_file` (Hub file → approved data folder on the Pi) and `update_config` (write a bounded JSON file under the config folder). Remote writes are **off by default**. Enable them with `ALLOW_REMOTE_FILE_WRITES=true`.

### 4.2 Telemetry Forwarder (`telemetry_forwarder.py`, unit `telemetry-forwarder`)

Collects attitude, position, GPS, FC battery, flight mode and armed state (MAVSDK, through the router), plus DroneCAN `BatteryInfo` from smart batteries. It sends the result at 10 Hz:
- **Pull mode:** to the local HubLink bridge (`TELEMETRY_HUB_URL=http://127.0.0.1:8765`), and Hubs pull from there.
- **Push mode:** straight to `POST /api/rest/telemetry/ingest`.

```
Flow: FC (MAVLink via router) ──┐
                                 ├→ telemetry snapshot → HubLink (pull) or POST /telemetry/ingest (push)
      Smart battery (DroneCAN) ──┘                       (10 Hz)
```

- **Battery instance:** an FC with several battery monitors streams all of them. `FC_BATTERY_ID` selects the one reported as the main battery (MAVSDK id: 0 = `BATT_*`, 1 = `BATT2_*`). The forwarder logs every instance it sees at startup.
- **DroneCAN node:** advertises OPERATIONAL, so the FC's DroneCAN pre-arm check passes.
- **Garbled transfers:** a garbled CAN transfer (e.g. a dropped frame on a busy bus) is skipped instead of interrupting collection.

### 4.3 Logs & OTA Service (`logs_ota_service.py`, unit `logs-ota`)

| Class | Role |
|---|---|
| `LogsOtaService` | Orchestrator: starts the subsystems, holds the Socket.IO connection |
| `FCLogSyncer` | Lists FC logs over HTTP (`net_webserver_put.lua`, port 8080) every 60 s; downloads on request (local cache → HTTP → MAVLink FTP) |
| `DiagnosticsCollector` | CPU, memory, disk, temperature, network, service states, and an FC web server health check (HTTP GET; the Lua server does not answer HEAD), every 10 s |
| `HubClient` | REST/tRPC client for log lists, progress, uploads and diagnostics |

**Job types:** `scan_fc_logs`, `download_fc_log`, `flash_firmware` (see §10.4 for the firmware safety gate). FC log uploads use multipart (`/api/rest/logs/fc-upload-multipart`), falling back to base64 JSON (`/api/rest/logs/fc-upload`).

### 4.4 Mission Planner (`mission_planner.py`, unit `mission-planner`)

Executes the Hub Mission Planner's jobs on the FC (§10.7).

| Job | What it does |
|---|---|
| `upload_mission` | Writes the fence and rally stores first (if the plan has them), then the mission, then **reads the mission back** and reports success only if it matches. A refused fence leaves the FC's mission unchanged |
| `arm_vehicle` | Arms; the FC's pre-arm checks still apply. A refusal includes the FC's own reasons (its `PreArm:` / `Arm:` messages) |
| `start_mission` | Refuses unless the vehicle is armed and the FC holds exactly the expected plan, then switches to AUTO |
| `pause_mission`, `rtl` | Hold / return to launch. Handled before all other jobs; RTL cancels a queued Arm, Start or Upload |

Arm and Start expire on the Hub after 15 s and are never retried.

### 4.5 MAVLink Router (`mavlink_router.py`, unit `mavlink-router`)

Holds the single link to the FC (`MAVLINK_ROUTER_UPSTREAM`, e.g. `tcp://192.168.144.51:5760` or `serial:///dev/ttyAMA0:921600`) and serves every companion service on `127.0.0.1:14550` over UDP.
- **Routing:** replies addressed to one system (command acknowledgments, mission protocol, MAVLink FTP) go only to the service that asked.
- **Per-service identities:** each service runs its own `mavsdk_server` with its own gRPC port and MAVLink system ID. Telemetry uses 50051/245, logs-ota 50052/246, mission 50053/247 and the camera 251.

### 4.6 Camera Services (`go2rtc`, `camera_stream_service.py`, `siyi_camera_controller.py`)

- **`go2rtc`** converts the camera's RTSP stream to WebRTC.
- **`camera-stream`** registers the stream with the Hub. `CAMERA_REGISTRATION=auto` (default) registers it **privately** at the Pi's tailnet address, or its drone-subnet address. Public Tailscale Funnel is opt-in (`CAMERA_REGISTRATION=funnel`).
- **`siyi-camera`** bridges Hub camera commands:
  - **Camera functions** (zoom, photo, record, status) go over the SIYI SDK by UDP (`192.168.144.25:37260`). The link is supervised and reconnects automatically.
  - **Gimbal pointing** (rotate, set angles, centre, nadir) goes through the **flight controller** when ArduPilot drives the gimbal (`GIMBAL_CONTROL=fc`, the default). The controller sends `MAV_CMD_DO_GIMBAL_MANAGER_PITCHYAW`, so the RC sticks, missions and the Hub share ArduPilot's mount manager. Angles sent straight to the camera would be overridden by the FC within seconds.
  - **SDK pointing:** use `GIMBAL_CONTROL=sdk` only when the FC has no mount configured (`MNT1_TYPE=0`).

### 4.7 HubLink (`hublink_service.py`, unit `hublink`)

The pull-mode stream service on `:8765`. Hubs subscribe with the drone's API key. One Hub at a time can hold the **control lease**, which allows typed payload commands from Drone Configuration. HubLink also publishes the drone's **capability manifest**. Wire protocol: [Quiver_Drone_Stream_Protocol.md](https://github.com/Pan-Robotics/Arrow-Quiver-Hub/blob/main/docs/architecture/Quiver_Drone_Stream_Protocol.md).

### 4.8 FC Maintenance Tool (`fc_tool.py`)

A command-line tool on the Pi (not a service) for maintaining the FC through the router. Writes refuse while the vehicle is armed, and `set` saves a full parameter backup to `~/fc-param-backups/` first.

```bash
cd ~/quiver
python3 fc_tool.py prearm                             # the FC's own pre-arm failures
python3 fc_tool.py backup                             # every parameter → ~/fc-param-backups/*.json
python3 fc_tool.py get NET_P1_PROTOCOL AUTO_OPTIONS
python3 fc_tool.py set AUTO_OPTIONS=2                 # backup, write, read back
python3 fc_tool.py restore ~/fc-param-backups/<file>.json AUTO_OPTIONS
python3 fc_tool.py reboot
python3 fc_tool.py upload-script net_webserver_put.lua   # → /APM/scripts, CRC check, scripting restart
python3 fc_tool.py scripts                            # list /APM/scripts
```

---

## 5. Hub REST API: Complete Endpoint Reference

Companion endpoints authenticate with **`api_key` and `drone_id` in the JSON body** (API keys are generated in Drone Configuration). Exceptions are noted in the tables.

### Core Data Pipelines

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/rest/telemetry/ingest` | Ingest telemetry (push mode) |
| POST | `/api/rest/pointcloud/ingest` | Ingest RPLidar point cloud scans |
| GET | `/api/rest/pointcloud/latest/{droneId}` | Latest scan (polling fallback) |
| POST | `/api/rest/payload/{appId}/ingest` | Ingest custom-app payload data. **No API key**: any JSON body for an existing `appId` is accepted, so keep the Hub on a trusted network |

### Drone Connection

| Method | Endpoint | Purpose |
|---|---|---|
| GET / POST | `/api/rest/drone/connection` | Read or register the drone's data-plane mode (push/pull), tailnet host and stream port. The installer registers pull mode itself |
| POST | `/api/rest/test-connection` | Validate an API key and drone ID |
| GET | `/api/rest/health` | Health check (no auth) |

### Camera Pipeline

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/rest/camera/status` | Camera status and metadata |
| POST | `/api/rest/camera/stream-register` | Register a WebRTC stream URL |
| POST | `/api/rest/camera/stream-unregister` | Remove a stream |
| GET | `/api/rest/camera/stream-status/{droneId}` | Current stream |
| POST | `/api/rest/camera/whep-proxy/{droneId}` | WHEP signalling relay to go2rtc |

### Logs & OTA Pipeline

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/rest/logs/fc-list` | Report the FC log list |
| POST | `/api/rest/logs/fc-progress` | Download/upload progress |
| POST | `/api/rest/logs/fc-upload` | Upload an FC log (base64 JSON fallback) |
| POST | `/api/rest/logs/fc-upload-multipart` | Upload an FC log (multipart, preferred) |
| GET | `/api/rest/logs/fc-download/{logId}` | Stream a stored log to the browser (operator UI; no API key) |
| POST | `/api/rest/firmware/progress` | Firmware flash progress |
| POST | `/api/rest/diagnostics/report` | Diagnostics and FC web server health |
| POST | `/api/rest/flightlog/upload` | Upload a flight log for Flight Analytics |

### Companion Installer (no auth)

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/companion/install.sh` | The one-command installer |
| GET | `/companion/manifest.json` | SHA-256 manifest of the suite |
| GET | `/companion/files/*` | Suite files (LF line endings) |

### tRPC Job Queue (`/api/trpc/<procedure>`)

| Procedure | Purpose |
|---|---|
| `droneJobs.getPendingJobs` | Pending, unexpired jobs for this drone (`droneId`, `apiKey`); RTL and pause first |
| `droneJobs.acknowledgeJob` | Claim a job (`droneId`, `apiKey`, `jobId`, `lockedBy`); fails if another companion holds it |
| `droneJobs.completeJob` | Report the result (`droneId`, `apiKey`, `jobId`, `success`, `errorMessage`) |
| `droneJobs.createJob` | Queue a job (`droneId`, `type`, `payload`) from the operator side |

Job polling procedures authenticate with the drone's API key in the input. tRPC requests use the SuperJSON envelope: GET `?input={"json":{...}}`, or POST body `{"json":{...}}`.

---

## 6. WebSocket Events (Socket.IO)

Connect to the Hub's address with a Socket.IO client (WebSocket transport). Room subscriptions take the plain ID string, e.g. `socket.emit("subscribe", "quiver_001")`.

### Browser → Hub (subscriptions)

| Event | Payload | Purpose |
|---|---|---|
| `subscribe` / `unsubscribe` | `droneId` | A drone's telemetry and point-cloud room |
| `subscribe_camera` / `unsubscribe_camera` | `droneId` | Camera status and command responses |
| `subscribe_logs` / `unsubscribe_logs` | `droneId` | FC log and firmware progress, diagnostics, log stream |
| `subscribe_app` / `unsubscribe_app` | `appId` | A custom app's data |
| `subscribe_stream` / `unsubscribe_stream` | stream id | A data stream (stream-subscription apps) |
| `subscribe_capabilities`, `subscribe_control` (+ `unsubscribe_*`) | `droneId` | Capability manifest and control-lease updates |

### Browser → Hub (commands)

| Event | Payload | Purpose |
|---|---|---|
| `camera_command` | `{droneId, command: {type, ...}}` | Gimbal and camera command (§10.2) |
| `log_stream_request` | `{droneId, service, ...}` | Start/stop remote `journalctl` streaming |

### Companion → Hub

| Event | Payload | Purpose |
|---|---|---|
| `register_companion` | `{droneId, type}` | Register a companion service |
| `camera_response` | `{droneId, success, action, ...}` | Result of a camera command |
| `log_stream_line` | `{droneId, service, line}` | A journald line |

### Hub → Browser

| Event | Data | Purpose |
|---|---|---|
| `telemetry`, `telemetry_update` | Telemetry snapshot | New telemetry |
| `pointcloud`, `pointcloud_update` | Scan | New LiDAR scan |
| `camera_status`, `camera_response`, `camera_stream` | Camera state, command result, stream URL | Camera updates |
| `app_data` | Parsed payload | Custom-app data |
| `fc_log_progress`, `firmware_progress` | Progress | Log transfer and firmware flash progress |
| `diagnostics` | System stats + `fcWebserver` | Companion health (every 10 s) |
| `log_stream` | Lines | Buffered journald lines |
| `capabilities`, `control_status` | Manifest, lease holder | Pull-mode drone capabilities and control |

---

## 7. Play-by-Play: Setting Up a New Drone

From bare hardware to a drone streaming to the Hub.

### Step 1: Run the Hub

On the operator laptop, install a [release](https://github.com/Pan-Robotics/Arrow-Quiver-Hub/releases) or run from source (`pnpm install && pnpm dev`), then open `http://localhost:3000`. Put the laptop and the drone's Pi on the same tailnet (§3).

### Step 2: Register the drone and generate an API key

Hub → **Drone Configuration** → add the drone (e.g. `quiver_001`) → **API Keys** → **Generate Key**.

### Step 3: Install the companion suite (one command)

In **Drone Configuration → Install on the companion computer**, enter the Hub's address as the Pi reaches it (its tailnet IP, or drone-subnet address on the bench; not `localhost`). Then run the generated command on the Pi:

```bash
curl -fsSL http://<hub-address>:3000/companion/install.sh | sudo bash -s -- \
    --hub-url http://<hub-address>:3000 --drone-id quiver_001 --api-key-prompt \
    --services hub,router,telemetry,logs-ota,mission,camera \
    --set FC_CONNECTION=tcp
```

The installer:
- downloads the suite from the Hub and checks every file against a SHA-256 manifest
- checks the API key with the Hub before installing anything
- creates or keeps `~/quiver/.env`
- never changes network interfaces or Tailscale
- registers pull mode with the Hub by itself

Re-run the same command at any time to update. Useful additions:

| Option | Use |
|---|---|
| `--set STREAM_TYPE=main` | Camera firmware that only serves `main.264` (some A8 mini units return 404 for `sub.264`) |
| `--set FC_BATTERY_ID=1` | Show the second battery monitor (e.g. a DroneCAN smart battery on `BATT2`) |
| `--disable-uavcan` | Companion without a CAN bus |
| `--dry-run` | Verify the download and print the plan only |

### Step 4: Prepare the flight controller

Apply the FC settings in §8: MAVLink 2 on `NET_P1`, the web server script, `AUTO_OPTIONS`, and the mount. Use `fc_tool.py` from the Pi (§4.8), or ArduPilot Mission Planner.

### Step 5: Verify on the Pi

```bash
# Services
systemctl status quiver-hub-client mavlink-router telemetry-forwarder logs-ota hublink mission-planner \
                 go2rtc siyi-camera camera-stream
bash ~/quiver/diagnose_companion.sh

# Hub reachable, key accepted (keys go in the JSON body)
curl -s http://<hub-address>:3000/api/rest/health
curl -s -X POST http://<hub-address>:3000/api/rest/test-connection \
     -H "Content-Type: application/json" -d '{"api_key":"<key>","drone_id":"quiver_001"}'

# FC web server (GET; the Lua server does not answer HEAD)
curl -s http://192.168.144.51:8080/ | head

# The FC's own pre-arm verdict, and the router's link state
python3 ~/quiver/fc_tool.py prearm
journalctl -u mavlink-router -n 3 --no-pager      # STATUS line: FC=up, clients, systems

# CAN traffic (Python; no can-utils needed)
ip -s link show can0
```

### Step 6: Verify in the Hub UI

1. **Flight Telemetry:** attitude, position, GPS and battery updating live.
2. **Camera Feed:** live WebRTC video; the gimbal responds and holds the commanded angle.
3. **Logs & OTA:** "FC Web Server Reachable"; FC logs listed after a scan; diagnostics gauges.
4. **Mission Planner:** the drone selectable; a test plan uploads and the status shows *uploaded / in sync*.
5. **Drone Configuration:** data plane *pull*, control lease available, connection test passing.

---

## 8. Flight Controller Setup (ArduPilot)

### Parameters

| Parameter | Value | Purpose |
|---|---|---|
| `NET_ENABLE` | 1 | Networking stack (`params-ethernet.param`) |
| `NET_P1_TYPE` | 4 | TCP server on network port 1. Set it and reboot before `NET_P1_PORT` and `NET_P1_PROTOCOL` appear |
| `NET_P1_PORT` | 5760 | MAVLink TCP port (two clients maximum) |
| `NET_P1_PROTOCOL` | **2** | **MAVLink 2.** Required for fences, rally points, MAVLink FTP and the Remote ID BasicID. On MAVLink 1 the mission protocol cannot say which store an item belongs to, so fence and rally uploads are refused |
| `SCR_ENABLE` | 1 | Lua scripting engine |
| `SCR_HEAP_SIZE` | 200000+ | Lua heap |
| `SCR_VM_I_COUNT` | 200000 (recommended) | Per-run instruction budget. The current web server streams directory listings and runs within the 10000 default, but other scripts may need more |
| `WEB_ENABLE` / `WEB_BIND_PORT` | 1 / 8080 | Created by the web server script on first run |
| `AUTO_OPTIONS` | includes **2** | Allow a Hub-started mission to take off in AUTO from the ground; start within `DISARM_DELAY` seconds of arming |
| `MNT1_TYPE` | 8 (SIYI) | When the FC drives the gimbal over serial (`SERIALn_PROTOCOL=8`); the companion then points it through the mount manager (`GIMBAL_CONTROL=fc`) |
| `FENCE_ENABLE` / `FENCE_ACTION` | per operation | Uploaded fences are enforced only when the fence is enabled |

The flight controller has no IP address parameters of its own. It reaches Ethernet over PPP (`SERIAL2`) through the CubeNode ETH adapter, takes the CubeNode's address plus one, and uses the CubeNode as its gateway. The address parameters below live on the CubeNode. Set them through ArduPilot Mission Planner's DroneCAN parameter screen: Setup → Optional Hardware → DroneCAN/UAVCAN → MAVLinkCAN1 → the CubeNode node → Menu → Parameters.

| CubeNode ETH parameter | Value | Purpose |
|---|---|---|
| `NET_DHCP` | 0 | Static addressing |
| `NET_ENABLE` | 1 | Enable the adapter's networking |
| `NET_IPADDR0–3` | 192.168.144.50 | CubeNode address. The FC lands at `.51` |
| `NET_NETMASK` | 24 | Subnet mask (the drone subnet is `/24`) |
| `NET_GWADDR0–3` | 192.168.144.1 | Gateway on the drone subnet |
| `NET_OPTIONS` | 1 | PPP to the FC |
| `NET_P1_TYPE` | 0 | No port on the adapter itself; the MAVLink TCP server is the FC's `NET_P1` |

After writing, read the parameters back (the DroneCAN grid does not always commit on the first attempt) and power cycle the whole aircraft. An FC reboot alone keeps the old address, because the CubeNode holds its running IP until it loses power. Full procedure: Initial Configuration Guide §4.4.

### Lua Scripts on the FC SD Card (`APM/scripts/`)

| Script | Purpose |
|---|---|
| `net_webserver_put.lua` | **The** FC web server: serves the SD card over HTTP on port 8080 (directory listings, file downloads) and accepts HTTP PUT to `/APM/`. It replaces the stock `net_webserver.lua`; remove or rename that if present. Large folders such as `APM/LOGS` are listed a few rows per update so the script never exceeds its instruction budget |
| `firmware_puller.lua` | OTA firmware pull from the companion (port 8070). **Safety-gated, see §10.4. Do not install on an aircraft until the flow passes a bench test** |

Install from the Pi, with no SD-card removal needed:

```bash
cd ~/quiver && python3 fc_tool.py upload-script net_webserver_put.lua
curl -s http://192.168.144.51:8080/APM/LOGS/ | head     # HTML listing of the logs
```

### Remote ID

With Remote ID enforced (`DID_ENABLE=1`, `DID_OPTIONS` bit 0), arming needs a GCS to supply the **operator location** and the **BasicID** (UA type and serial number). QGroundControl on the SIYI MK32 does this when its Remote ID settings are filled in. `fc_tool.py basic-id <ua_type> <id_type> <id>` sends the BasicID from the Pi for bench work; the FC forgets it on reboot.

---

## 9. Building a Custom Payload App

The App Builder lets you create custom data-pipeline apps that receive sensor data, parse it, and display it in live widgets, without changing the Hub's code. There are three data source modes.

### 9.1 Concepts

Every custom app has three layers:

| Layer | What It Does |
|---|---|
| **Data Source** | How data enters the app: REST endpoint, stream subscription, or passthrough |
| **Parser** | Python script that transforms raw JSON into typed display fields (`SCHEMA` dict) |
| **UI** | Grid of widgets (gauges, charts, LEDs, text, map, video, canvas) bound to `SCHEMA` fields |

The App Builder walks you through all three. The result is a published app that appears in the App Store and can be installed into the sidebar.

---

### 9.2 Mode A: Custom Endpoint (External Sensor → REST → Parser → UI)

Use this when a sensor on the companion computer (or any external device) will POST JSON to the Hub.

**Step 1 — Open the App Builder.** Sidebar "+" → App Store → **Start Building**.

**Step 2 — Enter app info.** Name (e.g. "Weather Station") and a short description, shown in the App Store.

**Step 3 — Select "Custom Endpoint"** (`custom_endpoint`, the default). The app gets its own endpoint, `POST /api/rest/payload/{appId}/ingest`.

**Step 4 — Write or upload a parser.** A Python script with two required elements:

```python
def parse_payload(raw_data: dict) -> dict:
    """Transform raw incoming JSON into display fields."""
    return {
        "temperature": raw_data.get("temp_raw", 0) / 100.0,
        "humidity": raw_data.get("hum_raw", 0) / 100.0,
    }

SCHEMA = {
    "temperature": {"type": "number", "unit": "°C", "min": -50, "max": 60},
    "humidity":    {"type": "number", "unit": "%",  "min": 0,   "max": 100},
}
```

`SCHEMA` defines every field the UI Builder can bind to. Supported types are `"number"`, `"string"` and `"boolean"`. Type the code in the editor, or upload a `.py` file. Parsers run in an isolated Python subprocess on the Hub machine, which needs Python 3 installed (`QUIVER_PYTHON` selects a specific interpreter).

**Step 5 — Test the parser.** Paste sample JSON (matching what your sensor will send) into "Test Data" and click "Run Test". The output panel shows the parsed result and execution time.

**Step 6 — Continue to UI Builder.** The `SCHEMA` is extracted from your parser, and the drag-and-drop UI Builder opens.

**Step 7 — Design the UI.**

| Element | How to Use |
|---|---|
| Widget palette (left) | Click a widget type to add it |
| Grid canvas (center) | Set row, column, row span and column span for each widget |
| Property editor (right) | Title, data binding (a `SCHEMA` field), colors, min/max, units |
| Layout columns | Grid column count (default 3) |
| Preview mode | See the app with live data |

#### Widget Reference

| Widget | Type Key | Data Type | Configurable Properties | Best For |
|---|---|---|---|---|
| **Text Display** | `text` | number, string | `label`, `fontSize`, `showUnit`, `decimalPlaces` | Single values, labels |
| **Gauge** | `gauge` | number | `label`, `min`, `max`, `showValue` | Bounded values (temperature, pressure, battery) |
| **Line Chart** | `line-chart` | number | `title`, `maxDataPoints`, `lineColor` | Time-series trends |
| **Bar Chart** | `bar-chart` | number | `title`, `orientation`, `barColor` | Comparing discrete values |
| **LED Indicator** | `led` | boolean | `label`, `onColor`, `offColor`, `size` | Binary status |
| **Map** | `map` | number (lat/lon pair) | `zoom`, `markerColor` | Geographic position |
| **Video** | `video` | string (URL) | `autoplay`, `controls` | Live or recorded video |
| **Canvas** | `canvas` | any | `backgroundColor`, `renderMode` | Custom visualizations (point clouds, diagrams) |
| **Connection Status** | `connection_status` | (automatic) | none | Data-flow indicator |

Every widget except Connection Status binds to a `SCHEMA` field. Map widgets need two bindings (latitude and longitude), and Video widgets bind to a field holding a stream URL.

**Step 8 — Save and publish.** Click "Save App". The app is saved with versioning and appears in the App Store under Custom Apps.

**Step 9 — Install the app.** App Store → your app → **Install**. Its icon appears in the sidebar.

**Step 10 — Send data from the companion.** A relay script on the Pi:

```python
import os, time, requests

HUB = os.environ["HUB_URL"]          # e.g. http://100.x.y.z:3000 (the Hub's tailnet address)
url = f"{HUB}/api/rest/payload/YOUR_APP_ID/ingest"

while True:
    data = read_sensor()             # your sensor reading function
    requests.post(url, json={"temp_raw": data["temp"], "hum_raw": data["hum"]}, timeout=5)
    time.sleep(1)
```

The `appId` is shown on the App Store card. The ingest endpoint takes the JSON body as is, with no API key. On each POST, the Hub runs your parser, stores the result and broadcasts it (`app_data`) to everyone viewing the app. Run relay scripts as systemd units so they restart with the rest of the suite, and read `HUB_URL` from `~/quiver/.env`.

**Step 11 — Verify.** Open the app in the sidebar. The widgets update live, and Connection Status shows green while data is flowing.

---

### 9.3 Mode B: Stream Subscription (Mix Existing Pipeline Data → UI)

Combine data from existing pipelines (telemetry, LiDAR, camera, other custom apps) into one dashboard, with no companion-side code.

**Step 1 — Open the App Builder** (as in Mode A, Steps 1–2).

**Step 2 — Select "Subscribe to Streams"** (`stream_subscription`).

**Step 3 — Pick streams and fields.**

| Stream | Event | Example Fields |
|---|---|---|
| Telemetry | `telemetry_update` | `attitude.roll_deg`, `attitude.pitch_deg`, `position.latitude_deg`, `gps.num_satellites`, `battery_fc.remaining_percent` |
| Point Cloud | `pointcloud_update` | `points`, `scan_count`, `point_count` |
| Camera | `camera_status` | `recording`, `connected` |
| Custom Apps | `app_data` | Fields from other custom apps |

Fields from different streams are merged into one flat object. Colliding names are prefixed with the stream name automatically, or you can set aliases.

**Step 4 — Continue to UI Builder.** The `SCHEMA` is generated from the selected fields.

**Step 5 — Design and save** (as in Mode A, Steps 7–9).

**Step 6 — Verify.** The app subscribes to the selected events itself, so data flows from the existing pipelines to your widgets with no forwarder needed.

---

### 9.4 Mode C: Passthrough (Raw JSON → UI, No Parser)

For quick prototypes where the sensor already sends clean JSON.

**Step 1 — Open the App Builder** (as in Mode A, Steps 1–2).

**Step 2 — Select "Passthrough"** (`passthrough`).

**Step 3 — Define the `SCHEMA` only** (no `parse_payload` needed):

```python
SCHEMA = {
    "speed":    {"type": "number", "unit": "m/s", "min": 0, "max": 50},
    "armed":    {"type": "boolean"},
    "status":   {"type": "string"},
}
```

**Step 4 — Continue to the UI Builder, then design, save and install** (as in Mode A, Steps 6–9).

**Step 5 — Send data.** POST raw JSON to `/api/rest/payload/{appId}/ingest`. The Hub skips the parser and stores and broadcasts the JSON as is, so its keys must match the `SCHEMA` field names exactly.

---

### 9.5 Editing an Existing App

App Store → **Manage Apps** → the edit icon re-opens the App Builder in edit mode. Each save creates a new version, and App Management shows the history with rollback. Installed apps pick up the change immediately.

---

### 9.6 Data Flow Summary

```
Mode A (Custom Endpoint):
  Sensor → relay script → POST /payload/{appId}/ingest → parser → store + broadcast → UI widgets

Mode B (Stream Subscription):
  Existing pipeline → Socket.IO event → app room → UI widgets (no REST, no parser)

Mode C (Passthrough):
  Sensor → relay script → POST /payload/{appId}/ingest → (no parser) → store + broadcast → UI widgets
```

---

## 10. Operational Walkthroughs

### 10.1 Adding a Custom Job Type

Custom jobs trigger tasks on the companion from the Hub: **create → poll → claim → execute → complete**.

**Step 1 — Add a handler** to `QuiverHubClient` in `raspberry_pi_client.py`:

```python
def handle_my_custom_job(self, job):
    payload = job["payload"]          # JSON payload from the Hub
    # ... do the work ...
    return True, None                 # success
    # or: return False, "what went wrong"
```

**Step 2 — Register the type.** Add it to `HUB_CLIENT_JOB_TYPES` (the client leaves every other type for the service that owns it) and dispatch it in `process_job()`:

```python
HUB_CLIENT_JOB_TYPES = ("upload_file", "update_config", "my_custom_job")

# in process_job():
elif job_type == "my_custom_job":
    success, error_message = self.handle_my_custom_job(job)
```

For a new standalone service, poll `droneJobs.getPendingJobs` yourself and claim only your own types, as `logs-ota` and `mission-planner` do.

**Step 3 — Restart the service:** `sudo systemctl restart quiver-hub-client`.

**Step 4 — Queue the job.** The Hub UI has no generic "new job" form. Queue it through the tRPC API from the operator machine:

```bash
curl -s -X POST http://localhost:3000/api/trpc/droneJobs.createJob \
     -H "Content-Type: application/json" \
     -d '{"json":{"droneId":"quiver_001","type":"my_custom_job","payload":{"param1":"value1","param2":42}}}'
```

**Step 5 — Watch the lifecycle.** The job shows in **Drone Configuration → Job History**:
1. **Claim:** `in_progress`, with `lockedBy` set to the companion ID.
2. **Execute:** your handler runs.
3. **Complete:** `completed`, or `failed` with your error message.

Jobs queued this way have no expiry. Flight commands (arm and start) carry a short expiry so they can never run late.

**Step 6 — Check the Pi's log:** `sudo journalctl -u quiver-hub-client -f`.

**Built-in job types:**

| Job Type | Service | What It Does |
|---|---|---|
| `upload_file` | `quiver-hub-client` | Hub file → approved data folder on the Pi (requires `ALLOW_REMOTE_FILE_WRITES`) |
| `update_config` | `quiver-hub-client` | Write a JSON config under the config folder (requires `ALLOW_REMOTE_FILE_WRITES`) |
| `scan_fc_logs` | `logs-ota` | Report the FC log list (from the 60 s background listing) |
| `download_fc_log` | `logs-ota` | FC log → Hub storage (local cache → HTTP → MAVLink FTP; multipart upload) |
| `flash_firmware` | `logs-ota` | Firmware flash (safety-gated, §10.4) |
| `upload_mission` | `mission-planner` | Fence, rally, then mission; confirmed by read-back |
| `arm_vehicle`, `start_mission` | `mission-planner` | Arm; AUTO only if armed with the expected plan. Expire after 15 s, never retried |
| `pause_mission`, `rtl` | `mission-planner` | Hold / RTL; served before all other jobs |

---

### 10.2 Camera Stream and Gimbal

**Step 1 — Check the camera from the Pi.**

```bash
ping -c 3 192.168.144.25
python3 - <<'EOF'
import socket
s = socket.create_connection(("192.168.144.25", 8554), timeout=4)
s.sendall(b"DESCRIBE rtsp://192.168.144.25:8554/main.264 RTSP/1.0\r\nCSeq: 1\r\n\r\n")
print(s.recv(300).decode(errors="replace").splitlines()[0])   # expect: RTSP/1.0 200 OK
EOF
```

If the camera does not answer, check that the camera (or the SIYI air unit it hangs off) is powered and on the **same Ethernet segment** as the Pi (§3).

**Step 2 — Install the camera stack:** add `camera` to the installer's `--services` (§7). This installs a pinned go2rtc, the SIYI controller and stream registration.

**Step 3 — Choose the stream.**

| Stream | RTSP URL | Notes |
|---|---|---|
| Main | `rtsp://192.168.144.25:8554/main.264` | Full resolution; always present |
| Sub | `rtsp://192.168.144.25:8554/sub.264` | 720p; not served by every firmware (404 on some A8 mini units) |

Set `STREAM_TYPE=main` or `sub`. `go2rtc` re-renders its config from `.env` on every restart.

**Step 4 — Registration.** `camera-stream` registers the WebRTC URL with the Hub at the Pi's tailnet address (private). Check `curl -s http://127.0.0.1:1984/api/streams` on the Pi, and `journalctl -u camera-stream` for "Stream registered with Hub".

**Step 5 — Verify in the Hub.** In the Camera Feed app you should see live video with latency stats, the gimbal controls (D-pad, absolute angles, centre, nadir), zoom, photo, record and the connection indicator.

**Step 6 — Gimbal commands.** The browser emits `camera_command` with `{droneId, command}`:

| Command | `command` | Path |
|---|---|---|
| Rotate | `{type: "rotate", yawSpeed, pitchSpeed}` (−100..100; 0,0 stops) | FC mount manager (rate) |
| Set angles | `{type: "setAngles", yaw, pitch}` (degrees) | FC mount manager (angle) |
| Centre / Nadir | `{type: "center"}` / `{type: "nadir"}` | FC mount manager |
| Zoom | `{type: "zoom", level}` | SIYI SDK |
| Photo | `{type: "photo"}` | SIYI SDK |
| Record | `{type: "recordToggle"}` | SIYI SDK |

With `GIMBAL_CONTROL=fc`, a pointing command succeeds only when the FC accepts it, and the response carries `via: "flight_controller"`.

---

### 10.3 FC Log Download Workflow

**Step 1 — Open Logs & OTA** and select the drone.

**Step 2 — Check the FC web server.** The FC Logs tab shows "FC Web Server Reachable" with its latency. If it reads unreachable, check that `net_webserver_put.lua` is installed and running (`fc_tool.py scripts`, `fc_tool.py prearm` for a `Lua:` error). Log downloads fall back to MAVLink FTP meanwhile.

**Step 3 — Scan.** "Scan FC Logs" dispatches `scan_fc_logs`. The companion reports its latest listing, which refreshes every 60 s.

**Step 4 — Download.**

| Log Status | Action | What Happens |
|---|---|---|
| `discovered` | Download icon | `download_fc_log` → companion fetches it (HTTP, or MAVLink FTP) → uploads to the Hub → the browser download starts when ready |
| `completed` | Save icon | Immediate browser download from the Hub (`GET /api/rest/logs/fc-download/{logId}`) |
| `failed` | Retry icon | Re-dispatches the download |

**Step 5 — Analyze.** Send a completed log to **Flight Analytics** with one click.

---

### 10.4 OTA Firmware Flash (Safety-Gated)

> **Not yet cleared for aircraft use.** The FC-side firmware puller (`firmware_puller.lua`) ships with firmware promotion disabled (`RENAME_SUPPORTED=false`), because the ArduPilot Lua sandbox offers no atomic rename for staging the new firmware. Do not enable this flow on an aircraft until a staged-promotion implementation passes a non-operational bench test. See [OTA_Setup_Guide.md](https://github.com/Pan-Robotics/Arrow-Quiver-Hub/blob/main/companion_scripts/OTA_Setup_Guide.md) and [AUDITED_UPGRADE_NOTES.md](https://github.com/Pan-Robotics/Arrow-Quiver-Hub/blob/main/companion_scripts/AUDITED_UPGRADE_NOTES.md).

The intended flow (Approach C, FC HTTP pull), for bench development:

| Stage | What Happens |
|---|---|
| Upload | Operator uploads an `.abin` in Logs & OTA → OTA Updates; the Hub stores it with its SHA-256 |
| Flash | "Flash" dispatches `flash_firmware` to `logs-ota` |
| Download | Companion downloads the `.abin`, verifies the SHA-256, reads the git hash from its header |
| Serve | Companion serves it on its firmware HTTP server (`FIRMWARE_SERVER_PORT`, default 8070); `firmware_puller.lua` on the FC pulls it (`FWPULL_*` parameters point at the Pi) |
| Reboot and verify | Companion reboots the FC, waits for its web server, then compares `AUTOPILOT_VERSION` with the `.abin` header |

Progress streams to the UI (`firmware_progress`). Stuck or failed records can be removed with **Cancel** or **Clear Failed & Stuck**.

---

### 10.5 Diagnostics & Remote Log Streaming

**Step 1 — Open Logs & OTA → Diagnostics.** The companion reports every 10 s:

| Metric | Source |
|---|---|
| CPU, memory, disk (%) | `psutil` |
| CPU temperature (°C) | `/sys/class/thermal/thermal_zone0/temp` |
| Network interfaces (IP, bytes) | `psutil` |
| Service states | `systemctl show` (`ActiveState`) for every Quiver unit installed on the Pi: `quiver-hub-client`, `mavlink-router`, `telemetry-forwarder`, `logs-ota`, `hublink`, `mission-planner`, `go2rtc`, `siyi-camera`, `camera-stream`, `tailscale-funnel`. Units that are not installed are left out rather than shown as inactive |
| FC web server health | HTTP GET `http://192.168.144.51:8080/` (reachable + latency) |

**Step 2 — Stream service logs.** In the log stream view, pick a service and start streaming. The choices are Telemetry Forwarder, Mission Planner, MAVLink Router, HubLink, Logs & OTA, Camera Stream, SIYI Camera, go2rtc and Hub Client. The companion runs `journalctl -u <service> -f` and streams the lines to the Hub (`log_stream_line` → `log_stream`). It streams Quiver units only and refuses any other unit name.

Version note: the full unit list arrived after Hub v0.0.2 (Quiver Hub `dev`, commit `6452dfa`). On v0.0.2, the diagnostics grid and the stream selector cover only `telemetry-forwarder`, `logs-ota`, `quiver-hub-client`, `camera-stream` and `siyi-camera`. Check the other units on the Pi with `systemctl status` / `journalctl -u`, or with `diagnose_companion.sh`.

---

### 10.6 Integrating External Systems

The REST API accepts standard HTTP from any client:

| System | Integration Pattern |
|---|---|
| ROS/ROS2 | Subscribe to a topic; POST to `/api/rest/payload/{appId}/ingest` (or `/telemetry/ingest` in push mode) in the callback |
| MAVLink tools on the Pi | Connect as another router client (`udpout://127.0.0.1:14550`) with a unique MAVLink system ID, instead of opening a second FC link |
| ArduPilot Lua | Serve data from the FC web server; a companion relay forwards it to the Hub |
| MQTT bridge | Subscribe to MQTT topics, forward to Hub REST endpoints |
| Node-RED | HTTP request node → Hub REST endpoint |

---

### 10.7 Mission Planning and Flight Commands

The Hub's **Mission Planner** app plans and flies ArduPilot missions through the `mission-planner` service.

**Plan.** Click on the map to add waypoints (waypoint, spline, loiter, land). Set the altitude reference, hold time and per-leg speed. Add survey, perimeter, orbit or spiral patterns, fences (inclusion/exclusion polygons and circles) and rally points. Takeoff and RTL are added automatically. Pre-upload checks flag limits, crossed fence edges, waypoints outside the fences, and points unreachable after a land. Plans import and export as QGroundControl `.plan` and ArduPilot `.waypoints`.

**Fly.** The commands run in order: Upload → Arm → Start, with Pause and RTL available at any time. The status changes only when the drone confirms each step.

| Rule | Why |
|---|---|
| Arm is refused before the current plan is uploaded | The FC must hold the plan on screen |
| Start is refused unless the vehicle is armed and the FC's mission equals the plan | No surprise missions; a disarmed vehicle is never left in AUTO |
| Arm and Start expire after 15 s and are never retried | A command that sat in a queue cannot fire late |
| Pause and RTL are served before everything else; RTL cancels a queued Arm, Start or Upload | Abort always wins |

**FC requirements:** MAVLink 2 on the companion's port (for the fence and rally stores), `AUTO_OPTIONS` including 2, and a GCS (QGroundControl on the MK32) supplying the RC link and Remote ID operator data for arming (§8).

**Bench testing with the props off:** after an RTL or LAND, the FC cannot detect a touchdown without props, so it stays armed. Disarm at the RC transmitter. Never run a Hub mission with the props on without a pilot ready at the RC.

---

## 11. Quick Reference

### Dependencies

Installed by the suite from `requirements-companion.txt`, pinned and verified at install time. Notably `mavsdk==3.17.4` is the legacy gRPC API. MAVSDK 4 is a different, incompatible API, and the services refuse to start with it.

### File Locations

| Path | Purpose |
|---|---|
| `~/quiver/.env` | Shared companion configuration (every service) |
| `~/quiver/*.py` | Companion services and `fc_tool.py` |
| `~/quiver/companion-suite.manifest.json` | Installed suite version and file hashes |
| `/etc/systemd/system/<unit>.service` | `quiver-hub-client`, `mavlink-router`, `telemetry-forwarder`, `logs-ota`, `hublink`, `mission-planner`, `go2rtc`, `siyi-camera`, `camera-stream` |
| `/var/lib/quiver/fc_logs/` | Local FC log cache |
| `~/fc-param-backups/` | FC parameter backups written by `fc_tool.py` |
| `APM/scripts/net_webserver_put.lua` | FC: HTTP server for the SD card (port 8080) |

Logs go to journald: `journalctl -u <unit>`.

### Useful Commands

```bash
# Services
sudo systemctl status quiver-hub-client mavlink-router mission-planner
sudo journalctl -u logs-ota -f
bash ~/quiver/diagnose_companion.sh

# FC
python3 ~/quiver/fc_tool.py prearm
python3 ~/quiver/fc_tool.py get NET_P1_PROTOCOL AUTO_OPTIONS MNT1_TYPE

# Router state (FC link, connected services)
journalctl -u mavlink-router -n 5 --no-pager

# Hub reachability from the Pi
curl -s $HUB_URL/api/rest/health
```

### MAVLink Connection Strings (MAVSDK)

| Use | Connection String |
|---|---|
| Companion services and tools (through the router) | `udpout://127.0.0.1:14550` |
| Router upstream: FC network port | `tcp://192.168.144.51:5760` |
| Router upstream: FC serial | `serial:///dev/ttyAMA0:921600` |
| Simulation (SITL) | `udpin://0.0.0.0:14540` |

### Common DroneCAN Messages

| Message | Data |
|---|---|
| `uavcan.equipment.power.BatteryInfo` | Voltage, current, temperature, state of charge |
| `uavcan.equipment.gnss.Fix` | GPS position, velocity, accuracy |
| `uavcan.equipment.air_data.StaticPressure` | Barometric pressure |
| `uavcan.equipment.ahrs.MagneticFieldStrength` | Magnetometer data |
