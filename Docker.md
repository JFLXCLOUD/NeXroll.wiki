# Docker

NeXroll can be run in Docker containers for easy deployment and management. Official images are available on Docker Hub.

## Official Images

```bash
docker pull jbrns/nexroll:1.4.6
```

## Linux (Recommended: Host Networking)

Use host networking for direct LAN access to Plex servers.

### docker-compose.yml

```yaml
version: "3.8"
services:
  nexroll:
    image: jbrns/nexroll:1.4.6
    network_mode: "host"
    environment:
      - NEXROLL_PORT=9393
      - NEXROLL_DB_DIR=/data
      - NEXROLL_PREROLL_PATH=/data/prerolls
      - NEXROLL_SECRETS_DIR=/data
      - TZ=UTC
    volumes:
      - ./nexroll-data:/data
    restart: unless-stopped
```

### Setup

```bash
mkdir -p ./nexroll-data
docker compose up -d
# Access at http://YOUR_HOST:9393
```

## All Platforms (Port Mapping)

For Docker Desktop or when host networking isn't available.

### docker-compose.yml

```yaml
version: "3.8"
services:
  nexroll:
    image: jbrns/nexroll:1.4.6
    ports:
      - "9393:9393"
    environment:
      - NEXROLL_PORT=9393
      - NEXROLL_DB_DIR=/data
      - NEXROLL_PREROLL_PATH=/data/prerolls
      - NEXROLL_SECRETS_DIR=/data
      - TZ=UTC
    volumes:
      - ./nexroll-data:/data
    restart: unless-stopped
```

## Docker Run Commands

### Linux/macOS

```bash
mkdir -p ./nexroll-data
docker run --name nexroll --rm -p 9393:9393 \
  -e NEXROLL_DB_DIR=/data \
  -e NEXROLL_PREROLL_PATH=/data/prerolls \
  -e NEXROLL_SECRETS_DIR=/data \
  -e TZ=UTC \
  -v "$(pwd)/nexroll-data:/data" \
  jbrns/nexroll:1.4.6
```

### Windows PowerShell

```powershell
mkdir nexroll-data | Out-Null
docker run --name nexroll --rm -p 9393:9393 `
  -e NEXROLL_DB_DIR=/data `
  -e NEXROLL_PREROLL_PATH=/data/prerolls `
  -e NEXROLL_SECRETS_DIR=/data `
  -e TZ=UTC `
  -v "${PWD}\nexroll-data:/data" `
  jbrns/nexroll:1.4.6
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `NEXROLL_PORT` | Web UI port | `9393` |
| `NEXROLL_DB_DIR` | Database and config directory | `/data` |
| `NEXROLL_PREROLL_PATH` | Preroll storage directory | `/data/prerolls` |
| `NEXROLL_SECRETS_DIR` | Secrets storage directory | `/data` |
| `TZ` | Timezone | `UTC` |
| `NEXROLL_PLEX_URL` | Auto-connect Plex URL | - |
| `NEXROLL_PLEX_TOKEN` | Auto-connect Plex token | - |
| `NEXROLL_JELLYFIN_URL` | Auto-connect Jellyfin URL | - |
| `NEXROLL_JELLYFIN_API_KEY` | Auto-connect Jellyfin API key | - |

## Connecting to Plex/Jellyfin

### Plex Connection

In the web UI Connect page:

- **Method 3: Plex.tv Authentication** (Recommended)
  - Auto-discovers reachable servers
  - Saves credentials across environments

For Docker environments, Plex is typically at:
- `http://host.docker.internal:32400` (Docker Desktop)
- `http://172.17.0.1:32400` (Linux bridge)
- Use default gateway detection

### Jellyfin Connection

Enter your Jellyfin server details:
- URL: `http://host.docker.internal:8096` or LAN IP
- API Key: From Jellyfin Dashboard → Advanced → API Keys

## Path Mappings

Critical for Plex to find preroll files in Docker.

### Common Examples

