# Quick Start Guide

Get Smart Air NGSI-LD up and running in under 10 minutes!

## Prerequisites

Before you begin, ensure you have:

- ✅ **Java 21+** - [[Download](https://adoptium.net/)](https://adoptium.net/)
- ✅ **Docker Desktop** - [[Download](https://www.docker.com/products/docker-desktop)](https://www.docker.com/products/docker-desktop)
- ✅ **Git** - [[Download](https://git-scm.com/)](https://git-scm.com/)
- ✅ **8GB RAM minimum** (16GB recommended)
- ✅ **10GB free disk space**

---

## Step 1: Clone Repository

```bash
git clone https://github.com/trungthanhcva2206/smart-air-ngsi-ld.git
cd smart-air-ngsi-ld
```

---

## Step 2: Start FIWARE Stack

```bash
# Start all FIWARE components
docker-compose up -d

# Verify services are running
docker-compose ps
```

**Expected output:**
```
NAME                COMMAND             STATUS          PORTS
orion-ld            orion -dbhost...    Up (healthy)    0.0.0.0:1026->1026/tcp
postgres            docker-entry...     Up              5432/tcp
quantumleap         python3 /src...     Up              0.0.0.0:8668->8668/tcp
iot-agent           docker-entry...     Up              0.0.0.0:4041->4041/tcp
```

---

## Step 3: Configure Backend

```bash
cd backend

# Create configuration file
cp src/main/resources/application.example.properties \
   src/main/resources/application.properties

# Edit configuration (use your preferred editor)
nano src/main/resources/application.properties
```

**Minimum configuration:**
```properties
# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/smartair
spring.datasource.username=smartair
spring.datasource.password=smartair123

# FIWARE
orion.url=http://localhost:1026
backend.notification.url=http://host.docker.internal:8081/api/notify/ngsi

# JWT Secret (change in production!)
jwt.secret=change-this-in-production-to-a-secure-random-string
```

---

## Step 4: Build & Run Backend

```bash
# Build
mvn clean package -DskipTests

# Run
java -jar target/smart-air-backend-*.jar
```

**Expected output:**
```
  ____                       _     _    _      
 / ___| _ __ ___   __ _ _ __| |_  / \  (_)_ __ 
 \___ \| '_ ` _ \ / _` | '__| __| / _ \ | | '__|
  ___) | | | | | | (_| | |  | |_ / ___ \| | |   
 |____/|_| |_| |_|\__,_|_|   \__/_/   \_\_|_|   

Smart Air Backend v1.0.0
Started SmartAirApplication in 8.234 seconds
```

---

## Step 5: Verify Installation

### Check Backend Health
```bash
curl http://localhost:8081/actuator/health
```

**Expected response:**
```json
{
  "status": "UP"
}
```

### Check Orion-LD
```bash
curl http://localhost:1026/version
```

### Access Swagger UI
Open browser: http://localhost:8081/swagger-ui.html

---

## Step 6: Create Test Data

### Register a User
```bash
curl -X POST http://localhost:8081/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@example.com",
    "password": "Test123!"
  }'
```

### Login
```bash
curl -X POST http://localhost:8081/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test123!"
  }'
```

**Save the token from response!**

### Create a Test Entity in Orion-LD
```bash
curl -X POST http://localhost:1026/ngsi-ld/v1/entities \
  -H "Content-Type: application/ld+json" \
  -d '{
    "id": "urn:ngsi-ld:AirQualityObserved:HoanKiem:001",
    "type": "AirQualityObserved",
    "pm25": {
      "type": "Property",
      "value": 35.5
    },
    "pm10": {
      "type": "Property",
      "value": 52.3
    },
    "location": {
      "type": "GeoProperty",
      "value": {
        "type": "Point",
        "coordinates": [105.8542, 21.0285]
      }
    },
    "@context": [
      "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context.jsonld"
    ]
  }'
```

---

## Step 7: Test Real-time Streaming

### Subscribe to SSE
```bash
curl -N http://localhost:8081/api/sse/airquality/alerts
```

**Keep this terminal open!**

### Trigger a Notification (in another terminal)
```bash
# Update the entity to trigger notification
curl -X PATCH http://localhost:1026/ngsi-ld/v1/entities/urn:ngsi-ld:AirQualityObserved:HoanKiem:001/attrs \
  -H "Content-Type: application/json" \
  -d '{
    "pm25": {
      "type": "Property",
      "value": 75.5
    }
  }'
```

**You should see the update in the SSE terminal!**

---

## Step 8: Access Open Data API

```bash
# Get latest air quality data
curl "http://localhost:8081/api/open/airquality/latest?limit=10"

# Get weather data
curl "http://localhost:8081/api/open/weather/latest?limit=10"

# Get platforms
curl "http://localhost:8081/api/open/platforms"
```

---

## Step 9: Start Frontend (Optional)

```bash
cd ../frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

**Open browser:** http://localhost:5173

---

## Troubleshooting

### Backend won't start

**Check Java version:**
```bash
java -version
```
Should be 21 or higher.

**Check port 8081 is free:**
```bash
# Windows
netstat -ano | findstr :8081

# Linux/Mac
lsof -i :8081
```

### Docker containers not starting

**Check Docker is running:**
```bash
docker info
```

**Check logs:**
```bash
docker-compose logs orion-ld
docker-compose logs postgres
```

**Restart containers:**
```bash
docker-compose down
docker-compose up -d
```

### Cannot connect to Orion from backend

**Windows users:** Make sure to use `host.docker.internal` in configuration:
```properties
backend.notification.url=http://host.docker.internal:8081/api/notify/ngsi
```

**Linux users:** Use `172.17.0.1` (Docker bridge IP):
```properties
backend.notification.url=http://172.17.0.1:8081/api/notify/ngsi
```

### Database connection failed

**Create database:**
```bash
docker exec -it postgres psql -U postgres -c "CREATE DATABASE smartair;"
```

**Check connection:**
```bash
docker exec -it postgres psql -U postgres -d smartair -c "\dt"
```

---

## Next Steps

Now that you have the system running:

1. 📖 Read the [[Architecture Overview](https://claude.ai/chat/Architecture-Overview)](Architecture-Overview)
2. 🔧 Configure [[Environment Variables](https://claude.ai/chat/Environment-Variables)](Environment-Variables)
3. 📊 Import sample data using [[ETL Pipeline](https://claude.ai/chat/ETL-Pipeline)](ETL-Pipeline)
4. 🔔 Setup [[Notification Channels](https://claude.ai/chat/Notification-System)](Notification-System)
5. 🚀 Deploy to [[Production](https://claude.ai/chat/Production-Setup)](Production-Setup)

---

## Common Commands

### Docker Management
```bash
# View logs
docker-compose logs -f

# Restart a service
docker-compose restart orion-ld

# Stop all
docker-compose down

# Clean everything (⚠️ deletes data!)
docker-compose down -v
```

### Backend Management
```bash
# Run with profile
java -jar target/*.jar --spring.profiles.active=prod

# Check logs
tail -f logs/spring.log

# Run tests
mvn test
```

### Database
```bash
# Access PostgreSQL
docker exec -it postgres psql -U smartair -d smartair

# Backup database
docker exec postgres pg_dump -U smartair smartair > backup.sql

# Restore database
docker exec -i postgres psql -U smartair smartair < backup.sql
```

---

## Need Help?

- 📖 Check [[FAQ](https://claude.ai/chat/FAQ)](FAQ)
- 🐛 [[Report an Issue](https://github.com/trungthanhcva2206/smart-air-ngsi-ld/issues)](https://github.com/trungthanhcva2206/smart-air-ngsi-ld/issues)
- 💬 [[Ask in Discussions](https://github.com/trungthanhcva2206/smart-air-ngsi-ld/discussions)](https://github.com/trungthanhcva2206/smart-air-ngsi-ld/discussions)
- 📧 Email: trungthanhcva2206@gmail.com

---

**Congratulations! 🎉** You now have Smart Air NGSI-LD running locally!