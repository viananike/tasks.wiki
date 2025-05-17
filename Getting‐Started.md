# 📦 Getting Started

Welcome to **Tasks** — a simple and powerful task tracker. This guide will help you get up and running using Docker.

---

## ⚙️ Prerequisites

Before continuing, make sure the following tools are installed on your system:

- 🐳 [Docker](https://docs.docker.com/get-docker/)
- 🧰 [Docker Compose](https://docs.docker.com/compose/install/)

> 💡 You can verify installation by running:
> ```bash
> docker --version
> docker compose version
> ```

---

## 🐘 A Note About the Database Image

The `db` service in this project uses a **custom PostgreSQL image** built and published by the project author.

```yaml
image: ghcr.io/viananike/tasks-db:latest
```

This image is based on postgres, with minor additions and preconfigured settings to support this application. 

---

## 🚀 Quick Setup Guide
Follow these steps to run the app locally or on a remote machine using Docker:

### 1. Create a `docker-compose.yml` file
```yaml
services:
  tasks:
    image: ghcr.io/viananike/tasks:latest
    ports:
      - "5000:5000"
    # env_file:
    #   - .env
    environment:
      - SECRET_KEY=dev-key
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=changeme
      - POSTGRES_DB=postgres
    depends_on:
      - db

  db:
    image: ghcr.io/viananike/tasks-db:latest
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=changeme
      - POSTGRES_DB=postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  postgres_data:
```

### 2. ⚠️ Secure Your Environment

The credentials in the compose file are for development only.  
**Override them using a `.env` file** for production or shared deployments.

- Docker Compose will automatically prioritize variables from a `.env` file.
- An example is provided as `.env.example`.

Generate a secure secret key like this:

```bash
echo "SECRET_KEY=$(openssl rand -hex 32)" >> .env
```
### 3. 🚀 Launch the App

Run the following command in the same directory as your `docker-compose.yml` file:

```bash
docker compose up -d
```
This will start both the Tasks web app and the PostgreSQL database in the background.

### 4. 🧪 Access the App

Once the containers are running, open your browser and navigate to:

```
http://<your-server-ip>:5000
```
You'll be prompted to create an admin account on first launch.