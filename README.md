# Dozzle - Docker Logs Viewer

Dozzle is a lightweight, real-time log viewer for Docker containers. It provides a simple web interface to monitor and view logs of all running containers in your Docker environment.

## Overview

Dozzle connects to the Docker daemon via the Docker socket and displays live logs from all containers. It's perfect for:
- Monitoring container logs in real-time
- Debugging container issues quickly
- Viewing logs from multiple containers simultaneously
- Lightweight alternative to complex logging stacks

## Installation & Setup

### Prerequisites
- Docker and Docker Compose installed
- Access to the Docker socket on your host

### Quick Start

1. Navigate to the dozzle directory:
   ```bash
   cd /home/astudillo/Documents/Code/dozzle
   ```

2. Start the Dozzle container:
   ```bash
   docker-compose up -d
   ```

3. Verify the container is running:
   ```bash
   docker-compose logs dozzle
   ```

## Accessing the UI

Open your web browser and navigate to:
```
http://localhost:8080
```

The Dozzle dashboard will display all running containers with their real-time logs.

## Features

- **Real-time Log Streaming**: View container logs as they happen
- **Container Management**: See all running and stopped containers
- **Search & Filter**: Find specific log entries quickly
- **Multiple Containers**: Monitor multiple containers simultaneously
- **Clean Interface**: Simple, intuitive web UI
- **No Configuration Required**: Works out-of-the-box

## Security Notes

- The Docker socket is mounted as **read-only** (`/var/run/docker.sock:ro`)
- This prevents Dozzle from making changes to your containers
- Ensure only trusted users have access to the Dozzle UI
- Consider using reverse proxy with authentication for production environments

## Usage Tips

- **Container Selection**: Click on container names to view their logs
- **Search Logs**: Use the search feature to find specific log entries
- **Auto-scroll**: Enable auto-scroll to follow live logs
- **Clear Logs**: Note that clearing logs in the UI only clears the display, not the actual container logs

## Troubleshooting

### Container won't start
```bash
docker-compose logs dozzle
```
Check for permission issues with the Docker socket.

### Cannot see containers
Verify the Docker socket mount is correct and readable:
```bash
ls -la /var/run/docker.sock
```

### Performance issues
Dozzle is lightweight, but with many containers or high log volume, check system resources:
```bash
docker stats dozzle
```

## Configuration

The current setup requires no environment variables. All settings are configured in `docker-compose.yml`.

## Stopping Dozzle

To stop the Dozzle container:
```bash
docker-compose down
```

## Additional Resources

- [Dozzle GitHub Repository](https://github.com/amir20/dozzle)
- [Docker Documentation](https://docs.docker.com/)
