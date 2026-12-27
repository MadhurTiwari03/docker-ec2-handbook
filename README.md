# 🐳 Docker & EC2 Command Handbook

A complete reference repository of Docker, Docker Compose, and AWS EC2 commands—with clear explanations of what each command does.

---

## 1. Docker Installation & EC2 Setup

### Amazon Linux 2023
```bash
sudo dnf update -y
# Updates all installed OS packages to their latest security and bug-fix versions (-y auto-confirms prompts).

sudo dnf install -y docker docker-compose-plugin
# Installs the Docker Engine (daemon + CLI) and the Docker Compose v2 plugin.
```

### Ubuntu (22.04 / 24.04)
```bash
sudo apt-get update -y
# Refreshes the local package index so Ubuntu knows where to download the latest versions.

sudo apt-get install -y docker.io docker-compose-v2
# Installs the Docker Engine and Docker Compose v2 from Ubuntu's package repository.
```

### Service & User Permissions (Both OS)
```bash
sudo systemctl start docker
# Starts the Docker background service (daemon) immediately.

sudo systemctl enable docker
# Configures Docker to start automatically whenever the EC2 instance reboots.

sudo systemctl status docker
# Displays whether the Docker service is active/running or encountering errors.

sudo usermod -aG docker \$USER
# Adds your current Linux user (ec2-user or ubuntu) to the 'docker' group so you don't need 'sudo'.

newgrp docker
# Activates the new 'docker' group permission in your current terminal session without logging out.

docker --version
# Prints the installed Docker CLI version to confirm installation succeeded.

docker compose version
# Prints the installed Docker Compose plugin version.

docker info
# Displays system-wide Docker details (running containers, storage driver, OS, RAM, CPU).
```

---

## 2. Images (Build, Tag, Push & Remove)

```bash
docker build -t my-app:v1 .
# Reads the 'Dockerfile' in the current directory (.) and builds a reusable image tagged (-t) as 'my-app:v1'.

docker build --no-cache -t my-app:v1 .
# Rebuilds every step from scratch without reusing cached layers (useful when dependencies aren't updating).

docker images
# Lists all Docker images stored locally on your machine/EC2 instance along with their sizes.

docker tag my-app:v1 username/my-app:v1
# Creates an alias/tag for an existing image so it matches a Docker Hub or AWS ECR repository path.

docker pull nginx:alpine
# Downloads a pre-built image from Docker Hub (or another registry) onto your machine.

docker push username/my-app:v1
# Uploads your locally built image to a remote registry (Docker Hub or AWS ECR).

docker rmi my-app:v1
# Deletes a local image from disk to free up storage space.
```

---

## 3. Containers (Run, Stop, Start & Remove)

```bash
docker run -d --name my-container -p 8001:8001 -e ENV=production --restart unless-stopped my-app:v1
# Creates and starts a new container from 'my-app:v1':
#   -d                       -> Detached mode: runs in the background so your terminal stays free.
#   --name my-container      -> Assigns a friendly name instead of a random one.
#   -p 8001:8001             -> Maps Host (EC2) port 8001 (left) to Container port 8001 (right).
#   -e ENV=production        -> Injects an environment variable inside the container.
#   --restart unless-stopped -> Automatically restarts the container if it crashes or EC2 reboots.

docker run --rm -it python:3.11-slim bash
# Starts an interactive (-it) throwaway container with a bash shell and deletes it (--rm) as soon as you exit.

docker ps
# Lists all currently running containers, their mapped ports, and uptime.

docker ps -a
# Lists ALL containers—including stopped, exited, or crashed ones—along with their exit codes.

docker stop my-container
# Gracefully stops a running container (sends SIGTERM, then SIGKILL after 10 seconds).

docker start my-container
# Starts an existing stopped container back up without losing its previous state.

docker restart my-container
# Stops and immediately starts a container (useful after config changes).

docker rm my-container
# Permanently deletes a stopped container.

docker rm -f my-container
# Force-stops and deletes a currently running container in one command.
```

---

## 4. Debugging & Inspection (Essential on EC2)

```bash
docker logs -f --tail 100 my-container
# Displays the console output (stdout/stderr) of your app:
#   -f         -> Follows new log lines live in real time (press Ctrl+C to exit).
#   --tail 100 -> Shows only the most recent 100 lines instead of flooding your screen.

docker exec -it my-container bash
# Opens an interactive terminal shell INSIDE a running container so you can inspect files or test connections.

docker exec -it my-container sh
# Same as above, but uses 'sh' for lightweight images (like Alpine) that don't include 'bash'.

docker stats
# Displays a live dashboard of CPU, Memory (RAM), and Network I/O for every running container.

docker inspect my-container
# Outputs detailed JSON metadata about a container (internal IP address, mounted volumes, env vars, health).

docker port my-container
# Shows the exact port mappings between the EC2 host and the container.
```

---

## 5. Docker Networks (Container-to-Container Communication)

```bash
docker network ls
# Lists all virtual networks Docker has created (bridge, host, none, and custom networks).

docker network create app-network
# Creates an isolated bridge network where containers can find each other by container name (built-in DNS).

docker run -d --name users-service --network app-network users-app:v1
# Attaches 'users-service' to 'app-network' so other containers on the same network can call http://users-service:8001.

docker network inspect app-network
# Shows which containers are currently connected to 'app-network' and their private container IPs.

docker network prune
# Deletes all custom networks not currently used by any container.
```

---

## 6. Docker Volumes (Persistent Data Storage)

```bash
docker volume ls
# Lists all Docker-managed persistent storage volumes on the host.

docker volume create pgdata
# Creates a named volume stored safely on the host disk outside a container's lifecycle.

docker run -d --name postgres-db -v pgdata:/var/lib/postgresql/data postgres:16-alpine
# Mounts (-v) the named volume 'pgdata' into Postgres's data folder so database records survive container deletion.

docker run -d -p 8001:8001 -v \$(pwd):/app my-app:v1
# Bind-mounts your current local folder (\$(pwd)) into '/app' inside the container so live code edits reflect immediately.

docker volume prune
# Deletes all volumes not attached to a container (WARNING: permanently deletes stored data).
```

---

## 7. Docker Compose (Multi-Service Management)

```bash
docker compose up -d --build
# Builds (or rebuilds) images and starts all services defined in 'docker-compose.yml' in the background (-d).

docker compose ps
# Lists the status, health, and ports of all containers managed by the current 'docker-compose.yml'.

docker compose logs -f
# Streams combined live logs from ALL services in your Compose stack.

docker compose logs -f users-service
# Streams live logs from only one specific service ('users-service').

docker compose up -d --build users-service
# Rebuilds and restarts ONLY 'users-service' without interrupting other running services.

docker compose exec users-service bash
# Opens an interactive shell inside the 'users-service' container managed by Compose.

docker compose down
# Stops and removes all containers and networks created by 'docker compose up' (keeps named volumes intact).

docker compose down -v
# Stops and removes all containers, networks, AND named volumes (wipes database data).
```

---

## 8. Disk Cleanup (Preventing EC2 Storage Full Errors)

```bash
docker system df
# Shows a breakdown of how much EC2 disk space is used by images, containers, volumes, and build cache.

docker system prune -f
# Safely deletes stopped containers, unused networks, and dangling (untagged) images (-f skips confirmation).

docker system prune -a -f
# Aggressively deletes ALL unused images (even tagged ones not currently running) and build cache to reclaim maximum disk space.
```
