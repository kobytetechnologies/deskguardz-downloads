# DeskGuardz.ai Binary Downloads (`deskguardz-downloads`)

Public release artifact host for **DeskGuardz.ai** lightweight endpoint & viewer packages served via GitHub Releases CDN (`DESKGUARDZ_AGENT_CDN_BASE_URL`).

## What is hosted here
Only compiled, standalone stripped native binaries (no source code, no credentials, no customer/session data) are published under tagged **GitHub Releases** (e.g. `v1.0.0`):

### 1. Client / Candidate / Employee Endpoint Agent (~1.8–7.1 MB)
- `DeskGuardz-Client-Endpoint-Agent-win64.exe` (Windows x64 background service)
- `DeskGuardz-Client-Endpoint-Agent-darwin` (macOS background service)
- `DeskGuardz-Client-Endpoint-Agent-linux` (Linux x64 background service)
- `DeskGuardz-Employee-Tray-win64.exe` (Windows interactive tray UI with Privacy Masking, Opus Voice toggle & `<1s` Stop)

### 2. Admin / Technician Thin Quick-Viewer (Zero Telemetry)
- `DeskGuardz-Admin-ThinViewer-win64.exe` (Windows x64 thin controller)
- `DeskGuardz-Admin-ThinViewer-darwin` (macOS thin controller)
- `DeskGuardz-Admin-ThinViewer-linux` (Linux x64 thin controller)
- `SHA256SUMS.txt`

## Publishing a new release
From the `deskguardz` source repository (`/Users/veera/work/code/deskguardz`):

```bash
make build
cd agent
GOOS=windows GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o ../bin/deskguardz-agent-svc.exe ./cmd/management
GOOS=windows GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o ../bin/deskguardz-employee-ui.exe ./cmd/employee-ui
GOOS=windows GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o ../bin/deskguardz-admin-viewer.exe ./cmd/admin-viewer
cd ../bin
sha256sum * > SHA256SUMS.txt
gh release create v1.0.0 * --repo kobytetechnologies/deskguardz-downloads --title "DeskGuardz Agent & Thin Viewer v1.0.0" --notes-file SHA256SUMS.txt
```

Then configure `ci/deskguard.env`:

```env
DESKGUARDZ_AGENT_CDN_BASE_URL=https://github.com/kobytetechnologies/deskguardz-downloads/releases/download/v1.0.0
```
