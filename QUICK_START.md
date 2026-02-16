# 🚀 QUICK START FOR WINDOWS

## Step 1: Install Docker Desktop

1. Download Docker Desktop for Windows: https://www.docker.com/products/docker-desktop/
2. Install it and restart your computer
3. Open Docker Desktop and wait until it says "Docker Desktop is running"

## Step 2: Extract the Project

1. Extract the `devops-multi-env-project.zip` file
2. Open PowerShell or Command Prompt
3. Navigate to the project folder:
   ```
   cd path\to\devops-multi-env-project
   ```

## Step 3: Start the Development Environment

Run this command:
```
docker-compose -f docker-compose.dev.yml up -d
```

Wait 30-60 seconds for everything to start.

## Step 4: Open Your Browser

Go to: http://localhost:3000

You should see the Todo App with a GREEN "DEV" badge!

## Step 5: Test Other Environments

**Staging:**
```
docker-compose -f docker-compose.staging.yml up -d
```
Then open: http://localhost:3001 (YELLOW badge)

**Production:**
```
docker-compose -f docker-compose.prod.yml up -d
```
Then open: http://localhost:3002 (RED badge)

## Common Issues

### "Port 3000 is already in use"
Close any applications using that port, or stop dev environment:
```
docker-compose -f docker-compose.dev.yml down
```

### "Cannot connect to Docker daemon"
Make sure Docker Desktop is running (check system tray)

### Containers won't start
Try rebuilding:
```
docker-compose -f docker-compose.dev.yml up -d --build
```

## View Running Containers
```
docker ps
```

## Stop Everything
```
docker-compose -f docker-compose.dev.yml down
docker-compose -f docker-compose.staging.yml down
docker-compose -f docker-compose.prod.yml down
```

## Next Steps

Once this is working, tell me and we'll move to:
- Step 3: Setup AWS EC2
- Step 4: Install Jenkins
- Step 5: Create CI/CD Pipeline

Good luck! 🎉
