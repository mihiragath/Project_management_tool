# Docker Setup Guide

This project is fully dockerized with separate containers for frontend and backend services.

## Quick Start

### Prerequisites

- Docker
- Docker Compose

### Production Deployment

1. **Build and run the entire application:**

   ```bash
   docker-compose up -d
   ```

2. **Access the application:**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

3. **View logs:**

   ```bash
   docker-compose logs -f
   ```

4. **Stop the application:**
   ```bash
   docker-compose down
   ```

---

## Development Setup

For local development with hot reload:

1. **Use the development compose file:**

   ```bash
   docker-compose -f docker-compose.dev.yml up
   ```

2. **Access the application:**
   - Frontend: http://localhost:5173 (with Vite hot reload)
   - Backend: http://localhost:5000

3. **Any file changes will automatically trigger reload**

---

## Docker Images

### Backend (Server)

- **Image:** Node.js 18-Alpine
- **Port:** 5000
- **Entry:** `npm start`
- **Health Check:** `/api/health` endpoint

**Features:**

- Production-optimized
- Minimal Alpine image (reduced size)
- Health checks enabled
- Auto-restart on failure

### Frontend (Client)

- **Image:** Nginx Alpine (production) / Node.js 18-Alpine (development)
- **Port:** 80 (production) / 5173 (development)
- **SPA Routing:** All routes redirect to index.html
- **API Proxy:** Requests to `/api/` and `/socket.io` proxied to backend
- **Static Caching:** Long-term caching for assets
- **Gzip Compression:** Enabled for faster delivery

---

## Configuration

### Environment Variables

Copy `.env.example` to `.env` and update:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:3000
```

### Using Local MongoDB (Optional)

Uncomment the `mongodb` service in `docker-compose.yml`:

```yaml
mongodb:
  image: mongo:7.0-alpine
  # ... configuration ...
```

Update `MONGO_URI`:

```env
MONGO_URI=mongodb://admin:admin123@mongodb:27017/pmt?authSource=admin
```

---

## Common Commands

### Build Services

```bash
docker-compose build
```

### Rebuild a Specific Service

```bash
docker-compose build server
docker-compose build client
```

### Run in Background

```bash
docker-compose up -d
```

### Run in Foreground (see logs)

```bash
docker-compose up
```

### View Logs

```bash
docker-compose logs -f
docker-compose logs -f server
docker-compose logs -f client
```

### Execute Commands in Container

```bash
docker-compose exec server npm install <package>
docker-compose exec client npm install <package>
```

### Stop Services

```bash
docker-compose stop
```

### Remove Services and Volumes

```bash
docker-compose down -v
```

---

## Network

All services communicate through a custom bridge network `pmt_network`. Services can reference each other by container name:

- Server: `server:5000`
- Client: `client:80`

---

## Health Checks

Both services have health checks configured:

- **Server:** Pings `/api/health` endpoint
- **Client:** Checks root path accessibility

Check health status:

```bash
docker-compose ps
```

---

## Production Tips

1. **Use environment variables** - Never hardcode secrets
2. **Set secure JWT_SECRET** - Generate a strong random string
3. **Update MongoDB connection** - Use MongoDB Atlas or managed service
4. **Enable HTTPS** - Use Nginx SSL configuration
5. **Set NODE_ENV=production** - Optimizes performance

---

## Troubleshooting

### Port Already in Use

```bash
# Find process using port
lsof -i :5000
lsof -i :3000

# Kill process
kill -9 <PID>
```

### Container Won't Start

```bash
docker-compose logs server
docker-compose logs client
```

### Clear Everything and Restart

```bash
docker-compose down -v
docker system prune -a
docker-compose up --build
```

---

## File Structure

```
project/
├── docker-compose.yml          # Production compose
├── docker-compose.dev.yml      # Development compose
├── Dockerfile.dev             # Dev compose reference
├── .dockerignore               # Docker build exclusions
├── .env.example               # Environment template
├── DOCKER_GUIDE.md            # This file
├── server/
│   ├── Dockerfile             # Server image
│   ├── .dockerignore          # Server exclusions
│   ├── package.json
│   └── ...
└── client/
    ├── Dockerfile             # Production client
    ├── Dockerfile.dev         # Development client
    ├── .dockerignore          # Client exclusions
    ├── nginx.conf             # Nginx configuration
    ├── package.json
    └── ...
```

---

## Next Steps

1. Update `.env` with your configuration
2. Run `docker-compose up -d`
3. Access http://localhost:3000
4. Check logs with `docker-compose logs -f`
