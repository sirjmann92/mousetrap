# MouseTrap

_A beginner-friendly Docker web app for automating MyAnonaMouse seedbox and account management._

<p align="center">
  <img src="https://github.com/sirjmann92/mousetrap/raw/main/frontend/src/assets/mousetrap-icon.svg" alt="MouseTrap logo" width="120" height="120" />
</p>

![MouseTrap dashboard](images/mousetrap-001.png)

---

## 🚀 Quick Start

**1. Create a `compose.yaml` file:**

```yaml
services:
  mousetrap:
    image: ghcr.io/sirjmann92/mousetrap:latest  # Or: sirjmann92/mousetrap:latest
    container_name: mousetrap
    environment:
      - TZ=Europe/London # Your timezone
      - PUID=1000        # Your host user ID  
      - PGID=1000        # Your host group ID
    volumes:
      - ./config:/config # Persistent settings
    ports:
      - 39842:39842
```

**2. Start MouseTrap:**
```bash
docker compose up -d
```

**3. Configure:** Visit [http://localhost:39842](http://localhost:39842)

---

## 🛠️ Features

- **Web UI**: Modern interface for all automation and configuration
- **Multi-session**: Manage multiple MAM accounts in one instance
- **Automation**: Auto-purchase VIP and upload credit with smart triggers
- **Indexer Integrations**: Automatic MAM session ID sync with Prowlarr, Chaptarr, Jackett, AudioBookRequest, and/or Autobrr, MAM session validity detection
- **Notifications**: Email (SMTP), Webhook (incl. Discord), Apprise, and Pushover with event filtering
- **Proxy support**: Global proxy management with testing and IP detection
- **Port monitoring**: Monitor container ports, auto-restart with stack support
- **IP monitoring modes**: Flexible IP monitoring for different network setups
- **Event log**: Persistent log of checks, purchases and port monitoring actions, filterable by session or global events

---

## 🎯 IP Monitoring Modes

MouseTrap offers three IP monitoring modes to suit different use cases and network environments:

### 🔄 Auto (Full) - Default Mode
- **Automatic IP detection**: Uses multiple IP lookup services with fallbacks
- **Change monitoring**: Detects IP/ASN changes and auto-updates seedbox configuration
- **Smart fallbacks**: Includes DNS-free endpoints for restrictive networks
- **Best for**: Dynamic IPs, standard internet connections, properly configured VPNs

### ✋ Manual Mode  
- **IP detection for convenience**: Shows current IP for easy configuration
- **User-controlled updates**: Manual IP entry and updates only
- **Full automation**: All purchase automation continues normally
- **Best for**: Semi-static IPs, controlled environments, troubleshooting

### 🔒 Static (No Monitoring) Mode
- **IP detection for convenience**: Shows current IP but no change monitoring  
- **Zero monitoring overhead**: No IP change comparisons or auto-updates
- **Full automation**: All purchase automation continues independently
- **Best for**: Static IPs, restricted networks, VPN environments with DNS issues

**Configure per session:** Each session can use a different monitoring mode based on its network requirements.

---

## 📋 Environment Variables

| Variable            | Description                              | Default | Example/Notes             |
|---------------------|------------------------------------------|---------|---------------------------|
| `TZ`                | Timezone for logs and scheduling         | UTC     | `Europe/London`           |
| `PUID`              | User ID for volume permissions           | 1000    | Match your host user      |
| `PGID`              | Group ID for volume permissions          | 1000    | Match your host group     |
| `MOUSETRAP_PUID`    | User ID (Podman-safe alternative)        | 1000    | Use if PUID conflicts     |
| `MOUSETRAP_PGID`    | Group ID (Podman-safe alternative)       | 1000    | Use if PGID conflicts     |
| `DOCKER_HOST`       | Docker socket or proxy URL               | None    | `tcp://docker-proxy:2375` |
| `DOCKER_GID`        | Docker group ID for port monitoring     | 992     | See troubleshooting guide |
| `IPINFO_TOKEN`      | ipinfo.io API token (recommended)        | None    | Improves IP detection     |
| `IPDATA_API_KEY`    | ipdata.co API key (optional)             | test    | 1,500 requests/day free   |
| `LOGLEVEL`          | Backend log level                        | INFO    | DEBUG, INFO, WARNING      |
| `PORT`              | Port the web UI and API listen on        | 39842   | Only if 39842 conflicts   |
| `CONFIG_DIR`        | Settings and session state directory     | /config | Rarely changed; for non-Docker installs |

> **Note:** For port monitoring, either mount `/var/run/docker.sock` OR set `DOCKER_HOST` to a Docker Socket Proxy
> 
> **Podman Users:** Use `MOUSETRAP_PUID`/`MOUSETRAP_PGID` instead of `PUID`/`PGID` (Podman auto-sets PUID/PGID which can conflict)

---

## 🔧 Enhanced IP Detection & API Tokens

MouseTrap uses an **intelligent token-aware fallback chain** for maximum reliability across all IP monitoring modes. While the system works without any tokens, adding API tokens significantly improves performance and reliability for IP detection.

### API Token Setup

#### IPinfo.io Token (Highly Recommended) 🚀
IPinfo.io offers a free API token with generous limits that provides the best reliability:

1. **Sign up** for a free account at [ipinfo.io/signup](https://ipinfo.io/signup)
2. **Copy your API token** from the dashboard  
3. **Add to your environment** (see Docker Compose example below)

**Benefits:** 50,000 requests/month, highest priority in fallback chain, best data quality

#### ipdata.co API Key (Optional but Recommended) 🛡️  
ipdata.co provides an excellent fallback option:

1. **Sign up** for a free account at [ipdata.co/pricing.html](https://ipdata.co/pricing.html)
2. **Get your free API key** from the dashboard
3. **Add to your environment** (see Docker Compose example below)

**Benefits:** 1,500 requests/day free tier, improved fallback reliability, HTTPS protocol

### Docker Compose Configuration
```yaml
environment:
  - IPINFO_TOKEN=your_ipinfo_token_here      # Recommended: 50,000 requests/month
  - IPDATA_API_KEY=your_ipdata_api_key_here  # Optional: Improves fallback reliability
```

### IP Lookup Fallback Chain

MouseTrap tries the token-backed providers first, then falls back through free services (ipdata.co, ip-api.com, IPinfo Standard, ipify) and finally hardcoded DNS-free endpoints for restrictive VPN/DNS environments. The full chain, rate limits and per-token ordering are in **[IP Lookup Optimization](docs/ip-lookup-optimization.md)**.

> **💡 Recommendation:** Get both tokens for maximum resilience, but IPinfo token alone provides excellent reliability.

---

## 📝 Configuration & Data

- All settings and state are stored in `/config` (if mapped as a volume)
- Each session: `config/session-*.yaml` (created via the UI). Sessions are independent — each has its own MAM ID, IP, proxy and automation settings
- Proxies: `config/proxies.yaml` (global; sessions reference proxies by label)
- Port Monitoring: `config/port_monitoring_stacks.yaml` (auto-created/updated)
- Global options: `config/config.yaml` (auto-created/updated)
- These locations can be overridden with the `CONFIG_DIR` environment variable (see Environment Variables).

---

## 🔍 Port Monitoring (Optional)

- The Port Monitoring card is global (not per-session) and monitors the reachability of Docker container ports. Each check has its own interval (minimum 1 minute), and status is color-coded (green/yellow/red).
- To support "compose stacks" (multiple services in a single Docker Compose file), you can monitor a primary container (e.g. VPN) and define secondary containers. MouseTrap restarts the primary container, waits for it to stabilize, then restarts all secondary containers that depend on it for network connectivity.
- All checks and restarts are logged in the event log. If Docker permissions are missing, the UI shows a warning and the rest of the app works normally.

![MouseTrap port monitoring stack](images/port_monitor_stack.png)

MouseTrap supports two methods for Docker access (required for port monitoring):

#### Method 1: Docker Socket Proxy (Recommended for Production)

More secure - no direct socket access required:

```yaml
services:
  docker-proxy:
    image: tecnativa/docker-socket-proxy
    container_name: docker-proxy
    environment:
      - CONTAINERS=1    # Allow container operations
      - POST=1          # Allow POST operations (restart)
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - mousetrap-network
    restart: unless-stopped

  mousetrap:
    image: ghcr.io/sirjmann92/mousetrap:latest  # Or: sirjmann92/mousetrap:latest
    container_name: mousetrap
    environment:
      - TZ=Europe/London
      - DOCKER_HOST=tcp://docker-proxy:2375  # Connect via proxy
    volumes:
      - ./config:/config
      # No docker.sock mount needed!
    networks:
      - mousetrap-network
    depends_on:
      - docker-proxy
    ports:
      - 39842:39842
    restart: unless-stopped

networks:
  mousetrap-network:
```

#### Method 2: Direct Socket Access

Add Docker socket access directly:

```yaml
volumes:
  - ./config:/config
  - /var/run/docker.sock:/var/run/docker.sock:ro  # Add this line
```

If your Docker group GID isn't 992:
```bash
# Find your Docker group GID
getent group docker
# Output: docker:x:281:

# Set in compose.yaml
environment:
  - DOCKER_GID=281  # Use your actual GID
```

---

## 📚 Documentation

- **[Features Guide](docs/features-guide.md)**: Comprehensive feature overview and usage
- **[Indexer Integrations](docs/indexer-integrations.md)**: Prowlarr, Chaptarr, Jackett, AudioBookRequest & Autobrr MAM ID sync and expiry tracking
- **[API Reference](docs/api-reference.md)**: Complete REST API documentation  
- **[Troubleshooting](docs/troubleshooting.md)**: Common issues and solutions
- **[Architecture & Rules](docs/architecture-and-rules.md)**: Technical implementation details
- **[Purchase Rules](docs/purchase_rules.md)**: Automation logic and guardrails
- **[CHANGELOG](docs/CHANGELOG.md)**: Recent features & bugfixes
- **[Purchase Logging & Event Log](docs/purchase_logging_and_event_log.md)**: Event log details
- **[Gluetun HTTP Proxy Setup](https://github.com/qdm12/gluetun-wiki/blob/main/setup/options/http-proxy.md)**: External VPN proxy guide

---

## 🆘 Quick Troubleshooting

**Can't access UI?** Check port mapping and firewall settings  
**Docker permissions error?** Mount Docker socket and set correct DOCKER_GID  
**Automation not working?** Verify only one session per MAM user has automation enabled  
**Proxy issues?** Try the VPN's Docker network IP rather than the host's IP.

For detailed troubleshooting: **[docs/troubleshooting.md](docs/troubleshooting.md)**

---

## 💬 Support

- **Issues**: [GitHub Issues](https://github.com/sirjmann92/mousetrap/issues)
- **Logs**: Enable `LOGLEVEL=DEBUG` and check container logs for troubleshooting

---

## 🧑‍💻 Advanced Options

### Build from Source

If you want to build your own image:

```bash
git clone https://github.com/sirjmann92/mousetrap.git
cd mousetrap
# In your compose.yaml, use 'build: .' instead of 'image:...'
docker compose up --build -d
```

---

## 🌐 VPN Integration

MouseTrap can connect to MyAnonaMouse via your VPN container in two ways:

### 1. Native Networking (Docker Compose network)
- Place MouseTrap and your VPN container (e.g., Gluetun, binhex/arch-delugevpn) on the same Docker network.
- Set the `mam_ip` in your session config (`IP Address` in the UI) to the VPN's external IP.
- All MAM API calls go out via the VPN container when you set `network_mode: "service:gluetun"` (or your VPN container name) in Compose; see Full Docker Compose Examples #1 below.

### 2. Proxy Configuration (Recommended for multi-session/multi-IP)

MouseTrap supports global proxy management and instant proxy testing:

- **Add, edit, or delete proxies** in the Proxy Configuration card. Proxies are stored globally and can be reused across sessions.
- **Test proxies instantly**: When you select a proxy in the Session Configuration card, MouseTrap will immediately test the connection and display the detected public IP (the IP that MAM will see).
- **Use the detected proxied IP**: Click the "USE PROXY IP" button to instantly fill the session's IP field with the tested public IP for the selected proxy.
- **Supports authentication**: Enter host, port, username, and password as needed.

#### Example: Gluetun HTTP Proxy
- Enable HTTP proxy in Gluetun: [Gluetun HTTP Proxy Docs](https://github.com/qdm12/gluetun-wiki/blob/main/setup/options/http-proxy.md)
- Add a proxy in MouseTrap with host, port, and (if set) your proxy username/password.
- Select the proxy in your session config and use the "USE PROXY IP" button to set the correct public IP.

Note: See Full Docker Compose Examples #2 below for an example using MouseTrap with Gluetun's HTTP proxy

---

## 🏗️ Full Docker Compose Examples

### 1. Native VPN Networking (network_mode)

```yaml
services:
  gluetun:
    image: qmcgaw/gluetun
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPN_SERVICE_PROVIDER=protonvpn
      - OPENVPN_USER=youruser
      - OPENVPN_PASSWORD=yourpass
      - TZ=Europe/London
    ports:
      - 39842:39842  # Expose MouseTrap's web UI via VPN container
    volumes:
      - ./gluetun:/gluetun

  mousetrap:
    image: ghcr.io/sirjmann92/mousetrap:latest
    container_name: mousetrap
    network_mode: "service:gluetun"
    environment:
      - TZ=Europe/London
      - PUID=1000
      - PGID=1000
      - DOCKER_GID=281 # (Optional) Set to your host's Docker group GID if not 992
    volumes:
      - ./config:/config
      - /var/run/docker.sock:/var/run/docker.sock:ro #Optional, for port monitoring support
    # No ports here! All traffic is routed through gluetun
```

- Access the UI at `http://localhost:39842` (traffic is routed through the VPN container).
- Set `PORT` on `mousetrap` only if 39842 conflicts, and change the published port on `gluetun` to match.

### 2. HTTP Proxy Mode (recommended for multi-session)

```yaml
services:
  gluetun:
    image: qmcgaw/gluetun
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPN_SERVICE_PROVIDER=protonvpn
      - OPENVPN_USER=youruser
      - OPENVPN_PASSWORD=yourpass
      - TZ=Europe/London
      - HTTPPROXY=on
      - HTTPPROXY_USER=proxyuser
      - HTTPPROXY_PASSWORD=proxypass
    ports:
      - 8888:8888  # HTTP proxy
    volumes:
      - ./gluetun:/gluetun

  mousetrap:
    image: ghcr.io/sirjmann92/mousetrap:latest  # Or: sirjmann92/mousetrap:latest
    container_name: mousetrap
    environment:
      - TZ=Europe/London
      - PUID=1000
      - PGID=1000
      - DOCKER_GID=281 # (Optional) Set to your host's Docker group GID if not 992
    volumes:
      - ./config:/config
      - /var/run/docker.sock:/var/run/docker.sock:ro #Optional, for port monitoring support
    ports:
      - 39842:39842
    depends_on:
      - gluetun
```
### 🐭 Unraid Full Docker Compose Example

For Unraid users, here is a full example `compose.yaml` configuration:

```yaml
services:
  mousetrap:
    image: ghcr.io/sirjmann92/mousetrap:latest  # Or: sirjmann92/mousetrap:latest
    # build: ../src # Uncomment if you want to build from source instead of using the pre-built image
    container_name: Mousetrap
    # network_mode: container:qbittorrent-vpn # Shares network with qbittorrent-vpn for VPN routing
    environment:
      - TZ=America/Chicago
      - PUID=99
      - PGID=100
      - DOCKER_GID=281
#      - LOGLEVEL=INFO # Optional - Set level for troubleshooting
#      - IPINFO_TOKEN=your_token_here # Optional
    volumes:
      - ../config:/config # Persist configs (use absolute if needed, e.g., /mnt/user/appdata/mousetrap/config)
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped
```

Adjust paths and environment variables as needed for your Unraid setup.

**Notes:**
- The `/var/run/docker.sock` mount is only required if you want to enable the Port Monitoring feature. Without it, all other features will work normally.
- In HTTP proxy mode, enter your proxy credentials in each session's proxy config in the MouseTrap UI that you want to route through the proxy's connection.
- For other VPN containers see their docs for enabling Privoxy or HTTP proxy and adjust the Compose file accordingly.
- In VPN mode, only the VPN container should expose ports. In non-VPN/proxy mode, expose 39842 on the `mousetrap` service.
- The backend listens on port 39842 by default; you can override this with the `PORT` environment variable in case of conflicts.

---

## 🔔 Notifications

MouseTrap supports notifications via Email (SMTP), Webhook (including Discord), Apprise, and Pushover. Configure and test these in the Notifications card in the UI.

### Email (SMTP)

- Enter your SMTP server details, username, password, and recipient email in the UI.
- For Gmail, you must use an <b>App Password</b> (not your main password) and enable 2-Step Verification on your account.
- Host: <b>smtp.gmail.com</b>
- Port: <b>587</b> (TLS) or <b>465</b> (SSL)
- See the UI tooltip for a quick Gmail setup guide, or visit:
  - [Create App Password](https://support.google.com/mail/answer/185833?hl=en)
  - [SMTP Setup Instructions](https://support.google.com/a/answer/176600?hl=en)

### Webhook

- Enter your webhook URL in the UI. For Discord, check the "Discord" box to send Discord-compatible messages.


### Apprise

- Send notifications via an Apprise installation to any number of notification services.
- In the UI, set:
  - Apprise URL: e.g., `http://apprise:8000` (base URL only; do not include `/notify`)
  - Notify URL String: e.g., `tgram://<bot-token>/<chat-id>` (see Apprise docs for providers)
- See [Apprise documentation](https://github.com/caronc/apprise) for setup and building the notify URL string.

### Pushover

- Send push notifications directly to your devices via [Pushover](https://pushover.net).
- In the UI, set:
  - **User Key**: found on your Pushover account dashboard.
  - **API Token**: create a free app at [pushover.net/apps/build](https://pushover.net/apps/build) (name it "MouseTrap"); the token is shown immediately after creation.
- No server exposure or inbound connectivity required — MouseTrap posts outbound to Pushover's API.

---

## 📝 Logging & Debugging

MouseTrap uses Python's standard logging with timestamps and log levels (DEBUG, INFO, WARNING, ERROR, CRITICAL).

- **Control log level with the `LOGLEVEL` environment variable.**
- Default is `INFO`. For troubleshooting, set `LOGLEVEL=DEBUG` in your Compose file or environment.
- All backend checks, updates, warnings/errors, and port monitoring actions are also logged to the persistent event log (viewable in the UI and filterable).

### Example: Enable DEBUG Logging in Docker Compose

```yaml
services:
  mousetrap:
    # ...other config...
    environment:
      - LOGLEVEL=DEBUG
      - TZ=Europe/London
      - PUID=1000
      - PGID=1000
    # ...
```

---

## 🤝 Contributing

Contributions are welcome. See **[CONTRIBUTING.md](CONTRIBUTING.md)** for local development setup, the lint and test commands to run before opening a pull request, and how releases are versioned.
