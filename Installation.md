# Install with Docker Compose

The best way to start is with [Docker Compose](https://docs.docker.com/compose/install/)

## Pull the container image

```bash
docker pull ghcr.io/dredbaron/openmtg:latest
```

For ARM64 hosts (Raspberry Pi, Apple Silicon, ARM-based VPS), use the ARM64 image:

```bash
docker pull ghcr.io/dredbaron/openmtg-arm64:latest
```

## Create your `.env` environment file

```env
POSTGRES_DB=openmtg
POSTGRES_USER=openmtg
DB_PASSWORD=your_secure_password_here
JWT_SECRET=your_long_random_secret_here
DATA_PATH=./data
CONFIG_PATH=./config
UPLOADS_PATH=./uploads
TRADES_PATH=./trades
```

## Create the `docker-compose.yml` file

```docker
services:

  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - ${DATA_PATH}:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      retries: 5

  app:
    build: .
    image: ghcr.io/dredbaron/openmtg:latest
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${DB_PASSWORD}@db/${POSTGRES_DB}
      JWT_SECRET: ${JWT_SECRET}
      CONFIG_PATH: /config
      UPLOADS_PATH: /data/uploads
      TRADES_PATH: /data/trades
      NOTEL: ${NOTEL}
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - ${CONFIG_PATH}:/config
      - ${UPLOADS_PATH}:/data/uploads
      - ${TRADES_PATH}:/data/trades
```

## Spin up the container with Docker Compose

```bash
docker compose up
```

## User Settings via Admin panel

Of note is the ability for any Admin to change the preferred currency of a user. Within the User Management page, each user will have a drop-down which contains all available currencies. Changes are saved immediately, and should not require a page refresh.