| Scenario | Local Path | Plex Path |
|----------|------------|-----------|
| Docker → Windows Plex (drive) | `/data/prerolls` | `Z:\Prerolls` |
| Docker → Windows Plex (UNC) | `/data/prerolls` | `\\NAS\Prerolls` |
| Docker → Linux Plex | `/data/prerolls` | `/media/prerolls` |
| Windows → Windows Plex | `C:\Prerolls` | `C:\Prerolls` |

### Testing Mappings

Use Settings → "Test Translation" to verify paths before applying categories.

## Volume Management

### Persistent Data

Mount a host directory to `/data` for persistence:

```yaml
volumes:
  - /host/path/nexroll-data:/data
```

This stores:
- SQLite database (`nexroll.db`)
- Preroll files
- Thumbnails
- Configuration files

### Permissions

Ensure the container can write to mounted volumes:

```bash
# Linux
sudo chown -R 1000:1000 ./nexroll-data

# Or run container as current user
docker run --user $(id -u):$(id -g) ...
```

## Networking Considerations

### Host Networking (Recommended)

```yaml
network_mode: "host"
```

- Direct access to LAN devices
- No port conflicts
- Better performance
- Linux only (not Docker Desktop)

### Port Mapping

```yaml
ports:
  - "9393:9393"
```

- Works on all platforms
- May have NAT/firewall issues
- Plex discovery can be tricky

## Troubleshooting Docker

### Cannot Connect to Plex

- Use host networking when possible
- Try `http://host.docker.internal:32400`
- Check Docker network settings
- Verify Plex firewall rules

### Permission Errors

- Check volume mount permissions
- Use `--user` flag if needed
- Ensure host directory is writable

### Port Already in Use

- Change host port mapping: `"9394:9393"`
- Stop other services using port 9393
- Use `docker ps` to check running containers

### Slow Performance

- Use host networking
- Ensure adequate CPU/memory allocation
- Check disk I/O on mounted volumes

### FFmpeg Issues

- FFmpeg is included in the Docker image
- If missing, check image version
- Verify container has sufficient resources

## Docker Compose Examples

### Full Stack with Plex

```yaml
version: "3.8"
services:
  plex:
    image: linuxserver/plex:latest
    network_mode: "host"
    volumes:
      - ./plex-config:/config
      - ./plex-media:/media
    environment:
      - PUID=1000
      - PGID=1000
    restart: unless-stopped

  nexroll:
    image: jbrns/nexroll:1.4.6
    network_mode: "host"
    environment:
      - NEXROLL_PORT=9393
      - NEXROLL_DB_DIR=/data
      - NEXROLL_PREROLL_PATH=/data/prerolls
      - TZ=America/New_York
    volumes:
      - ./nexroll-data:/data
    depends_on:
      - plex
    restart: unless-stopped
```

### With Traefik Reverse Proxy

```yaml
version: "3.8"
services:
  nexroll:
    image: jbrns/nexroll:1.4.6
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.nexroll.rule=Host(`nexroll.example.com`)"
      - "traefik.http.routers.nexroll.entrypoints=websecure"
      - "traefik.http.routers.nexroll.tls.certresolver=letsencrypt"
    environment:
      - NEXROLL_PORT=9393
    volumes:
      - ./nexroll-data:/data
    restart: unless-stopped
```

## Updating Docker Images

```bash
# Pull latest image
docker pull jbrns/nexroll:latest

# Update running container
docker compose pull
docker compose up -d

# Or with zero downtime
docker compose up -d --scale nexroll=2 --no-deps nexroll
docker compose up -d --scale nexroll=1 --no-deps nexroll
```

## Building Custom Images

For development or custom builds:

```dockerfile
FROM jbrns/nexroll:latest

# Add custom prerolls
COPY ./my-prerolls /data/prerolls

# Custom configuration
COPY ./config.json /data/config.json

# Expose port
EXPOSE 9393
```

Build and run:

```bash
docker build -t my-nexroll .
docker run -p 9393:9393 -v ./data:/data my-nexroll