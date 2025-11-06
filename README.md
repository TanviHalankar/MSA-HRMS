# HR Management System (Microservices)

A comprehensive HRMS built with Spring Boot Microservices architecture, featuring a modern React frontend. The system manages Users, Employees, Payroll, and Attendance with centralized configuration, service discovery, API Gateway, and a beautiful Material-UI frontend.

## 🏗️ Architecture

### Technology Stack
- **Backend:** Spring Boot 3, Spring Cloud 2023.x, MySQL, JPA, Spring Cloud Gateway
- **Frontend:** React 18, Material-UI (MUI), Axios, React Router
- **Infrastructure:** Docker, Docker Compose, Eureka Service Discovery, Spring Cloud Config

### Microservices

1. **Config Server** (`config-server`)
   - Port: `8888`
   - Purpose: Centralized externalized configuration for all services

2. **Service Registry** (`eureka-server`)
   - Port: `8761`
   - Purpose: Service discovery for all microservices
   - UI: `http://localhost:8761`

3. **API Gateway** (`api-gateway`)
   - Port: `8080`
   - Purpose: Single entry point with CORS handling; routes to services via Eureka
   - Routes:
     - `/users/**` → `lb://user-service`
     - `/employees/**` → `lb://employee-service`
     - `/payroll/**` → `lb://payroll-service`
     - `/attendance/**` → `lb://attendance-service`

4. **Domain Services**
   - `user-service` (Port `8101`): Manage users
   - `employee-service` (Port `8102`): Manage employees
   - `payroll-service` (Port `8103`): Manage payroll records
   - `attendance-service` (Port `8104`): Manage attendance records

5. **Databases (MySQL)**
   - Each service has its own database: `userdb`, `employeedb`, `payrolldb`, `attendancedb`
   - JPA: `ddl-auto=update` (auto-manages schema on startup)

6. **Frontend**
   - Port: `3000` (or `3001`)
   - React SPA with Material-UI components
   - Pages: Dashboard, Employees, Attendance, Payroll

---

## 🚀 Quick Start Guide

### Prerequisites
- **Docker** and **Docker Compose** installed
- **Node.js** (v16 or higher) and **npm** installed
- **Git** installed

---

## 📋 Running the Project

### Option 1: Using Docker Compose (Recommended)

#### Step 1: Start Backend Services
```bash
# Clone the repository (if not already done)
git clone https://github.com/TanviHalankar/HR-Management-System.git
cd HR-Management-System

# Build and start all backend services and databases
docker-compose up -d --build

# Check if all containers are running
docker-compose ps
```

**Wait 1-2 minutes** for all services to start up completely.

#### Step 2: Verify Backend Services
1. **Eureka Dashboard:** Open `http://localhost:8761` in your browser
   - You should see all services registered (user-service, employee-service, payroll-service, attendance-service, api-gateway)

2. **API Gateway:** Test the gateway at `http://localhost:8080`
   - Example: `http://localhost:8080/employees` (should return empty array `[]` or employee data)

#### Step 3: Start Frontend
```bash
# Navigate to frontend directory
cd frontend

# Install dependencies (first time only)
npm install

# Start the React development server
npm start
```

The frontend will open automatically at `http://localhost:3000` (or `http://localhost:3001` if 3000 is in use).

---

### Option 2: Manual Setup (Without Docker)

#### Step 1: Start MySQL Databases
Start 4 MySQL instances on different ports:
- `userdb`: Port `3310`
- `employeedb`: Port `3307`
- `payrolldb`: Port `3308`
- `attendancedb`: Port `3309`

#### Step 2: Start Backend Services (in order)
```bash
# 1. Start Config Server
cd config-server
mvn spring-boot:run

# 2. Start Eureka Server (in new terminal)
cd eureka-server
mvn spring-boot:run

# 3. Start Domain Services (in separate terminals)
cd user-service
mvn spring-boot:run

cd employee-service
mvn spring-boot:run

cd payroll-service
mvn spring-boot:run

cd attendance-service
mvn spring-boot:run

# 4. Start API Gateway (in new terminal)
cd api-gateway
mvn spring-boot:run
```

#### Step 3: Start Frontend
```bash
cd frontend
npm install
npm start
```

---

## 🎯 Using the Application

### Frontend Features

1. **Dashboard** (`http://localhost:3000/`)
   - Overview of total employees, attendance records, payroll records, and total salary paid
   - Real-time statistics with auto-refresh

2. **Employees** (`http://localhost:3000/employees`)
   - View all employees in a table
   - Add, Edit, Delete employees
   - Beautiful card-based UI

3. **Attendance** (`http://localhost:3000/attendance`)
   - Mark attendance for employees with Present/Absent buttons
   - Select time slots (Full Day, Morning, Afternoon, Half Day, Custom)
   - View attendance records by date

4. **Payroll** (`http://localhost:3000/payroll`)
   - Manage payroll for each employee
   - Set basic pay, bonuses, and deductions
   - Automatic net salary calculation
   - Use employee's current salary as starting point

---

## ☸️ Kubernetes Deployment

### Prerequisites
- **Minikube** installed and running
- **kubectl** configured
- **Docker** installed

### Quick Start with Kubernetes

