# Docker Engine and Docker Compose on Ubuntu

## Overview

Install native Docker Engine on Ubuntu for container-based software development, microservices and integration testing. Docker Desktop is not required.

## Tested environment

| Component | Version |
|---|---|
| Ubuntu | 26.04.1 LTS (resolute) |
| Architecture | amd64 |
| Docker Engine | 29.10.1 |
| Docker Compose | v5.8.1 |
| Buildx | v0.39.1 |
| Containerd | v2.4.2 |

Versions were reported by the installed command-line tools. Container tests were reported completed by the workstation owner; their raw outputs were not retained.

## 1. Check prerequisites and conflicting packages

```bash
cat /etc/os-release
dpkg --print-architecture
uname -r
free -h
df -h /
dpkg -l | grep -E 'docker|containerd|runc|podman'
```

No matching packages were found on the fresh installation. On an existing system, review conflicts and back up container data before removing packages.

## 2. Configure the official Docker APT repository

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF_REPO
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF_REPO
```

```bash
sudo apt update
apt-cache policy docker-ce
```

Confirm that the candidate comes from the official Docker repository for your Ubuntu release. Do not proceed if repository signature verification fails.

## 3. Install Docker Engine, Compose and Buildx

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

```bash
docker --version
docker compose version
docker buildx version
containerd --version
sudo systemctl status docker --no-pager
systemctl is-enabled docker
```

The Docker service was observed as active and enabled. If needed, enable and start it with `sudo systemctl enable --now docker`.

## 4. Configure access without sudo

```bash
getent group docker
sudo usermod -aG docker "$USER"
getent group docker
```

**Security:** Docker group membership grants root-equivalent privileges. Only add trusted users. This is not rootless Docker.

Normally `newgrp docker` can refresh group membership in a new shell. On this Ubuntu installation it returned `Command 'newgrp' not found`. The existing session then returned `permission denied while trying to connect to the docker API at unix:///var/run/docker.sock`.

Save your work, log out and back in, or restart Ubuntu:

```bash
sudo reboot
```

After logging in:

```bash
groups
docker ps
systemctl is-active docker
```

The user should belong to the `docker` group. Do not make the Docker socket world-writable to fix permission errors.

## 5. Test Docker Engine and networking

```bash
docker run hello-world
docker images
docker ps -a
```

Expect the Hello from Docker message and an exited container with code 0.

```bash
docker run -d --name nginx-test -p 127.0.0.1:8080:80 nginx:alpine
curl -I http://localhost:8080
docker stop nginx-test
docker rm nginx-test
```

Expect HTTP 200 OK. The port is bound to localhost for local testing.

## 6. Test Docker Compose with PostgreSQL and Redis

```bash
mkdir -p ~/development/docker-compose-test
cd ~/development/docker-compose-test
nano compose.yaml
```

```yaml
services:
  postgres:
    image: postgres:16
    container_name: postgres-test
    environment:
      POSTGRES_USER: devuser
      POSTGRES_PASSWORD: local_test_password
      POSTGRES_DB: testdb
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U devuser -d testdb"]
      interval: 10s
      timeout: 5s
      retries: 5
  redis:
    image: redis:8-alpine
    container_name: redis-test
    ports:
      - "127.0.0.1:6379:6379"
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
volumes:
  postgres-data:
  redis-data:
```

These are local test credentials, not production secrets. Ensure the host ports are available before starting.

```bash
docker compose config
docker compose up -d
docker compose ps
```

Wait until both services are healthy.

### PostgreSQL test

```bash
docker exec -it postgres-test psql -U devuser -d testdb
```

```sql
SELECT version();
CREATE TABLE IF NOT EXISTS test_users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
INSERT INTO test_users (name) VALUES ('Test User');
SELECT * FROM test_users;
```

Exit with `\q`.

### Redis test

```bash
docker exec -it redis-test redis-cli
```

```text
PING
SET username "Test User"
GET username
exit
```

Expect `PONG` and the stored value.

### Cleanup

```bash
docker compose down
```

Named volumes are preserved. Use `docker compose down -v` only when you intentionally want to permanently delete the test data.

## 7. Completion checklist

- [x] Official Docker APT repository configured
- [x] Docker Engine, Compose, Buildx and Containerd installed
- [x] Docker daemon active and enabled
- [x] Non-sudo access configured (user-confirmed)
- [x] Hello-world and Nginx tests completed (user-confirmed)
- [x] PostgreSQL and Redis Compose tests completed (user-confirmed)

## References

- [Docker Engine installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Linux post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/)
- [Docker Compose documentation](https://docs.docker.com/compose/)
