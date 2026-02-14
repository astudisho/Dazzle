# Plan: Create Dozzle Docker Compose Setup

**TL;DR**
Create a standalone Dozzle setup in the dozzle folder with a dedicated docker-compose.yml and README.md. Dozzle will monitor all other Docker containers by accessing the Docker socket (`/var/run/docker.sock`). Exposes port 8080 for the web UI.

**Steps**

1. Create docker-compose.yml
   - Define a `dozzle` service with image `amir20/dozzle:latest`
   - Port mapping: `8080:8080`
   - Mount Docker socket: `/var/run/docker.sock:/var/run/docker.sock:ro` (read-only)
   - Set `restart: always` for reliability
   - Add `container_name: dozzle`
   - Optional: Add healthcheck

2. Create README.md
   - Overview of Dozzle and its purpose
   - Installation/setup instructions
   - How to access the UI at `http://localhost:8080`
   - Security notes about Docker socket access
   - Usage tips for monitoring containers

**Verification**

- Run `docker-compose up -d` from the dozzle directory
- Verify container starts: `docker-compose logs dozzle`
- Visit `http://localhost:8080` in browser
- Confirm visibility of immich-server, immich-machine-learning, redis, and database containers
- Check healthcheck status: `docker ps`

**Notes**
- Docker socket mount is read-only for security
- No additional configuration required—works out-of-the-box
- Can be deployed independently from Immich services