#### Step 1: Start Minikube
```powershell
# Start minikube with sufficient resources
minikube start --memory=3000 --cpus=2

# Configure Docker to use minikube's Docker daemon
minikube docker-env | Invoke-Expression
```

#### Step 2: Build Docker Images
```powershell
# Build all service images
cd config-server; docker build -t config-server:latest .
cd ../eureka-server; docker build -t eureka-server:latest .
cd ../api-gateway; docker build -t api-gateway:latest .
cd ../user-service; docker build -t user-service:latest .
cd ../employee-service; docker build -t employee-service:latest .
cd ../payroll-service; docker build -t payroll-service:latest .
cd ../attendance-service; docker build -t attendance-service:latest .
cd ..
```

#### Step 3: Deploy to Kubernetes
```powershell
# Deploy all services
kubectl apply -f k8s/

# Check deployment status
kubectl get pods
kubectl get services
```

**Wait 2-3 minutes** for all pods to be ready.

#### Step 4: Access Services

**Get Minikube IP:**
```powershell
minikube ip
# Example output: 192.168.49.2
```

**Access URLs:**

**Via Port Forward (Recommended for Windows):**
```powershell
# Eureka Dashboard
kubectl port-forward service/eureka-server 8761:8761
# Then open: http://localhost:8761

# API Gateway
kubectl port-forward service/api-gateway 8080:8080
# Then open: http://localhost:8080
# Health: http://localhost:8080/actuator/health
```

**Via NodePort (If networking allows):**
```
Eureka Dashboard: http://192.168.49.2:30761
API Gateway: http://192.168.49.2:30080
API Gateway Health: http://192.168.49.2:30080/actuator/health
```

### Kubernetes Test URLs

**Service Discovery:**
- Eureka Dashboard: `http://localhost:8761` (port-forward) or `http://<minikube-ip>:30761` (NodePort)

**API Gateway:**
- Base URL: `http://localhost:8080` (port-forward) or `http://<minikube-ip>:30080` (NodePort)
- Health Check: `http://localhost:8080/actuator/health` (port-forward) or `http://<minikube-ip>:30080/actuator/health` (NodePort)

### Practical Demonstration Commands

**Step 1: Check Cluster Status**
```powershell
# Check Minikube status
minikube status

# Check Kubernetes nodes
kubectl get nodes

# Check all pods
kubectl get pods

# Check all services
kubectl get services
```

**Step 2: Get Minikube IP**
```powershell
minikube ip
# Example output: 192.168.49.2
```

**Step 3: Test Eureka Dashboard (Port Forward)**
```powershell
# Terminal 1: Forward Eureka port
kubectl port-forward service/eureka-server 8761:8761

# Then open in browser: http://localhost:8761
# Or test with:
Invoke-WebRequest -Uri "http://localhost:8761" -UseBasicParsing
```

**Step 4: Test API Gateway (Port Forward)**
```powershell
# Terminal 2: Forward API Gateway port
kubectl port-forward service/api-gateway 8080:8080

# Test health endpoint
Invoke-WebRequest -Uri "http://localhost:8080/actuator/health" -UseBasicParsing

# Expected response: {"status":"UP","groups":["liveness","readiness"]}
```

**Step 5: Test Microservices Through API Gateway**
```powershell
# Test Employee Service
Invoke-WebRequest -Uri "http://localhost:8080/employees" -UseBasicParsing

# Test Attendance Service
Invoke-WebRequest -Uri "http://localhost:8080/attendance" -UseBasicParsing

# Test Payroll Service
Invoke-WebRequest -Uri "http://localhost:8080/payroll" -UseBasicParsing

# Test User Service
Invoke-WebRequest -Uri "http://localhost:8080/users" -UseBasicParsing
```

**Step 6: Create Employee via API Gateway**
```powershell
$body = @{
    name = "John Doe"
    designation = "Software Engineer"
    department = "IT"
    salary = 75000
} | ConvertTo-Json

Invoke-WebRequest -Uri "http://localhost:8080/employees" -Method POST -Body $body -ContentType "application/json" -UseBasicParsing

# Verify creation
Invoke-WebRequest -Uri "http://localhost:8080/employees" -UseBasicParsing
```

**Step 7: View Pod Details**
```powershell
# Show pods with details
kubectl get pods -o wide

# Show specific pod details
kubectl describe pod <pod-name>

# View pod logs
kubectl logs <pod-name>

# View logs for all pods of a service
kubectl logs -l app=api-gateway
```

**Step 8: Check Service Endpoints**
```powershell
# Check service endpoints
kubectl get endpoints api-gateway
kubectl get endpoints eureka-server

# Describe service
kubectl describe service api-gateway
```

**Step 9: Verify Database Pods**
```powershell
# Show database pods
kubectl get pods | Select-String "db"

# Check all running databases
kubectl get pods -l app=userdb
kubectl get pods -l app=employeedb
kubectl get pods -l app=payrolldb
kubectl get pods -l app=attendancedb
```

### Useful Kubernetes Commands

```powershell
# Check pod status
kubectl get pods

# Check services
kubectl get services

# View logs
kubectl logs <pod-name>

# Get pod details
kubectl describe pod <pod-name>

# Port forward
kubectl port-forward service/api-gateway 8080:8080
kubectl port-forward service/eureka-server 8761:8761

# Delete deployment
kubectl delete -f k8s/
```

