# IdleMine Backend — Setup Guide

## OPTION A: Docker (Recommended — easiest, one command)

### Step 1 — Install Docker Desktop
Download from https://docker.com/products/docker-desktop
→ Install → Restart PC → Open Docker Desktop and wait for it to start

### Step 2 — Install Node.js
https://nodejs.org → LTS → install

### Step 3 — Create .env file
Inside your idlemine_backend folder, create a file called `.env`
Copy this content into it:

```
NODE_ENV=development
PORT=3000

# Database
DATABASE_URL=postgresql://idlemine:idlemine123@localhost:5432/idlemine_db

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=idlemine-super-secret-jwt-key-change-in-production

# Solana
SOLANA_RPC_URL=https://api.devnet.solana.com
IDLE_MINT=BjcRmwm8e25RgjkyaFE56fc7bxRgGPw96JUkXRJFEroT

# Program IDs (update after anchor deploy)
GAME_PROGRAM_ID=GAME1111111111111111111111111111111111111111
V1_PROGRAM_ID=PVP11111111111111111111111111111111111111111
RAFFLE_PROGRAM_ID=RAFL1111111111111111111111111111111111111111

# Wallet Addresses
REVENUE_WALLET_ADDRESS=7MZeZHtJhRFgghV3x6csN2HV95rxix4cwVQjdabHn62j
FREE_REWARD_WALLET_ADDRESS=BD8R4gxQyAB3u3YNp1BHib65isUYVcpkmH4uscUqUweq
GAME_AUTHORITY_ADDRESS=9MPCzecxc2SBQ2EJjf5xP1kcZ6nw2v6ePmU4ssfn48Ez

# Wallet Keypairs (from WALLETS_SECURE.json — paste the JSON arrays here)
GAME_AUTHORITY_KEYPAIR=[]
REVENUE_WALLET_KEYPAIR=[]
FREE_REWARD_WALLET_KEYPAIR=[]

# AdMob
ADMOB_SSV_SECRET=test-secret

# Game Config
BOT_WIN_RATE_PERCENT=60
LEADERBOARD_PAYOUT_ENABLED=true
```

### Step 4 — Start PostgreSQL + Redis with Docker
Open cmd in your idlemine_backend folder and run:

```
docker run -d --name idlemine_postgres -e POSTGRES_DB=idlemine_db -e POSTGRES_USER=idlemine -e POSTGRES_PASSWORD=idlemine123 -p 5432:5432 postgres:16-alpine

docker run -d --name idlemine_redis -p 6379:6379 redis:7-alpine
```

### Step 5 — Install packages
```
npm install
```

### Step 6 — Run database schema
```
docker exec -i idlemine_postgres psql -U idlemine -d idlemine_db < src/db/schema.sql
```

### Step 7 — Start the server
```
npm run dev
```

You should see:
  ✓ Server running on port 3000
  ✓ Database connected
  ✓ Redis connected

### Step 8 — Test it works
Open browser and go to:
  http://localhost:3000/api/v1/health

Should return: {"status":"ok"}

---

## OPTION B: Cloud VPS (for production / testing on real phone)

Use Railway.app (free tier available):
1. Go to railway.app → New Project
2. Add PostgreSQL service → Add Redis service
3. Deploy backend from GitHub repo
4. Set all .env variables in Railway dashboard
5. Railway gives you a public URL like https://idlemine.railway.app

Then update EXPO_PUBLIC_API_URL in your app to that URL and rebuild APK.

---

## Connecting the APK to the backend

Once backend is running, update src/services/api.ts in the app:
Change: const API_BASE = 'https://api.idlemine.stringmetaverse.com/api/v1'
To:     const API_BASE = 'http://YOUR_SERVER_IP:3000/api/v1'

For local testing on phone: use your PC's local IP (e.g. http://192.168.1.5:3000/api/v1)
Find your IP: open cmd → type ipconfig → look for IPv4 Address
