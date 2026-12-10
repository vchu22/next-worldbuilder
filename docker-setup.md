# Docker Setup for Next WorldBuilder

This repository includes Docker configuration files to run the application easily in a containerized environment.

## Files Included

- **Dockerfile** - Multi-stage build for the Next.js application
- **docker-compose.yml** - Orchestrates the app and PostgreSQL database
- **.dockerignore** - Excludes unnecessary files from the Docker image

## Prerequisites

- [Docker](https://docs.docker.com/get-started/what-is-docker/) (v20+)
- [Docker Compose](https://docs.docker.com/compose/) (v2.10+)
- Node.js 20+ (for development)

## Getting Started

### Build and Run the Application

```bash
# Build and start all services (app + database)
docker compose up --build -d

# View logs
docker compose logs -f web

# Stop the application
docker compose down
```

### Environment Variables

Copy the example environment file and fill in your actual values:

```bash
cp .env.example .env
```

Required variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://postgres:password@db:5432/worldbuilder?schema=public` |
| `BETTER_AUTH_SECRET` | Better Auth secret key | Generate from [Better Auth docs](https://www.better-auth.com/docs/installation#set-environment-variables) |

Optional OAuth provider keys (Google, Discord, Twitch, GitHub):

| Variable | Description | Example |
|----------|-------------|---------|
| `GOOGLE_CLIENT_ID` | Google OAuth client ID | From [Google Cloud Console](https://console.cloud.google.com/) |
| `GOOGLE_CLIENT_SECRET` | Google OAuth secret | From [Google Cloud Console](https://console.cloud.google.com/) |
| `DISCORD_CLIENT_ID` | Discord OAuth client ID | From [Discord Developer Portal](https://discord.com/developers/applications) |
| `DISCORD_CLIENT_SECRET` | Discord OAuth secret | From [Discord Developer Portal](https://discord.com/developers/applications) |

### Database Migrations

The database schema is defined in `prisma/schema.prisma`. To run custom migrations:

```bash
# Generate migration SQL
npx prisma migrate generate

# Apply migration locally with Docker Compose
docker compose up --build -d db
docker exec web npx prisma db push
```

### Development Workflow

1. **Start the stack:** `docker compose up --build`
2. **Open the app:** [http://localhost:3000](http://localhost:3000)
3. **Access database directly:** [http://localhost:5432](http://localhost:5432) (pgAdmin or DBeaver)

### Cleaning Up

```bash
# Stop and remove containers
docker compose down

# Remove volumes (will delete all database data)
docker compose down -v
```

## Architecture

```
┌─────────────┐     ┌──────────────┐
│   Next.js   │────▶│  PostgreSQL   │
│   App       │◀────│  (Port 5432)  │
│   (Port 3000)│     └──────────────┘
└─────────────┘
```

- **App container**: Runs the compiled Next.js application on port 3000
- **DB container**: PostgreSQL database with automatic volume persistence
- **Migrations**: Applied via Docker Compose volumes and Prisma CLI

## Production Deployment Notes

For production deployment, you'll need to:

1. Set all environment variables properly (including OAuth keys)
2. Consider using a reverse proxy (Nginx/Cloudflare) for HTTPS
3. Use a managed PostgreSQL service (e.g., Supabase, Neon, AWS RDS)
4. Enable HTTPS and configure CORS appropriately
5. Implement proper secret management