---

## 🔌 API Endpoints

All endpoints can be accessed via:
- **Direct Service:** `http://localhost:8XXX/service-path`
- **API Gateway:** `http://localhost:8080/service-path` (Recommended)

### User Service (`/users`)
- `GET /users` - List all users
- `GET /users/{id}` - Get user by ID
- `POST /users` - Create user
- `PUT /users/{id}` - Update user
- `DELETE /users/{id}` - Delete user

**Example POST:**
```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "role": "ADMIN",
  "password": "secret"
}
```

### Employee Service (`/employees`)
- `GET /employees` - List all employees
- `GET /employees/{id}` - Get employee by ID
- `POST /employees` - Create employee
- `PUT /employees/{id}` - Update employee
- `DELETE /employees/{id}` - Delete employee

**Example POST:**
```json
{
  "name": "John Doe",
  "designation": "Software Engineer",
  "department": "IT",
  "salary": 75000
}
```

### Payroll Service (`/payroll`)
- `GET /payroll` - List all payroll records
- `GET /payroll/{id}` - Get payroll by ID
- `POST /payroll` - Create payroll record
- `PUT /payroll/{id}` - Update payroll record
- `DELETE /payroll/{id}` - Delete payroll record

**Example POST:**
```json
{
  "employeeId": 1,
  "basicPay": 60000,
  "bonus": 5000,
  "deductions": 2000,
  "netSalary": 63000
}
```

### Attendance Service (`/attendance`)
- `GET /attendance` - List all attendance records
- `GET /attendance/{id}` - Get attendance by ID
- `POST /attendance` - Create attendance record
- `PUT /attendance/{id}` - Update attendance record
- `DELETE /attendance/{id}` - Delete attendance record

**Example POST:**
```json
{
  "employeeId": 1,
  "date": "2024-10-01",
  "checkInTime": "09:00",
  "checkOutTime": "17:00"
}
```

---

## 🐳 Docker Commands

### Useful Commands

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# Rebuild and start (after code changes)
docker-compose up -d --build

# View logs
docker-compose logs -f [service-name]

# View logs for specific service
docker-compose logs -f api-gateway
docker-compose logs -f employee-service

# Stop specific service
docker-compose stop api-gateway

# Remove all containers and volumes
docker-compose down -v
```

---

## 🔧 Configuration

### CORS Configuration
CORS is handled centrally by the API Gateway. The frontend (running on `localhost:3000` or `localhost:3001`) is automatically whitelisted.

### Database Configuration
All services connect to MySQL databases with:
- Username: `root`
- Password: `root`
- Auto-create schema: Enabled (`ddl-auto=update`)

### Port Configuration
- **Backend Services:**
  - Config Server: `8888`
  - Eureka Server: `8761`
  - API Gateway: `8080`
  - User Service: `8101`
  - Employee Service: `8102`
  - Payroll Service: `8103`
  - Attendance Service: `8104`
- **Databases:**
  - User DB: `3310`
  - Employee DB: `3307`
  - Payroll DB: `3308`
  - Attendance DB: `3309`
- **Frontend:**
  - React App: `3000` (or `3001`)

---

## 🐛 Troubleshooting

### Common Issues

1. **Services not starting in Docker**
   ```bash
   # Check logs
   docker-compose logs -f [service-name]
   
   # Rebuild without cache
   docker-compose build --no-cache
   docker-compose up -d
   ```

2. **CORS Errors**
   - Ensure API Gateway is running on port `8080`
   - Check that frontend is accessing `http://localhost:8080` (not direct service ports)
   - Verify `CorsConfig.java` in `api-gateway` is configured correctly

3. **Database Connection Issues**
   - Ensure MySQL containers are running: `docker-compose ps`
   - Wait 30-60 seconds after starting Docker containers for databases to initialize

4. **Eureka Services Not Showing**
   - Wait 1-2 minutes after starting services
   - Check Eureka dashboard: `http://localhost:8761`
   - Verify services are using correct Eureka URL: `http://eureka-server:8761/eureka/`

5. **Frontend Not Connecting**
   - Verify API Gateway is running: `http://localhost:8080/employees`
   - Check browser console for errors
   - Ensure `axiosConfig.js` has correct base URL: `http://localhost:8080`

---

## 📁 Project Structure

```
HR-Management-System/
├── api-gateway/          # Spring Cloud Gateway
├── config-server/        # Spring Cloud Config Server
├── eureka-server/        # Eureka Service Discovery
├── user-service/         # User Management Service
├── employee-service/     # Employee Management Service
├── payroll-service/      # Payroll Management Service
├── attendance-service/   # Attendance Management Service
├── frontend/             # React Frontend Application
├── docker-compose.yml    # Docker Compose configuration
└── README.md            # This file
```

---

## ☁️ AWS Free Tier Deployment Guide

This guide will help you deploy the HR Management System on AWS using Free Tier services. We'll use **EC2** (for backend services), **RDS** (for databases), and **S3** (for frontend hosting).

### Prerequisites

