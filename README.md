# GPU Cost Monitor

![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?logo=windows&logoColor=white)
![Language](https://img.shields.io/badge/Language-C%2B%2B17-00599C?logo=cplusplus&logoColor=white)
![UI](https://img.shields.io/badge/UI-Win32%20API-0078D6)
![Freeware](https://img.shields.io/badge/Price-Freeware-2EA44F)

![NVIDIA](https://img.shields.io/badge/NVIDIA-NVML-76B900?logo=nvidia&logoColor=white)
![AMD](https://img.shields.io/badge/AMD-ADLX-ED1C24?logo=amd&logoColor=white)
![REST API](https://img.shields.io/badge/REST%20API-Supported-009688)
![Fleet monitoring](https://img.shields.io/badge/Fleet%20Monitoring-Supported-007ACC)

**Real-time GPU monitoring. Historical energy tracking. Transparent electricity costs.**

GPU Cost Monitor is a native Windows x64 desktop application written in C++17 using the Win32 API. It monitors GPU utilisation, VRAM usage and power draw in real time, tracks GPU energy consumption, and estimates electricity costs for a single computer or a fleet of connected machines.

Designed for gaming, AI workloads, rendering and other GPU-intensive applications, it combines a compact terminal-inspired interface with persistent statistics, annual cost forecasts and optional programmatic access through a local REST API.

## Screenshots

### Main window

![GPU Cost Monitor main window](screenshots/main_interface_2.png)

### Settings

![GPU Cost Monitor settings dialog](screenshots/settings_interface.png?v=3)

## Features

### GPU monitoring

- **NVIDIA support** via NVML (`nvml.dll`).
- **AMD support** via ADLX (`atio6axx.dll` / `amdxx.dll` / `adlx.dll`).
- Real-time GPU utilisation, VRAM usage and power draw.
- Single-GPU, multi-GPU and multi-machine monitoring.
- Vendor driver DLLs are optional runtime dependencies loaded dynamically. Missing DLLs or GPUs do not prevent startup; unavailable telemetry is displayed as `N/A`.

### Energy and costs

- Energy consumption and electricity costs are calculated from reported GPU power and elapsed time using trapezoidal integration. Downtime without power readings is not counted.
- Historical costs retain the electricity rate in effect when the energy was consumed.
- Consumption and cost totals for today, this week, this month, this year and all recorded history.
- Live hourly and annual cost projections based on current power, plus annual forecasts based on the last 24 hours, 7 days and 30 days of history.
- Configurable electricity rate and currency.

> [!NOTE]
> **What do the energy and cost figures cover?**
>
> GPU Cost Monitor estimates electricity consumption and costs from GPU power telemetry reported by NVIDIA NVML or AMD ADLX. It does not measure total PC consumption at the wall socket. CPU, motherboard, system memory, storage, system fans and power-supply conversion losses are not included as separate system-wide loads.
>
> For example, over two hours at $0.20/kWh:
>
> | Measurement | Average power | Energy | Cost |
> |---|---:|---:|---:|
> | Reported GPU power | 180 W | 0.36 kWh | $0.072 |
> | Entire PC at the wall | 260 W | 0.52 kWh | $0.104 |
>
> These are illustrative readings, not benchmark results. GPU telemetry and wall-socket measurements answer different questions.
>
> To measure the total electricity cost of keeping a PC available for jobs or gaming sessions, use a plug-in energy meter and include waiting and idle periods as well as active workloads. If the PC would have been running anyway, measure its usual consumption over a comparable period and subtract that baseline to estimate the additional energy and cost attributable to the workload.

### Desktop interface

- Compact, fixed-size window with custom chrome, rounded corners and a monospaced terminal aesthetic.
- Two selectable colour themes: **Electric Blue** (default) and **Neon Green**.
- Three statistics tabs: Utilisation, Consumption and Annual Forecast.
- Optional live power and VRAM utilisation chart, updated every second with a five-minute rolling history.
- System tray integration, optional always-on-top mode and automatic launch at Windows login.

### Connectivity and export

- Optional local REST API, bound exclusively to `127.0.0.1`, with optional password authentication.
- Optional fleet monitoring: aggregate GPU statistics from multiple connected computers in one server instance.
- Dependency-free Excel export to a genuine XLSX file, with CSV fallback if XLSX writing fails.

## User interface

The main window is divided into three tabs:

| Tab | Information |
|---|---|
| **Utilisation** | GPU count, GPU utilisation, VRAM usage, power draw and average electricity rate |
| **Consumption** | Energy and cost totals for today, this week, this month, this year and all recorded history |
| **Annual Forecast** | Annual energy and cost projections based on the last 24 hours, 7 days and 30 days |

Right-click the main window to open the context menu:

| Menu item | Description |
|---|---|
| **Show Graph** | Expand the window to display the live power draw and VRAM utilisation graph. |
| **Settings...** | Configure electricity rate, currency, colour theme, REST API, fleet monitoring, startup behaviour and always-on-top mode, or reset cost records. |
| **Export to Excel** | Write `data\gpu_cost_export.xlsx` (CSV fallback if XLSX writing fails). |
| **About** | Display version, copyright and donation information. |
| **Exit** | Exit the application. |

The **—** button minimises the window; **✕** hides it. GPU Cost Monitor also resides in the Windows system tray.

## Configuration

The application creates `config.json` when settings are saved for the first time.

Example configuration:

```json
{
  "electricity_rate": 0.100,
  "currency": "USD",
  "api_enabled": false,
  "api_port": 18744,
  "api_password": "",
  "cloud_enabled": false,
  "net_mode": "server",
  "net_ip": "127.0.0.1",
  "net_port": 18743,
  "cloud_password": "password",
  "launch_at_startup": false,
  "always_on_top": false,
  "show_graph": false
}
```

| Field | Description |
|---|---|
| `electricity_rate` | Electricity cost per kWh (three decimal places). |
| `currency` | Currency identifier shown in the UI and API. |
| `api_enabled` | Start the REST API on launch. |
| `api_port` | REST API port (default: `18744`). |
| `api_password` | REST API password (`""` disables authentication). |
| `cloud_enabled` | Enable fleet monitoring in server or client mode. |
| `net_mode` | `"server"` or `"client"`. |
| `net_ip` | Server address to connect to in client mode. |
| `net_port` | Fleet monitoring port (default: `18743`). |
| `cloud_password` | Shared secret for fleet monitoring (default: `"password"`). |
| `launch_at_startup` | Register the application in the Windows Run key. |
| `always_on_top` | Keep the main window above other windows. |
| `show_graph` | Display the live graph (disabled by default). |

The colour theme can be selected in Settings.

## REST API

Enable the REST API in Settings or set `"api_enabled": true` in `config.json`.

- **Default base URL:** `http://127.0.0.1:18744`
- **Binding:** Loopback only (`127.0.0.1`); not directly reachable from other machines.
- **Response format:** JSON (`Content-Type: application/json`).
- **Connection handling:** Sequential.

### Authentication

When a password is configured under Settings → **API password**, requests must provide the matching password:

- **GET:** query parameter `?password=<password>`.
- **POST:** JSON body field `"password": "<password>"`.

Requests with a missing or incorrect password receive HTTP `401`. If no password is configured, requests are accepted without authentication. Password changes apply live and are evaluated per request.

### Endpoint overview

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/gcm_live_stats` | Retrieve current GPU telemetry, energy totals, costs and forecasts. |
| `GET` | `/gcm_hourly_stats` | Retrieve historical hourly records, optionally filtered by client IP. |
| `POST` | `/gcm_rate` | Update the electricity rate and optionally the currency. |

### `GET /gcm_live_stats`

Returns current live statistics as a JSON object.

**Response — HTTP 200**

```json
{
  "gpu_count": 1,
  "gpu_names": "NVIDIA GeForce RTX 4090",
  "utilization": 45.0,
  "vram_used_bytes": 1073741824,
  "vram_total_bytes": 25769803776,
  "power_w": 250.0,
  "power_limit_w": 450.0,
  "cost_today": 0.05,
  "energy_today": 0.5,
  "cost_this_week": 0.3,
  "energy_this_week": 3.0,
  "cost_this_month": 1.2,
  "energy_this_month": 12.0,
  "cost_this_year": 10.0,
  "energy_this_year": 100.0,
  "cost_total": 10.0,
  "energy_total": 100.0,
  "minute_energy_kwh": 0.001,
  "minute_cost": 0.0001,
  "energy_fcst_base_24h": 120.0,
  "cost_fcst_base_24h": 12.0,
  "energy_fcst_base_7d": 110.0,
  "cost_fcst_base_7d": 11.0,
  "energy_fcst_base_30d": 105.0,
  "cost_fcst_base_30d": 10.5,
  "rate_per_kwh": 0.1,
  "currency": "USD"
}
```

**Field notes:**

- `utilization`, `vram_*`, `power_w` and `power_limit_w` are `null` when the corresponding telemetry is unavailable.
- `cost_*` and `energy_*` period totals include persisted history and the current live minute.
- `energy_fcst_base_*` and `cost_fcst_base_*` contain annual projections based on the last 24 hours, 7 days or 30 days of history.
- Power is expressed in watts, VRAM in bytes, energy in kWh and costs in the configured currency.

### `GET /gcm_hourly_stats`

Returns hourly records whose timestamps satisfy `start_unix <= timestamp < end_unix`.

**Query parameters**

| Parameter | Required | Description |
|---|---|---|
| `start_unix` | Yes | Start of the requested interval, in Unix seconds. |
| `end_unix` | No | End of the interval, in Unix seconds. Defaults to the current time when omitted or set to `0`. |
| `client` | No | Filter by source IP, e.g. `192.168.1.50`. If omitted, records from all source IPs are aggregated per timestamp and `client` is returned as `"aggregated"`. |
| `password` | No | See [Authentication](#authentication). Required if authentication is configured. |

**Response — HTTP 200**

```json
{
  "client": "aggregated",
  "data": [
    {
      "timestamp": 1700000000,
      "gpu_count": 2,
      "gpu_usage_percent": 61.5,
      "vram_usage_percent": 42.0,
      "energy_kwh": 0.123,
      "electricity_rate": 0.1,
      "cost": 0.0123
    }
  ]
}
```

### `POST /gcm_rate`

Updates the electricity rate and, optionally, the currency. The new rate is applied to all live accumulators and persisted to `config.json`.

**Request body**

```json
{
  "rate": 0.15,
  "currency": "EUR",
  "password": "<password>"
}
```

| Field | Required | Description |
|---|---|---|
| `rate` | Yes | Non-negative electricity cost per kWh. |
| `currency` | No | Currency identifier. An omitted or empty value preserves the current currency. |
| `password` | No | Required if authentication is configured. |

**Response — HTTP 200**

```json
{ "ok": true, "rate": 0.150000 }
```

**Endpoint-specific errors — HTTP 400**

```json
{"error":"missing or invalid 'rate'"}
```

```json
{"error":"rate update failed"}
```

### Error responses

| HTTP status | Response body | Description |
|---|---|---|
| `400` | `{"error":"..."}` | Invalid request, e.g. an invalid rate. |
| `401` | `{"error":"invalid or missing password"}` | Authentication failed. |
| `404` | `{"error":"not found"}` | Unknown endpoint or unsupported method. |

### Examples

The following examples use `curl.exe` from Windows Command Prompt (`cmd.exe`).

**Retrieve live statistics:**

```bat
curl.exe "http://127.0.0.1:18744/gcm_live_stats"
```

**Retrieve hourly statistics:**

```bat
curl.exe "http://127.0.0.1:18744/gcm_hourly_stats?start_unix=0&end_unix=9999999999"
```

**Filter hourly statistics by client:**

```bat
curl.exe "http://127.0.0.1:18744/gcm_hourly_stats?start_unix=0&end_unix=9999999999&client=192.168.1.50"
```

**Update the electricity rate and currency:**

```bat
curl.exe -X POST "http://127.0.0.1:18744/gcm_rate" -H "Content-Type: application/json" -d "{\"rate\":0.15,\"currency\":\"EUR\"}"
```

**Requests with password authentication:**

```bat
curl.exe "http://127.0.0.1:18744/gcm_live_stats?password=secret"
curl.exe -X POST "http://127.0.0.1:18744/gcm_rate" -H "Content-Type: application/json" -d "{\"rate\":0.15,\"password\":\"secret\"}"
```

## Fleet monitoring

Fleet monitoring allows multiple machines to stream their GPU statistics to a central GPU Cost Monitor server. It is useful for tracking GPU-related consumption across AI workstations, rendering machines or other multi-computer setups.

Enable **Enable fleet monitoring** in Settings and select the appropriate mode.

| Mode | Behaviour |
|---|---|
| **Server** | Listens on `0.0.0.0:<net_port>` (default port `18743`) and aggregates statistics from connected clients. |
| **Client** | Connects to `<net_ip>:<net_port>`, streams GPU statistics once per second and automatically reconnects if the connection drops. |

The server aggregates power, energy and GPU counts across connected clients, displaying and persisting cumulative fleet statistics.

### Example setup

1. Enable fleet monitoring on the central machine and select **Server** mode.
2. Configure the fleet port and a shared password.
3. Enable fleet monitoring on each additional machine and select **Client** mode.
4. Enter the server's IP address, port and matching password on each client.
5. Allow the configured TCP port through the server's firewall if necessary, restricting access to the intended trusted network.

### Network protocol

Fleet communication uses a lightweight, line-based ASCII TCP protocol. Each message is terminated by `\n`.

```text
Client -> Server: AUTH <password>\n
Server -> Client: OK\n
                  or ERR\n
Client -> Server: DATA <gpu_count> <gpu_usage> <vram_used> <vram_total> <power_w>\n
```

The `DATA` message is sent once per second while connected.

The client is accepted only when its shared secret matches the server's `cloud_password` configuration value. Client data is persisted with the source IP in the `ip_address` column of the CSV files. Historical records can be queried by client through the REST API's `client` parameter.

> [!IMPORTANT]
> The described fleet protocol uses a plaintext shared secret over TCP, not encrypted transport. Change the default fleet password before use, restrict access to trusted networks, and do not expose the fleet port directly to the public internet.

## Data export

Select **Export to Excel** from the right-click menu to export statistics to:

```text
data\gpu_cost_export.xlsx
```

The application generates a genuine XLSX workbook without requiring Microsoft Excel or an external spreadsheet library. If XLSX writing fails, it falls back to CSV.

## Feedback and issues

Bug reports, feature requests and constructive feedback are welcome through the repository's **Issues** tab.

When reporting a problem, please include the application version, Windows version, GPU model, driver version and steps to reproduce the issue, where applicable.
