# CasaOS MOTD Backup

This repository contains a backup of the Message of the Day (MOTD) from my CasaOS home server.

## What is MOTD?

The Message of the Day (MOTD) is a message that is displayed to users when they log into a Unix/Linux system via SSH or other terminal connections. It typically provides useful system information, status updates, and welcome messages.

## CasaOS Server Information

- **Server Name**: casaos
- **OS**: Debian GNU/Linux 11
- **Purpose**: Home server running CasaOS
- **Backup Date**: August 27, 2025

## MOTD Content

The following is the complete MOTD as retrieved from the CasaOS server:

### Dynamic MOTD (`/run/motd.dynamic`)

```
 __  __            _   _                        ____                          
|  \/  | __ ___  _| | | | ___  _ __ ___   ___  / ___|  ___ _ ____   _____ _ __ 
| |\/| |/ _` \ \/ / |_| |/ _ \| '_ ` _ \ / _ \ \___ \ / _ \ '__\ \ / / _ \ '__|
| |  | | (_| |>  <|  _  | (_) | | | | | |  __/  ___) |  __/ |   \ V /  __/ |   
|_|  |_|\__,_/_/\_\_| |_|\___/|_| |_| |_|\___| |____/ \___|_|    \_/ \___|_|   

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🌤️  Weather: Wednesday, August 27
              Condition:   Overcast
     .--.     Temperature: 72.1°F (feels like 72.6°F)
  .-(    ).   Wind:        2.7 mph ↖
 (___.__)__)  Humidity:    55% | 0 inch
              Pressure:    1010 hPa
             
🖥️  System: casaos                 ⏱️  Uptime: 2 weeks, 5 days, 3 hours, 33 minutes
🟢 Load: 0.56                       💚 Memory: 2.0Gi/15Gi
❄️ CPU Temp: 46.0°C                 🌐 Local IP: 10.0.0.249
💾 Disk: 9.8G/27G (40%)             🔗 Tailscale IP: 100.102.219.105
🐳 Docker: 9 running 2 stopped
    🟢 casaos_rust
    🟢 golink
    🟢 lofi-radio-app
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Static System Files

#### `/etc/issue`
```
Debian GNU/Linux 11 \n \l
```

#### `/etc/issue.net`
```
Debian GNU/Linux 11
```

## Features of This MOTD

This MOTD displays comprehensive system information including:

- **ASCII Art Header**: Custom "Max Home Server" branding
- **Weather Information**: Real-time weather data with icons
- **System Status**: 
  - Server hostname and uptime
  - System load average
  - CPU temperature
  - Memory usage
  - Disk usage statistics
- **Network Information**:
  - Local network IP address
  - Tailscale VPN IP address
- **Docker Status**: 
  - Container count (running/stopped)
  - List of running containers

## Technical Details

- The main MOTD content is generated dynamically and stored in `/run/motd.dynamic`
- This suggests the system uses a script or service to update the MOTD with current system stats
- The weather integration indicates external API usage for meteorological data
- Docker integration shows container management capabilities
- Tailscale integration indicates VPN connectivity for remote access

## Purpose of This Backup

This backup serves to:
1. Preserve the custom MOTD configuration for future reference
2. Document the system status at the time of backup
3. Provide a template for recreating similar MOTD setups
4. Maintain a historical record of the home server setup

---

*Backup created on: August 27, 2025*
*Server: CasaOS (Debian 11)*
