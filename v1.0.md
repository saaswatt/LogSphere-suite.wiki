# LogSphere v1.0 – Basic Login/Logout Tracker (Legacy)
## Overview

- LogSphere v1.0 is the initial phase of the LogSphere project. It was designed as a simple Linux login/logout tracking tool using Python and systemd services.

### This version:
- Logs login and logout times for each user
- Works with systemd to run automatically in the background
- Serves as the foundation for the enhanced v2.0 user session tracker
> ⚠️ Status: Deprecated. Archived in /legacy/v1.0/ for historical reference.

## Features
- Tracks login time for each user
- Tracks logout time for each user
- Works seamlessly on Linux with systemd
- Generates simple logs (JSON)

## Directory Structure
```bash
v1.0/
├── scripts/             # Python scripts
│   ├── logins.py        # Track login times
│   └── logouts.py       # Track logout times
├── services/            # systemd unit files
│   ├── logger-login.service
│   └── logger-logout.service
└── README.md            # Documentation for v1.0
```

## Prerequisites
- Linux system with `systemd`
- `Python 3.x` installed
- Basic knowledge of `terminal commands`

## Installation
### 1. Copy scripts
```bash
cp scripts/logins.py /usr/local/bin/
cp scripts/logouts.py /usr/local/bin/
chmod +x /usr/local/bin/logins.py
chmod +x /usr/local/bin/logouts.py
```
### 2. Copy services
```bash
sudo cp services/logger-login.service ~/.config/systemd/user/
sudo cp services/logger-logout.service /etc/systemd/system/
```
## Enable and Start Services
# Login service (user-level)
```bash
systemctl --user daemon-reload
systemctl --user enable logger-login.service
systemctl --user start logger-login.service
```
# Logout service (system-level)
```bash
sudo systemctl daemon-reload
sudo systemctl enable logger-logout.service
sudo systemctl start logger-logout.service
```
## Logs
- Log files are created automatically in the default path defined in the scripts.
- Each log contains:
- Username
- Login/Logout timestamp

## Limitations
- Tracks login/logout only (no TTY or session ID)
- No multi-user session identification
- Logs are basic and unstructured

## Legacy
- v1.0 has been superseded by v2.0
- All old scripts, services, and README are archived in /legacy/v1.0/
- For the current version, see LogSphere v2.0 Wiki / README