1. **AWS Account** - Sign up at [aws.amazon.com](https://aws.amazon.com)
2. **AWS Free Tier Eligibility** - New accounts get 12 months of free tier
3. **SSH Client** - For Windows: Git Bash, PuTTY, or WSL
4. **Basic AWS Knowledge** - Familiarity with AWS Console

---

### Step 1: Create EC2 Instance (Free Tier)

#### 1.1 Launch EC2 Instance

1. **Go to EC2 Console**
   - AWS Console → Search "EC2" → Click "EC2"
   - Click "Launch Instance"

2. **Configure Instance**
   - **Name:** `hrms-backend`
   - **AMI:** Amazon Linux 2023 AMI (Free Tier eligible) or Amazon Linux 2 AMI
   - **Instance Type:** 
     - **Free Tier:** `t3.small` (2 vCPU, 2 GB RAM) - Free Tier eligible (750 hours/month free)
     - **Alternative:** `t2.micro` (1 vCPU, 1 GB RAM) - If available in your region
   - **Key Pair:**
     - Click "Create new key pair"
     - Name: `hrms-key`
     - Key pair type: `RSA`
     - File format: `.pem`
     - Click "Create key pair"
     - **Download the `.pem` file** (save it securely!)

3. **Network Settings**
   - **Auto-assign Public IP:** Enable
   - **Security Group:** Create new security group
   - **Name:** `hrms-backend-sg`
   - **Description:** `Security group for HRMS backend services`
   - **Inbound Rules:** (Add these rules)
     ```
     Type: SSH, Port: 22, Source: My IP (or 0.0.0.0/0 for testing)
     Type: Custom TCP, Port: 8080, Source: 0.0.0.0/0 (API Gateway)
     Type: Custom TCP, Port: 8761, Source: 0.0.0.0/0 (Eureka)
     Type: Custom TCP, Port: 8101, Source: 0.0.0.0/0 (User Service)
     Type: Custom TCP, Port: 8102, Source: 0.0.0.0/0 (Employee Service)
     Type: Custom TCP, Port: 8103, Source: 0.0.0.0/0 (Payroll Service)
     Type: Custom TCP, Port: 8104, Source: 0.0.0.0/0 (Attendance Service)
     Type: Custom TCP, Port: 8888, Source: 0.0.0.0/0 (Config Server)
     ```

4. **Storage**
   - **Size:** 20 GB (Free Tier: 30 GB free)
   - **Volume Type:** gp3 (Free Tier eligible)

5. **Launch Instance**
   - Click "Launch Instance"
   - Wait 1-2 minutes for instance to be "Running"

6. **Get Public IP**
   - Note the **Public IPv4 address** (e.g., `54.123.45.67`)
   - Save this for later

---

### Step 2: Create RDS Database (Free Tier)

#### 2.1 Create RDS MySQL Instance

**Step 1: Navigate to RDS Console**
1. Go to AWS Console → Search "RDS" in the search bar
2. Click on "RDS" service
3. Click the orange "Create database" button (top right)

**Step 2: Choose Database Creation Method**
- Select "Standard create" (default option)
- This gives you full control over all settings

**Step 3: Engine Options**
1. **Engine type:** Select "MySQL"
2. **Edition:** Select "MySQL Community" (Free Tier eligible)
3. **Version:** Select "MySQL 8.0.35" or latest available version
4. **Template:** Select "Free tier" (this automatically selects Free Tier eligible options)

**Step 4: Settings Section**
1. **DB instance identifier:** Type `hrms-database`
2. **Master username:** Type `admin`
3. **Master password:** 
   - Click "Auto generate a password" OR enter your own strong password
   - **If you enter your own:** Make sure it's at least 8 characters with letters, numbers, and special characters
   - **IMPORTANT:** Save this password! You'll need it later
   - **If auto-generated:** Click "View credential details" to see the password (save it immediately)
4. **Confirm password:** Re-enter the same password

**Step 5: Instance Configuration**
1. **DB instance class:** 
   - Click "Burstable classes (includes t classes)"
   - Select `db.t3.micro` (Free Tier eligible)
   - This gives you 1 vCPU and 1 GB RAM

**Step 6: Storage Section**
1. **Storage type:** Select "General Purpose SSD (gp3)"
2. **Allocated storage:** 
   - Enter `20` (minimum for Free Tier)
   - Free Tier includes 20 GB free
3. **Storage autoscaling:** 
   - **Uncheck** "Enable storage autoscaling" (to save costs)
   - This prevents automatic scaling beyond Free Tier

**Step 7: Connectivity Section**
1. **Virtual private cloud (VPC):** 
   - Select "Default VPC" (or same VPC as your EC2 instance)
   - If you created EC2 in a specific VPC, select that same VPC
2. **Subnet group:** 
   - Select "default" (or create new if needed)
3. **Public access:** 
   - Select **"Yes"** (Enable public access)
   - This allows connection from your local machine and EC2
4. **VPC security group:** 
   - Select "Create new"
   - **Security group name:** Type `rds-security-group`
   - **Description:** Type `Security group for RDS MySQL database`
5. **Availability Zone:** 
   - Select "No preference" (default)
6. **Database port:** 
   - Keep default `3306` (MySQL default port)

**Step 8: Database Authentication**
- Select "Password authentication" (default)

**Step 9: Additional Configuration Section**
1. **Initial database name:** 
   - Type `userdb`
   - We'll create other databases (employeedb, payrolldb, attendancedb) later manually
2. **DB parameter group:** Leave default
3. **Option group:** Leave default
4. **Backup section:**
   - **Automated backups:** **Uncheck** "Enable automated backups" (to save costs on Free Tier)
   - **Backup retention period:** (will be disabled)
5. **Encryption section:**
   - **Enable encryption:** Leave unchecked (Free Tier)
6. **Monitoring section:**
   - **Enable Enhanced monitoring:** **Uncheck** (to save costs)
7. **Log exports:** Leave all unchecked
8. **Maintenance section:**
   - **Enable auto minor version upgrade:** Leave checked (optional)
   - **Maintenance window:** Leave default

**Step 10: Create Database**
1. Scroll down to the bottom
2. Click the orange "Create database" button
3. Wait for the database to be created (5-10 minutes)
4. You'll see status: "Creating" → "Available"

**Step 11: Note Important Details**
Once the database is "Available":
1. Click on the database name `hrms-database`
2. Go to "Connectivity & security" tab
3. **Note these important details:**
   - **Endpoint:** Copy this (e.g., `hrms-database.abc123.us-east-1.rds.amazonaws.com`)
   - **Port:** `3306`
   - **Master username:** `admin`
   - **Master password:** (the one you saved earlier)
4. **Save these details** - you'll need them for connecting from EC2

#### 2.2 Configure RDS Security Group

1. **Open Security Group**
   - RDS Console → Databases → Click your database
   - Click "Connectivity & security" tab
   - Click on the security group link

2. **Edit Inbound Rules**
   - Click "Edit inbound rules"
   - Click "Add rule"
   - **Type:** MySQL/Aurora
   - **Port:** 3306
   - **Source:** Select the EC2 security group (`hrms-backend-sg`)
   - Click "Save rules"

#### 2.3 Create Additional Databases

**When to create:** After configuring RDS security group (Step 2.2) and connecting to EC2 (Step 3).

**Where to create:** From your EC2 instance via SSH (Step 4.3).

Since we need 4 databases (userdb, employeedb, payrolldb, attendancedb), we'll use **one RDS instance with multiple databases** (recommended for Free Tier).

**Steps:**
1. Complete Step 2.2 (Configure RDS Security Group) first
2. Complete Step 3 (Connect to EC2 and Setup)
3. Complete Step 4.1 (Clone Repository on EC2)
4. Then go to **Step 4.3** to connect to RDS and create the databases

**Note:** The `userdb` database is already created during RDS setup (Step 2.1, Step 9). We need to create the other 3 databases manually.

**See Step 4.3 below for detailed instructions on how to connect and create databases.**

---

### Step 3: Connect to EC2 and Setup

#### 3.1 Connect via SSH

**On Windows (PowerShell):**
```powershell
# Navigate to where you saved the .pem file
cd C:\Users\YourName\Downloads

# Set correct permissions (if using Git Bash or WSL)
# chmod 400 hrms-key.pem

# Connect via SSH
# For Amazon Linux 2023 or Amazon Linux 2:
ssh -i hrms-key.pem ec2-user@YOUR_EC2_PUBLIC_IP
```

**Replace `YOUR_EC2_PUBLIC_IP` with your actual EC2 IP address**

**Note:** Amazon Linux uses `ec2-user` as the default user (not `ubuntu`)

#### 3.2 Install Docker and Docker Compose

Once connected to EC2, run:

**For Amazon Linux 2023:**
```bash
# Update system
sudo dnf update -y

# Install Docker
sudo dnf install docker -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ec2-user

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Log out and log back in for docker group to take effect
exit
```

**For Amazon Linux 2:**
```bash
# Update system
sudo yum update -y

# Install Docker
sudo yum install docker -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ec2-user

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Log out and log back in for docker group to take effect
exit
```

**Reconnect to EC2:**
```bash
ssh -i hrms-key.pem ec2-user@YOUR_EC2_PUBLIC_IP
```

**Verify Installation:**
```bash
docker --version
docker-compose --version
```

---

### Step 4: Upload Project to EC2

#### 4.1 Clone Repository on EC2

```bash
# Install Git (Amazon Linux 2023)
sudo dnf install git -y

# OR for Amazon Linux 2:
# sudo yum install git -y

# Clone repository
cd ~
git clone https://github.com/TanviHalankar/HR-Management-System.git
cd HR-Management-System
```

#### 4.2 Create AWS docker-compose File

Create a new file for AWS deployment:

```bash
nano docker-compose-aws.yml
```

**Paste this content (replace with your RDS endpoint and password):**

```yaml
services:
  # Config Server
  config-server:
    build: ./config-server
    container_name: config-server
    ports:
      - "8888:8888"
    networks:
      - hrms-network
    restart: unless-stopped

  # Eureka Server
  eureka-server:
    build: ./eureka-server
    container_name: eureka-server
    ports:
      - "8761:8761"
    networks:
      - hrms-network
    depends_on:
      - config-server
    environment:
      - SPRING_CLOUD_CONFIG_URI=http://config-server:8888
    restart: unless-stopped

  # User Service
  user-service:
    build: ./user-service
    container_name: user-service
    ports:
      - "8101:8101"
    networks:
      - hrms-network
    depends_on:
      - eureka-server
    environment:
      - SPRING_DATASOURCE_URL=jdbc:mysql://YOUR_RDS_ENDPOINT:3306/userdb?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true
      - SPRING_DATASOURCE_USERNAME=admin
      - SPRING_DATASOURCE_PASSWORD=YOUR_RDS_PASSWORD
      - EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/
      - SPRING_CLOUD_CONFIG_URI=http://config-server:8888
    restart: unless-stopped

  # Employee Service
  employee-service:
    build: ./employee-service
    container_name: employee-service
    ports:
      - "8102:8102"
    networks:
      - hrms-network
    depends_on:
      - eureka-server
    environment:
      - SPRING_DATASOURCE_URL=jdbc:mysql://YOUR_RDS_ENDPOINT:3306/employeedb?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true
      - SPRING_DATASOURCE_USERNAME=admin
      - SPRING_DATASOURCE_PASSWORD=YOUR_RDS_PASSWORD
      - EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/
      - SPRING_CLOUD_CONFIG_URI=http://config-server:8888
    restart: unless-stopped

  # Payroll Service
  payroll-service:
    build: ./payroll-service
    container_name: payroll-service
    ports:
      - "8103:8103"
    networks:
      - hrms-network
    depends_on:
      - eureka-server
    environment:
      - SPRING_DATASOURCE_URL=jdbc:mysql://YOUR_RDS_ENDPOINT:3306/payrolldb?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true
      - SPRING_DATASOURCE_USERNAME=admin
      - SPRING_DATASOURCE_PASSWORD=YOUR_RDS_PASSWORD
      - EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/
      - SPRING_CLOUD_CONFIG_URI=http://config-server:8888
    restart: unless-stopped

  # Attendance Service
  attendance-service:
    build: ./attendance-service
    container_name: attendance-service
    ports:
      - "8104:8104"
    networks:
      - hrms-network
    depends_on:
      - eureka-server
    environment:
      - SPRING_DATASOURCE_URL=jdbc:mysql://YOUR_RDS_ENDPOINT:3306/attendancedb?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true
      - SPRING_DATASOURCE_USERNAME=admin
      - SPRING_DATASOURCE_PASSWORD=YOUR_RDS_PASSWORD
      - EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/
      - SPRING_CLOUD_CONFIG_URI=http://config-server:8888
    restart: unless-stopped

  # API Gateway
  api-gateway:
    build: ./api-gateway
    container_name: api-gateway
    ports:
      - "8080:8080"
    networks:
      - hrms-network
    depends_on:
      - eureka-server
    environment:
      - EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/
      - SPRING_CLOUD_CONFIG_URI=http://config-server:8888
    restart: unless-stopped

networks:
  hrms-network:
    driver: bridge
```

**Save and exit:**
- Press `Ctrl + X`
- Press `Y` to confirm
- Press `Enter`

**Edit the file:**
```bash
# Replace placeholders
nano docker-compose-aws.yml
# Replace YOUR_RDS_ENDPOINT with your RDS endpoint
# Replace YOUR_RDS_PASSWORD with your RDS password
```

#### 4.3 Create Databases on RDS

```bash
# Install MySQL client (Amazon Linux 2023)
sudo dnf install mysql -y

# OR for Amazon Linux 2:
# sudo yum install mysql -y

# Connect to RDS (replace with your endpoint and password)
mysql -h YOUR_RDS_ENDPOINT -u admin -p

# Enter your RDS password when prompted

# Create databases
CREATE DATABASE userdb;
CREATE DATABASE employeedb;
CREATE DATABASE payrolldb;
CREATE DATABASE attendancedb;

# Verify
SHOW DATABASES;

# Exit
EXIT;
```

---

### Step 5: Deploy Services on EC2

#### 5.1 Build and Start Services

```bash
# Make sure you're in the project directory
cd ~/HR-Management-System

# Build and start all services
docker-compose -f docker-compose-aws.yml up -d --build

# Check status
docker-compose -f docker-compose-aws.yml ps

# View logs
docker-compose -f docker-compose-aws.yml logs -f
```

**Wait 2-3 minutes** for all services to start.

#### 5.2 Verify Services

```bash
# Check if containers are running
docker ps

# Check Eureka dashboard (replace with your EC2 IP)
curl http://YOUR_EC2_IP:8761

# Check API Gateway
curl http://YOUR_EC2_IP:8080/actuator/health
```

---

### Step 6: Deploy Frontend to S3 (Free Tier)

#### 6.1 Build Frontend Locally

**On your local machine:**

```bash
# Navigate to frontend
cd frontend

# Install dependencies
npm install

# Update API endpoint (if needed)
# Edit src/axiosConfig.js or similar file
# Change baseURL to: http://YOUR_EC2_IP:8080

# Build for production
npm run build
```

#### 6.2 Create S3 Bucket

1. **Go to S3 Console**
   - AWS Console → Search "S3" → Click "S3"
   - Click "Create bucket"

2. **Bucket Configuration**
   - **Bucket Name:** `hrms-frontend` (must be unique globally)
   - **Region:** Same as EC2 (e.g., `us-east-1`)
   - **Block Public Access:** **Uncheck** "Block all public access" (for static website)
   - **Bucket Versioning:** Disable
   - **Default Encryption:** Enable (SSE-S3)

3. **Create Bucket**

#### 6.3 Enable Static Website Hosting

1. **Select your bucket**
2. **Properties tab** → Scroll to "Static website hosting"
3. **Edit** → Enable static website hosting
4. **Index document:** `index.html`
5. **Error document:** `index.html` (for React Router)
6. **Save changes**

#### 6.4 Upload Frontend Files

1. **Select your bucket**
2. **Upload** → Click "Add files"
3. **Select all files** from `frontend/build/` folder
4. **Upload**

#### 6.5 Configure Bucket Policy

1. **Permissions tab** → Bucket policy
2. **Edit** → Add this policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::hrms-frontend/*"
    }
  ]
}
```

3. **Save changes**

#### 6.6 Access Frontend

**Website URL:** `http://hrms-frontend.s3-website-us-east-1.amazonaws.com`

(Replace `us-east-1` with your region if different)

---

### Step 7: Test Deployment

#### 7.1 Test Backend Services

**From your local browser:**

1. **Eureka Dashboard:** `http://YOUR_EC2_IP:8761`
   - Should show all services registered

2. **API Gateway:** `http://YOUR_EC2_IP:8080`
   - Health: `http://YOUR_EC2_IP:8080/actuator/health`
   - Employees: `http://YOUR_EC2_IP:8080/employees`

#### 7.2 Test Frontend

- Open S3 website URL in browser
- Frontend should load and connect to backend API

---

### Step 8: Cost Optimization (Free Tier)

#### 8.1 Free Tier Limits

- **EC2:** 750 hours/month of t3.small (usually 1 instance for 1 month)
  - **Note:** Some regions may have t2.micro instead of t3.small in Free Tier
- **RDS:** 750 hours/month of db.t3.micro + 20 GB storage
- **S3:** 5 GB storage + 20,000 GET requests

#### 8.2 Instance Type Comparison

| Instance Type | vCPU | RAM | Free Tier | Cost (24/7) |
|--------------|------|-----|-----------|--------------|
| t3.small     | 2    | 2 GB| ✅ Yes     | $0/month     |
| t2.micro     | 1    | 1 GB| ✅ Yes*    | $0/month     |

**Note:** *Free Tier availability may vary by region. Some regions offer t3.small, others offer t2.micro.

**Recommendation:**
- Use `t3.small` for Free Tier (better performance, 2 vCPU, 2 GB RAM)
- Use `t2.micro` if t3.small is not available in your region

#### 8.3 Cost Saving Tips

1. **Stop EC2 when not in use:**
   ```bash
   # Stop instance (not terminate!)
   # AWS Console → EC2 → Instances → Select → Instance State → Stop
   ```

2. **Stop RDS when not in use:**
   - RDS Console → Select database → Modify → Stop
   - **Note:** Free Tier applies even when stopped (storage only)

3. **Monitor Usage:**
   - AWS Console → Billing Dashboard
   - Set up billing alerts

---

### Troubleshooting

#### Issue: SSH Connection Timeout (`ssh: connect to host XXX port 22: Connection timed out`)

This is the most common issue. Follow these steps **in order**:

**Step 1: Verify Instance Status**
1. Go to AWS Console → EC2 → Instances
2. Check your instance state is **"Running"** (green circle)
3. Check the **Public IPv4 address** matches what you're trying to connect to
4. If instance is stopped, click "Start instance" and wait 1-2 minutes

**Step 2: Check Security Group Rules (MOST COMMON FIX)**
1. Select your instance → Click **"Security"** tab
2. Click on the security group name (e.g., `hrms-backend-sg`)
3. Click **"Edit inbound rules"**
4. Look for SSH rule:
   - **Type:** SSH
   - **Port:** 22
   - **Source:** Should be `0.0.0.0/0` (or your IP address)
5. **If SSH rule is missing or wrong:**
   - Click **"Add rule"**
   - **Type:** SSH
   - **Port:** 22
   - **Source:** `0.0.0.0/0` (or select "My IP" for security)
   - Click **"Save rules"**
6. **Wait 30 seconds** for changes to take effect
7. Try SSH again

**Step 3: Verify Public IP Address**
1. EC2 Console → Select instance
2. Check **"Public IPv4 address"** in Details tab
3. If it shows `-` or is blank:
   - **Stop instance** (not terminate!)
   - Actions → Networking → Modify instance IP addressing
   - Enable **"Auto-assign public IPv4 address"**
   - **Start instance** and wait 1-2 minutes
   - Note the new public IP and use it for SSH

**Step 4: Try Alternative Connection Methods**

**Option A: EC2 Instance Connect (No SSH needed)**
1. EC2 Console → Select instance
2. Click **"Connect"** button (top right)
3. Select **"EC2 Instance Connect"** tab
4. Click **"Connect"**
5. Browser-based terminal will open

**Option B: Session Manager (If enabled)**
1. EC2 Console → Select instance
2. Click **"Connect"** button
3. Select **"Session Manager"** tab
4. Click **"Connect"**

**Step 5: Check Key File (Windows)**
```powershell
# Make sure you're in the correct directory
cd C:\Users\tanvi\Downloads

# Verify file exists
dir hrms-key2.pem

# Try SSH with verbose output
ssh -v -i hrms-key2.pem ec2-user@16.170.207.137
```

**Step 6: Check Network/Firewall**
- Temporarily disable Windows Firewall
- Try from a different network (mobile hotspot)
- Check if your ISP/network blocks port 22

**Quick Fix Summary:**
1. ✅ Security group → Edit inbound rules → Add SSH rule (port 22, source `0.0.0.0/0`)
2. ✅ Save rules → Wait 30 seconds
3. ✅ Try SSH again

**If still not working:**
- Use **EC2 Instance Connect** (Step 4, Option A) - no SSH needed
- Verify instance is in same region as your key pair
- Check AWS service health status

#### Issue: Services not accessible from browser

**Solutions:**
- Check security group inbound rules (ports 8080, 8761, etc.)
- Verify source is `0.0.0.0/0` for testing
- Check EC2 instance is running
- Verify containers are running: `docker ps`

#### Issue: Database connection failed

**Solutions:**
- Verify RDS security group allows EC2 security group
- Check RDS endpoint is correct
- Verify database names exist
- Test connection: `mysql -h RDS_ENDPOINT -u admin -p`

#### Issue: Frontend can't connect to backend

**Solutions:**
- Update frontend API URL to EC2 IP
- Check CORS settings in API Gateway
- Verify security groups allow traffic

---

### AWS Free Tier Summary

**Services Used:**
1. ✅ **EC2** - t3.small instance (750 hours/month free)
   - **Alternative:** t2.micro (if t3.small not available in your region)
2. ✅ **RDS** - db.t3.micro instance (750 hours/month free)
3. ✅ **S3** - Static website hosting (5 GB free)

**Total Cost:** 
- **Free Tier:** $0/month (with t3.small or t2.micro)

**Important Notes:**
- Free Tier is valid for 12 months from account creation
- Always stop/terminate resources when not in use
- Monitor AWS Billing Dashboard regularly
- Some services may have charges after Free Tier expires

---

## 🎨 Frontend Features

- **Modern UI:** Material-UI components with gradient designs
- **Responsive Design:** Works on desktop, tablet, and mobile
- **Real-time Updates:** Auto-refreshing dashboard and data
- **User-friendly:** Intuitive forms and navigation
- **CRUD Operations:** Full Create, Read, Update, Delete functionality

---

## 📝 Notes

- All services register to Eureka: `http://localhost:8761/eureka/`
- JPA auto-creates database schemas on first startup
- Actuator endpoints are available at `/actuator` for all services
- API Gateway handles CORS for frontend requests
- Services use Spring Cloud Config (can be disabled via `spring.cloud.config.enabled=false`)

---

## 🔄 CI/CD Pipeline

This project includes automated CI/CD pipelines using **GitHub Actions**.

### Available Workflows

1. **Simple CI** (`.github/workflows/simple-ci.yml`)
   - ✅ Builds all services
   - ✅ Runs tests
   - ✅ Builds Docker images
   - **Trigger:** Every push and pull request

2. **Docker Build & Push** (`.github/workflows/docker-build.yml`)
   - ✅ Builds and pushes Docker images to Docker Hub
   - **Trigger:** Push to main/master branch
   - **Requires:** Docker Hub credentials in GitHub Secrets

3. **Full CI/CD** (`.github/workflows/ci-cd.yml`)
   - ✅ Builds, tests, and deploys
   - **Trigger:** Push to main/master branch

### Quick Setup (5 Minutes)

#### Step 1: Push to GitHub
```bash
git add .
git commit -m "Add CI/CD pipeline"
git push origin main
```

#### Step 2: View Actions
1. Go to your GitHub repository
2. Click **"Actions"** tab
3. You'll see workflows running automatically!

#### Step 3: (Optional) Setup Docker Hub Push

1. **Create Docker Hub Account** (if you don't have one)
   - Go to [hub.docker.com](https://hub.docker.com)
   - Sign up for free

2. **Add GitHub Secrets**
   - Go to: `Repository → Settings → Secrets → Actions`
   - Click **"New repository secret"**
   - Add:
     - `DOCKER_USERNAME`: Your Docker Hub username
     - `DOCKER_PASSWORD`: Your Docker Hub password/token

3. **Push to main branch**
   - The workflow will automatically build and push images!

### What Happens Automatically?

✅ **On Every Push:**
- All services are built
- Tests are run
- Docker images are created
- Status badge shows build status

✅ **On Push to Main:**
- Everything above, plus:
- Docker images pushed to Docker Hub (if configured)
- Ready for deployment

### View Build Status

Add this badge to your README:
```markdown
![CI/CD](https://github.com/YOUR_USERNAME/HR-Management-System/workflows/Simple%20CI%20-%20Build%20%26%20Test/badge.svg)
```

---

## 👥 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## 📄 License

This project is open source and available for educational purposes.

---

## ✨ Author

**Tanvi Halankar**
- GitHub: [@TanviHalankar](https://github.com/TanviHalankar)

---

## 🙏 Acknowledgments

- Spring Boot and Spring Cloud communities
- Material-UI team
- React community
