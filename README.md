# ClickPOS Proxy

A lightweight Windows service that automatically discovers Epson receipt printers on your local network via UDP broadcast and exposes a secure HTTPS endpoint to proxy ePOS print jobs. Supports multiple printers, manual IP entry, and live browser-based management.

## Role-Based Guides

Use the guide that matches your role:

- End users: [END_USER_DAILY_USAGE_GUIDE.md](END_USER_DAILY_USAGE_GUIDE.md)
- Network admins: [NETWORK_ADMIN_SETUP_AND_OPERATIONS_GUIDE.md](NETWORK_ADMIN_SETUP_AND_OPERATIONS_GUIDE.md)
- Government and regulated agencies: [GOVERNMENT_AGENCY_CLI_DEPLOYMENT_GUIDE.md](GOVERNMENT_AGENCY_CLI_DEPLOYMENT_GUIDE.md)
- Development teams: [DEVELOPMENT_TEAM_DEPLOYMENT_GUIDE.md](DEVELOPMENT_TEAM_DEPLOYMENT_GUIDE.md)

## Source Code and Issues

- GitHub repository: https://github.com/Juszzy/ClickPOS-Proxy

## Prerequisites
- [.NET 9.0 Runtime](https://dotnet.microsoft.com/download/dotnet/9.0)

---

## Quick Install via winget

```cmd
winget install ClickPOS.ClickPOSProxy
```

Requires Windows 10/11 or Server 2022+. No manual download or configuration needed â€” winget handles the MSI install and the service starts automatically. See [NETWORK_ADMIN_SETUP_AND_OPERATIONS_GUIDE.md](NETWORK_ADMIN_SETUP_AND_OPERATIONS_GUIDE.md) for full setup.

---

## Feature Overview

ClickPOS Proxy combines network printer discovery, ePOS request routing, local OPOS compatibility, and printer diagnostics in a single Windows service.

- **Automatic Epson discovery** via UDP broadcast on port `3289` during startup warmup.
- **Manual printer management** with persistent entries in `printers.json`.
- **ePOS routing** for `/print`, `/cgi-bin/epos/print`, and `/cgi-bin/epos/service.cgi`.
- **Strict OPOS bridge** for `devid=EPSONPOS`, `devid=EPSONCASH`, and `devid=:{LDN}`.
- **Zebra compatibility** via `/zebra` and raw printing endpoints.
- **DIRPRINT compatibility** via `/dirprint/handle` and legacy WebAppXero routes.
- **Logo management** with local logo upload, preview, and optional OPOS bitmap injection.
- **Certificate management** for uploading PEM to printers and generating self-signed certificates.
- **Automatic RAW TCP/9100 fallback** â€” when any ePOS HTTP request fails (SchemaError, EX_TIMEOUT, or other ePOS error codes), the proxy automatically retries the job via RAW TCP port 9100 (ESC/POS binary). This covers the TM-T88VII firmware â‰¤1.35 `RECOVERY_WAIT` bug as well as other transient ePOS HTTP stack issues. Requires RAW port 9100 enabled in the printer web UI.
- **Built-in service control** with listener settings, restart, and support log export.
- **Dashboard-backed internal API** for status, discovery, diagnostics, and printer configuration.

---

## Listener / Port Configuration

Ports are configured via `listener-settings.json` (created automatically next to the executable on first run):

```json
{
  "httpPort": 80,
  "httpsPort": 443,
  "fallbackPort": 7080,
  "discoveryWarmupMinutes": 1
}
```

| Setting | Description |
|---|---|
| `httpPort` | Plain HTTP listener port (e.g. `80`). Omit or set `null` to disable. |
| `httpsPort` | HTTPS listener port (e.g. `443`). Omit or set `null` to disable. |
| `fallbackPort` | HTTPS-only fallback used only when both `httpPort` and `httpsPort` are absent. Default: `7080`. |
| `discoveryWarmupMinutes` | How long (minutes) the proxy runs active discovery scans after startup. Default: `3` minutes. |

When both `httpPort` and `httpsPort` are set (as in the default config above), the proxy listens on **port 80 (HTTP) and port 443 (HTTPS)** and the `fallbackPort` is ignored.

---

## Command-Line Arguments

CLI arguments override values from `listener-settings.json` at startup.

| Argument | Description |
|---|---|
| `--http-port=N` | Override HTTP listener port |
| `--https-port=N` | Override HTTPS listener port |
| `--port=N` | Override the fallback HTTPS-only port (used only when neither `httpPort` nor `httpsPort` is set) |
| `--printer=IP` | Add a manual printer IP at startup (repeatable) |
| `--cert-path=PATH` | Path to a custom `.pfx` certificate (default: `proxy.pfx` next to the executable) |
| `--cert-password=PWD` | Password for the certificate (default: `ZeroTouch`) |

**Examples:**
```bash
# Pre-seed two printers
ClickPOS Proxy.exe --printer=192.168.1.50 --printer=192.168.1.51

# Override to non-standard ports
ClickPOS Proxy.exe --http-port=8080 --https-port=8443
```

---

## Browser / LAN Passthrough

ClickPOS Proxy is designed to act as a private ePOS passthrough proxy on your LAN. Browser-based POS clients can send ePOS XML directly to the proxy host IP, and the proxy forwards that request to the configured printer.

- Use `POST http://<proxy-ip>:<port>/print?target=<printer-ip>` or the alias paths `/cgi-bin/epos/print` and `/cgi-bin/epos/service.cgi`.
- The request body must be Epson ePOS XML and `Content-Type` should be `text/xml` or `application/xml`.
- The proxy returns the printer's raw XML response or the local OPOS/bridge result.

> For safe operation, keep the proxy on a trusted Private LAN and limit inbound access to the proxy port(s). Do not expose the proxy service on public networks unless you have a secure, managed perimeter.

The proxy includes permissive CORS handling and `Access-Control-Allow-Private-Network: true` so modern browser fetches from other hosts on the same private network are supported.

## Supported Protocols and Routes

The proxy supports these high-level ingress patterns:

- **Standard ePOS print**: `/print`, `/cgi-bin/epos/print`, `/cgi-bin/epos/service.cgi`
- **OPOS compatibility**: `/opos/*`, `/activex/*`, `/legacy/opos/*`, `/WebAppXero/opos/*`
- **Zebra print routing**: `/zebra`, `/zebra/printers`, `/zebra/print/raw`
- **DIRPRINT compatibility**: `/dirprint/handle`, `/WebAppXero/ajax/Controls_PrintLabels,App_Web_wk5nqfxi.ashx`
- **Management and diagnostics**: `/alive`, `/status`, `/clickpos/discovery`, `/printer/*`, `/listener-settings`, `/service/restart`, `/logs`, `/logos`

## Print Routing and Control Device IDs

- `target=IP` selects a specific configured printer when calling `/print` or the ePOS aliases.
- `devid=proxy` is a control device ID. The proxy requires the request payload to contain a non-proxy slave `devid`, otherwise it rejects the request.
- `devid=EPSONPOS`, `devid=EPSONCASH`, and `devid=:{LDN}` are handled as strict local OPOS bridge targets and do not fall back to normal network ePOS routing on failure.
- If the payload is routed to a manual printer target and the `devid` does not match the configured printer path, the proxy ignores the mismatched `devid` and uses the printer's configured device ID.

---

## Printer Discovery

The proxy finds printers two ways:

### 1. Automatic UDP Discovery
After startup the proxy enters a **warmup window** (3 minutes by default, configurable via `discoveryWarmupMinutes` in `listener-settings.json`). During this window it broadcasts an Epson discovery packet on UDP port 3289 every **10 seconds**. Any printer that responds is added to the active list automatically.

Once the warmup window ends, automatic scans stop. Further discovery is triggered on demand via the **Scan** button in the management UI.

### 2. Manual IP Entry
If a printer doesn't respond to UDP (different subnet, firewall, static IP), you can add it manually:

- **Via the web UI** â€” visit `http://localhost` (or `https://localhost`) and use the **Add Printer** field.
- **Via CLI** â€” pass `--printer=192.168.1.50` when starting (can be repeated for multiple printers).
- **Via `printers.json`** â€” manual printers are persisted automatically to `printers.json` next to the executable and survive restarts.

To remove a manual printer, use the **Remove** button in the web UI, or delete its entry from `printers.json` and restart.

---

## Management UI

Open `http://localhost` (or `https://localhost`) in a browser to access the built-in management interface:

- **Printers panel** â€” lists all active printers with their source (auto-discovered or manual). Refreshes every 5 seconds.
- **Add Printer & Templates** â€” enter an IP and select a template (e.g., Legacy Intelligent, TM-T88VII, Modern Intelligent). This automatically configures the correct port, SOAP wrapping settings, and ePOS path.
- **Remove** â€” removes a manual printer from the list and from `printers.json`.
- **Clear All Printers** â€” clears both manual and discovered printers from the current proxy state in one action.
- **SSL Certificate Upload** â€” A dedicated panel to paste PEM-encoded certificates directly to a printer (targeting the `sslcert` service).
- **Verify Connection (Test Print)** â€” select a target printer, edit the ePOS XML payload, and send a test job. The response is color-coded green (success) or red (error) with parsed status bits (e.g., "Cover Open").

---

## Installing as a Windows Service

Running as a Windows Service means the proxy starts automatically with the machine, even before a user logs in.

Use the built-in scripts from an **elevated** PowerShell window:

```powershell
# Install or update service, open firewall ports 80/443, and start service
powershell -ExecutionPolicy Bypass -File .\install-service.ps1
```

Production note:
- UAC is only required once during install/update (administrative change).
- At boot, Windows Service Control Manager starts the service automatically with no UAC prompt.
- The installer configures automatic restart recovery if the service exits unexpectedly.

To stop/remove service and cleanup firewall rules:

```powershell
powershell -ExecutionPolicy Bypass -File .\uninstall-service.ps1
```

---

## SSL Certificate

On first run, if no certificate is found, a self-signed certificate (`proxy.pfx`) is generated automatically next to the executable. It includes Subject Alternative Names for `localhost`, the machine hostname, and loopback IPs.

Since it is self-signed, browsers will show a security warning â€” you can safely bypass it on a local network, or install the certificate into the Windows Trusted Root store to suppress the warning.

### Using a custom certificate
```bash
ClickPOS Proxy.exe --cert-path="C:\certs\my.pfx" --cert-password="mypassword"
```

### Certificate password
The built-in auto-generated certificate is saved with the password `ZeroTouch`. To override, either pass `--cert-password=` on the command line or set the `ZEROTOUCH_CERT_PASSWORD` environment variable:
```powershell
$env:ZEROTOUCH_CERT_PASSWORD = "MySecurePassword"
ClickPOS Proxy.exe
```
A CLI `--cert-password=` argument takes precedence over the environment variable.

### Upgrading from an older version
Earlier versions generated certificates without a SAN extension â€” browsers will hard-reject these. If you have an existing `proxy.pfx`, delete it and restart. A new certificate with SAN will be generated automatically.

---

## System Tray App

A system tray app (`ClickPOS Proxy Tray`) runs at user logon and provides:
- Balloon notifications when printers go offline or come back online
- Local IP change alerts when the proxy host network address changes
- Right-click menu: Open Dashboard, View Logs, Check Now, Restart Proxy Service, Exit
- **View Logs** â€” opens a live dark-themed log window polling the proxy every 3 seconds
- Current local NIC IPs are shown in the tray menu and tooltip for easier diagnostics

The tray requires the **.NET 9 Windows Desktop Runtime (x64)**. `install-dotnet-prereq.ps1` installs this automatically.

---

## Logging & Troubleshooting

Logs are written to the `logs\` folder next to the executable. A new file is created each day (e.g. `proxy-20240410.txt`); the last 7 days are kept.

Log entries include:
- Printer discovery changes (printers added/removed from the active list)
- Each print job â€” target IP, payload size, ePOS response code and status
- Timeout and communication errors with full stack traces
- Certificate warnings (missing SAN)

**Common issues:**

| Symptom | Likely cause | Fix |
|---|---|---|
| `address already in use` on port 80 or 443 | Another process owns the port | Edit `listener-settings.json` to change `httpPort` / `httpsPort`, then restart the service |
| Printer shows as auto but jobs fail | Printer is behind a firewall | Add it as manual and verify the IP is reachable |
| Browser shows certificate error | Self-signed cert not trusted | Bypass once in browser, or install `proxy.pfx` into Trusted Root |
| Printer never discovered | UDP broadcast blocked | Add the printer IP manually via the UI or `--printer=` |

### One-Command Health Check
Run this from the project root to validate service state, local/LAN TCP listeners, and HTTP status endpoint response:

```powershell
powershell -ExecutionPolicy Bypass -File .\health-check.ps1
```

Expected result: `HEALTH CHECK: PASS`

---

## Remote Access (Other PCs)

The proxy listens on all network interfaces by default (HTTP port 80, HTTPS port 443 per default config). To allow other PCs to send print jobs:

1. **Firewall:** Open inbound TCP `80` and `443` on the host PC. The install script does this automatically.
2. **Print:** Other PCs send jobs to `https://[HOST-IP]/print` or `http://[HOST-IP]/print`.
3. **Manage:** The management UI is accessible at `http://[HOST-IP]` or `https://[HOST-IP]` from any PC on the network.
4. **Discovery:** Only the host PC runs UDP discovery â€” other PCs talk to the proxy, not the printer directly.
