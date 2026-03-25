# World Talent Arena - Backend Deployment

## Quick Deploy on Render

### Step 1: Create Web Service
1. Go to [dashboard.render.com](https://dashboard.render.com)
2. Click "New +" → "Web Service"
3. Connect your GitHub repo with these files

### Step 2: Configure
| Setting | Value |
|---------|-------|
| Name | `world-talent-arena-api` |
| Runtime | Python 3 |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `uvicorn server:app --host 0.0.0.0 --port $PORT` |
| Health Check Path | `/api/health` |

### Step 3: Environment Variables
| Key | Value |
|-----|-------|
| `MONGO_URL` | Your MongoDB Atlas connection string |
| `DB_NAME` | `world_talent_arena` |
| `JWT_SECRET_KEY` | Click "Generate" |
| `CORS_ORIGINS` | Your frontend URL (e.g., `https://your-frontend.onrender.com`) |

### Step 4: Add Disk (for uploads)
- Name: `uploads`
- Mount Path: `/app/uploads`
- Size: 1 GB

## Preventing Server Sleep (Free Tier)

The server has **built-in keep-alive** that runs every 4 minutes to prevent sleep.

For extra reliability, set up an external ping service:

### Option 1: UptimeRobot (Free)
1. Go to [uptimerobot.com](https://uptimerobot.com) and create account
2. Add New Monitor:
   - Monitor Type: HTTP(s)
   - URL: `https://your-backend.onrender.com/api/ping`
   - Monitoring Interval: 5 minutes

### Option 2: Cron-job.org (Free)
1. Go to [cron-job.org](https://cron-job.org)
2. Create a cron job:
   - URL: `https://your-backend.onrender.com/api/ping`
   - Schedule: Every 5 minutes

## MongoDB Atlas Setup
1. Create free cluster at [cloud.mongodb.com](https://cloud.mongodb.com)
2. Create database user with read/write access
3. Whitelist all IPs: Network Access → Add `0.0.0.0/0`
4. Get connection string from Connect → Drivers

## API Endpoints for Testing
- Health: `GET /api/health`
- Ping: `GET /api/ping`
- Login: `POST /api/auth/login`

## Features
- Auto-reconnect to MongoDB on connection loss
- Keep-alive job runs every 4 minutes
- Connection pooling (50 max connections)
- Retry logic for reads/writes
