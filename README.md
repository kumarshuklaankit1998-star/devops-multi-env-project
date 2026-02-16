# DevOps Multi-Environment Project

## 📋 Project Overview

This is a complete DevOps project demonstrating multi-environment deployment (Dev, Staging, Production) with CI/CD pipeline automation.

### **Application Stack**
- **Frontend**: React (running on Nginx)
- **Backend**: Node.js + Express API
- **Database**: PostgreSQL
- **Containerization**: Docker
- **Orchestration**: Docker Compose

### **DevOps Tools Used**
- ✅ Docker
- ✅ Docker Compose
- ⏳ Jenkins (Coming in next steps)
- ⏳ Terraform (Coming in next steps)
- ⏳ Ansible (Coming in next steps)
- ⏳ Prometheus + Grafana (Coming in next steps)
- ⏳ AWS (Coming in next steps)

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│          Development Environment            │
│  Frontend (3000) + Backend (5000) + DB      │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│          Staging Environment                │
│  Frontend (3001) + Backend (5001) + DB      │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│          Production Environment             │
│  Frontend (3002) + Backend (5002) + DB      │
└─────────────────────────────────────────────┘
```

---

## 🚀 Quick Start Guide

### **Prerequisites**
You need Docker installed on your machine:
- **Windows**: Docker Desktop for Windows
- **Mac**: Docker Desktop for Mac
- **Linux**: Docker Engine

### **Step 1: Clone or Download This Project**
```bash
# If you have the project locally, navigate to it
cd devops-multi-env-project
```

### **Step 2: Start Development Environment**
```bash
docker-compose -f docker-compose.dev.yml up -d
```

**Access the app:**
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- Health Check: http://localhost:5000/health

### **Step 3: Start Staging Environment**
```bash
docker-compose -f docker-compose.staging.yml up -d
```

**Access the app:**
- Frontend: http://localhost:3001
- Backend API: http://localhost:5001

### **Step 4: Start Production Environment**
```bash
docker-compose -f docker-compose.prod.yml up -d
```

**Access the app:**
- Frontend: http://localhost:3002
- Backend API: http://localhost:5002

---

## 🎨 Environment Identification

Each environment has a colored badge in the UI:
- 🟢 **DEV** - Green badge
- 🟡 **STAGING** - Yellow badge
- 🔴 **PROD** - Red badge

---

## 📂 Project Structure

```
devops-multi-env-project/
├── backend/
│   ├── server.js              # Main API server
│   ├── package.json           # Node.js dependencies
│   └── Dockerfile             # Backend container config
│
├── frontend/
│   ├── src/
│   │   ├── App.js            # React main component
│   │   ├── App.css           # Styling
│   │   ├── index.js          # React entry point
│   │   └── index.css         # Global styles
│   ├── public/
│   │   └── index.html        # HTML template
│   ├── package.json          # React dependencies
│   ├── Dockerfile            # Frontend container config
│   └── nginx.conf            # Nginx configuration
│
├── docker-compose.dev.yml     # Dev environment
├── docker-compose.staging.yml # Staging environment
├── docker-compose.prod.yml    # Production environment
└── README.md                  # This file
```

---

## 🔧 Useful Commands

### **Check Running Containers**
```bash
docker ps
```

### **View Logs**
```bash
# Dev environment logs
docker-compose -f docker-compose.dev.yml logs -f

# Staging logs
docker-compose -f docker-compose.staging.yml logs -f

# Production logs
docker-compose -f docker-compose.prod.yml logs -f
```

### **Stop Environments**
```bash
# Stop dev
docker-compose -f docker-compose.dev.yml down

# Stop staging
docker-compose -f docker-compose.staging.yml down

# Stop production
docker-compose -f docker-compose.prod.yml down
```

### **Rebuild After Code Changes**
```bash
docker-compose -f docker-compose.dev.yml up -d --build
```

### **Clean Up Everything**
```bash
# Stop and remove all containers, networks, volumes
docker-compose -f docker-compose.dev.yml down -v
docker-compose -f docker-compose.staging.yml down -v
docker-compose -f docker-compose.prod.yml down -v
```

---

## 🧪 Testing the Application

### **Test Backend Health**
```bash
curl http://localhost:5000/health
curl http://localhost:5001/health
curl http://localhost:5002/health
```

### **Test API Endpoints**
```bash
# Get all todos
curl http://localhost:5000/api/todos

# Create a todo
curl -X POST http://localhost:5000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn Docker"}'
```

---

## 📊 Next Steps in Your DevOps Journey

### **Phase 1: ✅ COMPLETED**
- Application with 3 services
- Dockerized everything
- Multi-environment setup with Docker Compose

### **Phase 2: Coming Next**
- [ ] Setup Jenkins on AWS EC2
- [ ] Create CI/CD pipeline
- [ ] Automated builds and deployments

### **Phase 3: After That**
- [ ] Terraform for AWS infrastructure
- [ ] Ansible for configuration management
- [ ] Prometheus + Grafana for monitoring

---

## 💡 Tips for Interviews

**When presenting this project:**

1. **Start with the architecture diagram**
2. **Demo all 3 environments running simultaneously**
3. **Show the colored badges (Dev/Staging/Prod)**
4. **Explain Docker Compose differences between environments**
5. **Walk through the deployment flow**

**Key talking points:**
- "I isolated each environment using separate Docker networks"
- "Each environment has different database credentials"
- "The frontend shows which environment you're in"
- "This demonstrates environment promotion workflow"

---

## 🐛 Troubleshooting

### **Port Already in Use**
```bash
# Windows - Find process using port 3000
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Linux/Mac
lsof -ti:3000 | xargs kill -9
```

### **Can't Connect to Database**
```bash
# Check if database container is running
docker ps | grep postgres

# Check database logs
docker logs todo-db-dev
```

### **Frontend Can't Reach Backend**
Make sure both containers are in the same Docker network. Check the docker-compose.yml file.

---

## 📝 Environment Variables

### **Dev Environment**
- Database Password: `postgres`
- Backend Port: `5000`
- Frontend Port: `3000`

### **Staging Environment**
- Database Password: `staging_password_123`
- Backend Port: `5001`
- Frontend Port: `3001`

### **Production Environment**
- Database Password: `prod_secure_password_456`
- Backend Port: `5002`
- Frontend Port: `3002`

---

## 📞 Support

If you encounter any issues:
1. Check the logs: `docker-compose -f docker-compose.dev.yml logs`
2. Verify all containers are running: `docker ps`
3. Try rebuilding: `docker-compose -f docker-compose.dev.yml up -d --build`

---

## 🎯 Project Goals Achieved

✅ Multi-tier application architecture  
✅ Containerization with Docker  
✅ Environment separation (Dev/Staging/Prod)  
✅ Different configurations per environment  
✅ Health checks and monitoring endpoints  
✅ RESTful API design  
✅ Modern UI with React  

**Next**: Jenkins pipeline automation!
