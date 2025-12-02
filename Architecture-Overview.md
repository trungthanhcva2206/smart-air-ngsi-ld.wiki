<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture Overview</h1>
<p>This document provides a comprehensive overview of the Smart Air NGSI-LD system architecture, components, and data flows.</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#system-architecture">System Architecture</a></li>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#components">Components</a></li>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#data-flow">Data Flow</a></li>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#technology-stack">Technology Stack</a></li>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#deployment-architecture">Deployment Architecture</a></li>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#security-architecture">Security Architecture</a></li>
</ul>
<hr>
<h2>System Architecture</h2>
<h3>High-Level Architecture</h3>
<pre><code>┌─────────────────────────────────────────────────────────────────┐
│                        IoT Sensors Layer                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │  PM2.5   │  │  PM10    │  │  Temp    │  │ Humidity │  ...  │
│  └─────┬────┘  └─────┬────┘  └─────┬────┘  └─────┬────┘       │
└────────┼─────────────┼─────────────┼─────────────┼─────────────┘
         │             │             │             │
         └─────────────┴─────────────┴─────────────┘
                           │
         ┌─────────────────▼──────────────────┐
         │       IoT Agent (FIWARE)           │
         │   - Device Management              │
         │   - Protocol Translation           │
         │   - Device Provisioning            │
         └─────────────────┬──────────────────┘
                           │
         ┌─────────────────▼──────────────────┐
         │      Orion-LD Context Broker       │
         │   - NGSI-LD Entity Management      │
         │   - Subscription Management        │
         │   - Real-time Notifications        │
         │   - Query &amp; Discovery              │
         └───┬──────────────────┬──────────┬──┘
             │                  │          │
   ┌─────────▼────────┐  ┌─────▼─────┐   │
   │  QuantumLeap     │  │  Backend  │   │
   │  (Time Series)   │  │  (Spring) │   │
   │  - Historical    │  │  - API    │   │
   │  - Analytics     │  │  - Auth   │   │
   └──────────────────┘  │  - SSE    │   │
                         │  - Notif  │   │
                         └─────┬─────┘   │
                               │         │
                    ┌──────────▼─────┐   │
                    │   PostgreSQL   │   │
                    │   - Users      │   │
                    │   - Residents  │   │
                    │   - Metadata   │   │
                    └────────────────┘   │
                                         │
              ┌──────────────────────────┘
              │
   ┌──────────▼──────────┐
   │   Frontend (React)  │
   │   - Dashboard       │
   │   - Real-time UI    │
   │   - Maps            │
   └─────────────────────┘
</code></pre>
<hr>
<h2>Components</h2>
<h3>1. IoT Layer</h3>
<p><strong>Purpose:</strong> Physical sensors and devices that collect environmental data.</p>
<p><strong>Supported Sensors:</strong></p>
<ul>
<li>PM2.5 / PM10 sensors (Air quality)</li>
<li>Temperature sensors</li>
<li>Humidity sensors</li>
<li>CO2 sensors</li>
<li>Atmospheric pressure sensors</li>
</ul>
<p><strong>Communication:</strong></p>
<ul>
<li>MQTT protocol</li>
<li>HTTP/HTTPS</li>
<li>LoRaWAN</li>
<li>Custom protocols via IoT Agent</li>
</ul>
<h3>2. IoT Agent (FIWARE)</h3>
<p><strong>Purpose:</strong> Bridge between IoT devices and Orion-LD Context Broker.</p>
<p><strong>Responsibilities:</strong></p>
<ul>
<li>Device registration and provisioning</li>
<li>Protocol translation (MQTT → NGSI-LD)</li>
<li>Device authentication</li>
<li>Data normalization</li>
</ul>
<p><strong>Port:</strong> 4041</p>
<p><strong>Configuration:</strong></p>
<pre><code class="language-yaml">iota:
  protocol: MQTT
  mqtt_broker: mosquitto:1883
  context_broker: http://orion:1026
</code></pre>
<h3>3. Orion-LD Context Broker</h3>
<p><strong>Purpose:</strong> Core component for context information management using NGSI-LD standard.</p>
<p><strong>Responsibilities:</strong></p>
<ul>
<li>Store and manage NGSI-LD entities</li>
<li>Process subscriptions</li>
<li>Send notifications on entity changes</li>
<li>Handle queries with geo-spatial support</li>
<li>Maintain entity relationships</li>
</ul>
<p><strong>Port:</strong> 1026</p>
<p><strong>Key Endpoints:</strong></p>
<ul>
<li><code>POST /ngsi-ld/v1/entities</code> - Create entity</li>
<li><code>GET /ngsi-ld/v1/entities</code> - Query entities</li>
<li><code>POST /ngsi-ld/v1/subscriptions</code> - Create subscription</li>
<li><code>PATCH /ngsi-ld/v1/entities/{id}/attrs</code> - Update entity</li>
</ul>
<p><strong>Entity Types:</strong></p>
<ul>
<li><code>AirQualityObserved</code></li>
<li><code>WeatherObserved</code></li>
<li><code>Sensor</code></li>
<li><code>Device</code></li>
<li><code>Platform</code></li>
</ul>
<h3>4. QuantumLeap</h3>
<p><strong>Purpose:</strong> Time-series database for historical data storage and analytics.</p>
<p><strong>Responsibilities:</strong></p>
<ul>
<li>Store historical entity data</li>
<li>Provide time-series queries</li>
<li>Support aggregations (avg, min, max)</li>
<li>Data retention policies</li>
</ul>
<p><strong>Port:</strong> 8668</p>
<p><strong>Backend:</strong> TimescaleDB (PostgreSQL extension)</p>
<p><strong>Example Query:</strong></p>
<pre><code class="language-bash">GET /v2/entities/urn:ngsi-ld:AirQuality:001/attrs/pm25?lastN=100
</code></pre>
<h3>5. Smart Air Backend (Spring Boot)</h3>
<p><strong>Purpose:</strong> Application server handling business logic, authentication, and API.</p>
<p><strong>Responsibilities:</strong></p>
<h4>5.1 NGSI-LD Integration</h4>
<ul>
<li>Receive notifications from Orion-LD</li>
<li>Transform NGSI-LD entities to internal DTOs</li>
<li>Create and manage subscriptions</li>
<li>Query entities and historical data</li>
</ul>
<h4>5.2 Authentication &amp; Authorization</h4>
<ul>
<li>JWT-based authentication</li>
<li>Role-based access control (RBAC)</li>
<li>User registration and login</li>
<li>Token refresh mechanism</li>
</ul>
<h4>5.3 API Layer</h4>
<ul>
<li><strong>Public APIs:</strong> Open data endpoints (no auth)</li>
<li><strong>Protected APIs:</strong> User-specific endpoints (JWT required)</li>
<li><strong>Admin APIs:</strong> Management endpoints (admin role required)</li>
<li>OpenAPI/Swagger documentation</li>
</ul>
<h4>5.4 Real-time Streaming (SSE)</h4>
<ul>
<li>Server-Sent Events for live data</li>
<li>District-based streams</li>
<li>Alert streams based on thresholds</li>
<li>Connection management</li>
</ul>
<h4>5.5 Notification System</h4>
<ul>
<li>Multi-channel notifications:
<ul>
<li>Email (SMTP)</li>
<li>Telegram Bot</li>
<li>Blynk IoT Platform</li>
</ul>
</li>
<li>Threshold-based alerts</li>
<li>Customizable notification templates</li>
</ul>
<h4>5.6 Data Management</h4>
<ul>
<li>Resident management</li>
<li>Station mapping</li>
<li>Historical data queries</li>
<li>GeoJSON support</li>
</ul>
<p><strong>Port:</strong> 8081</p>
<p><strong>Technology:</strong></p>
<ul>
<li>Java 21+</li>
<li>Spring Boot 3.x</li>
<li>Spring WebFlux (reactive)</li>
<li>Spring Data JPA</li>
<li>PostgreSQL</li>
</ul>
<h3>6. PostgreSQL Database</h3>
<p><strong>Purpose:</strong> Relational database for application data.</p>
<p><strong>Schema:</strong></p>
<pre><code class="language-sql">-- Users &amp; Authentication
users (id, email, password_hash, created_at)
roles (id, name)
user_roles (user_id, role_id)

-- Resident Management
residents (id, user_id, name, district, created_at)
resident_stations (resident_id, station_id)

-- Platform/Station Metadata
platforms (id, name, location, district, type)

-- Notification Settings
notification_settings (id, user_id, email_enabled, telegram_enabled)

-- Subscriptions Tracking
subscription_logs (id, subscription_id, status, created_at)
</code></pre>
<p><strong>Port:</strong> 5432</p>
<h3>7. Frontend (React)</h3>
<p><strong>Purpose:</strong> Web-based user interface for data visualization and interaction.</p>
<p><strong>Features:</strong></p>
<ul>
<li>Real-time dashboard with SSE</li>
<li>Interactive maps (Leaflet/Mapbox)</li>
<li>Air quality charts and graphs</li>
<li>Weather displays</li>
<li>User authentication</li>
<li>Platform management</li>
<li>Responsive design (mobile-friendly)</li>
</ul>
<p><strong>Port:</strong> 5173 (development), 80/443 (production)</p>
<p><strong>Technology:</strong></p>
<ul>
<li>React 18+</li>
<li>TypeScript</li>
<li>Tailwind CSS</li>
<li>Recharts / Chart.js</li>
<li>Leaflet for maps</li>
<li>EventSource API (SSE)</li>
</ul>
<hr>
<h2>Data Flow</h2>
<h3>1. Sensor Data Ingestion Flow</h3>
<pre><code>Sensor → IoT Agent → Orion-LD → [QuantumLeap, Backend]
   │                    │              │           │
   │                    │              │           │
   │ (MQTT)         (NGSI-LD)     (Store)    (Notification)
   │                    │              │           │
   └────────────────────┴──────────────┴───────────┘
</code></pre>
<p><strong>Steps:</strong></p>
<ol>
<li>Sensor measures PM2.5 = 45 μg/m³</li>
<li>Sends MQTT message to IoT Agent</li>
<li>IoT Agent transforms to NGSI-LD format</li>
<li>Creates/updates entity in Orion-LD</li>
<li>Orion-LD triggers subscriptions:
<ul>
<li>Sends to QuantumLeap for storage</li>
<li>Notifies Backend via webhook</li>
</ul>
</li>
<li>Backend processes notification:
<ul>
<li>Transforms data</li>
<li>Checks alert thresholds</li>
<li>Pushes to SSE subscribers</li>
<li>Sends notifications if needed</li>
</ul>
</li>
</ol>
<h3>2. Real-time Update Flow</h3>
<pre><code>Orion-LD Entity Update
         │
         ▼
   Subscription Triggered
         │
         ├──────────────┬──────────────┐
         │              │              │
         ▼              ▼              ▼
   QuantumLeap    Backend SSE    Notification
   (Historical)    (Real-time)    (Alerts)
         │              │              │
         └──────────────┴──────────────┘
                        │
                        ▼
                Frontend Updates
</code></pre>
<h3>3. User Query Flow</h3>
<pre><code>Frontend → Backend API → Orion-LD / PostgreSQL → Backend → Frontend
    │           │              │                      │         │
    │      [Auth Check]   [Query Data]           [Format]  [Display]
    │           │              │                      │         │
    └───────────┴──────────────┴──────────────────────┴─────────┘
</code></pre>
<h3>4. Subscription Management Flow</h3>
<pre><code>Backend Startup
      │
      ▼
OrionSubscriptionService
      │
      ├─── Check existing subscriptions
      │
      ├─── Create missing subscriptions
      │         │
      │         ├─── AirQuality entities
      │         ├─── Weather entities
      │         └─── Sensor entities
      │
      └─── Register notification URL
                │
                └─── http://backend:8081/api/notify/ngsi
</code></pre>
<hr>
<h2>Technology Stack</h2>
<h3>Backend Stack</h3>

Component | Technology | Version
-- | -- | --
Language | Java | 21+
Framework | Spring Boot | 3.x
Web | Spring WebFlux | -
Database | PostgreSQL | 13+
ORM | Hibernate/JPA | -
Security | Spring Security | -
API Docs | OpenAPI 3.0 | -
Build Tool | Maven | 3.6+


<hr>
<h2>Deployment Architecture</h2>
<h3>Development Environment</h3>
<pre><code>┌─────────────────────────────────────┐
│         Developer Machine            │
│  ┌────────────┐   ┌──────────────┐ │
│  │  Backend   │   │   Frontend   │ │
│  │  (Local)   │   │   (npm dev)  │ │
│  │ :8081      │   │   :5173      │ │
│  └────────────┘   └──────────────┘ │
│                                     │
│  ┌─────────────────────────────┐   │
│  │   Docker Compose            │   │
│  │  - Orion-LD     :1026       │   │
│  │  - PostgreSQL   :5432       │   │
│  │  - QuantumLeap  :8668       │   │
│  │  - IoT Agent    :4041       │   │
│  └─────────────────────────────┘   │
└─────────────────────────────────────┘
</code></pre>
<h3>Production Environment</h3>
<pre><code>┌────────────────────────────────────────────┐
│              Cloud/VPS Server               │
│  ┌──────────────────────────────────────┐  │
│  │         Nginx Reverse Proxy           │  │
│  │         (SSL Termination)             │  │
│  │    :80 :443                           │  │
│  └────────┬─────────────────────┬────────┘  │
│           │                     │            │
│  ┌────────▼────────┐   ┌───────▼────────┐  │
│  │  Backend        │   │   Frontend     │  │
│  │  (Container)    │   │   (Static)     │  │
│  └────────┬────────┘   └────────────────┘  │
│           │                                  │
│  ┌────────▼─────────────────────────────┐  │
│  │      Docker Swarm / Kubernetes       │  │
│  │  - Orion-LD (HA)                     │  │
│  │  - PostgreSQL (HA)                   │  │
│  │  - QuantumLeap (HA)                  │  │
│  └──────────────────────────────────────┘  │
│                                             │
│  ┌──────────────────────────────────────┐  │
│  │   Monitoring &amp; Logging               │  │
│  │   - Prometheus                       │  │
│  │   - Grafana                          │  │
│  │   - ELK Stack                        │  │
│  └──────────────────────────────────────┘  │
└────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Security Architecture</h2>
<h3>Authentication Flow</h3>
<pre><code>User → Frontend → Backend → Verify → JWT Token
  │        │         │         │         │
  │    [Login]   [Check]   [Generate]  [Store]
  │        │         │         │         │
  │        └─────────┴─────────┴─────────┘
  │                  │
  │            [Subsequent Requests]
  │                  │
  └──────────────────▼
          Authorization: Bearer &lt;token&gt;
</code></pre>
<h3>Security Layers</h3>
<ol>
<li>
<p><strong>Network Security</strong></p>
<ul>
<li>Docker network isolation</li>
<li>Firewall rules</li>
<li>SSL/TLS encryption</li>
</ul>
</li>
<li>
<p><strong>Application Security</strong></p>
<ul>
<li>JWT authentication</li>
<li>Role-based access control</li>
<li>Input validation</li>
<li>SQL injection prevention</li>
<li>XSS protection</li>
</ul>
</li>
<li>
<p><strong>Data Security</strong></p>
<ul>
<li>Password hashing (BCrypt)</li>
<li>Encrypted database connections</li>
<li>Secure environment variables</li>
<li>API rate limiting</li>
</ul>
</li>
<li>
<p><strong>API Security</strong></p>
<ul>
<li>CORS configuration</li>
<li>API key authentication (for IoT)</li>
<li>Request signing</li>
<li>Token expiration</li>
</ul>
</li>
</ol>
<hr>
<h2>Performance Considerations</h2>
<h3>Scalability</h3>
<ul>
<li><strong>Horizontal Scaling:</strong> Add more backend instances behind load balancer</li>
<li><strong>Database Replication:</strong> PostgreSQL read replicas</li>
<li><strong>Caching:</strong> Redis for frequently accessed data</li>
<li><strong>CDN:</strong> Static frontend assets</li>
</ul>
<h3>Optimization</h3>
<ul>
<li><strong>Database Indexes:</strong> On frequently queried fields</li>
<li><strong>Connection Pooling:</strong> HikariCP for database connections</li>
<li><strong>Async Processing:</strong> WebFlux for non-blocking I/O</li>
<li><strong>Query Optimization:</strong> N+1 query prevention</li>
</ul>
<hr>
<h2>Next Steps</h2>
<ul>
<li><a href="https://claude.ai/chat/Quick-Start-Guide">Quick Start Guide</a> - Get the system running</li>
<li><a href="https://claude.ai/chat/Configuration">Configuration</a> - Configure components</li>
<li><a href="https://claude.ai/chat/REST-API-Reference">API Reference</a> - Explore APIs</li>
<li><a href="https://claude.ai/chat/Production-Setup">Deployment</a> - Deploy to production</li>
</ul>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://fiware-orion.readthedocs.io/">FIWARE Orion-LD Documentation</a></li>
<li><a href="https://www.etsi.org/deliver/etsi_gs/CIM/001_099/009/01.08.01_60/gs_CIM009v010801p.pdf">NGSI-LD Specification</a></li>
<li><a href="https://docs.spring.io/spring-boot/">Spring Boot Documentation</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Architecture Overview

This document provides a comprehensive overview of the Smart Air NGSI-LD system architecture, components, and data flows.

## Table of Contents

- [[System Architecture](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#system-architecture)](#system-architecture)
- [[Components](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#components)](#components)
- [[Data Flow](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#data-flow)](#data-flow)
- [[Technology Stack](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#technology-stack)](#technology-stack)
- [[Deployment Architecture](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#deployment-architecture)](#deployment-architecture)
- [[Security Architecture](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#security-architecture)](#security-architecture)

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        IoT Sensors Layer                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │  PM2.5   │  │  PM10    │  │  Temp    │  │ Humidity │  ...  │
│  └─────┬────┘  └─────┬────┘  └─────┬────┘  └─────┬────┘       │
└────────┼─────────────┼─────────────┼─────────────┼─────────────┘
         │             │             │             │
         └─────────────┴─────────────┴─────────────┘
                           │
         ┌─────────────────▼──────────────────┐
         │       IoT Agent (FIWARE)           │
         │   - Device Management              │
         │   - Protocol Translation           │
         │   - Device Provisioning            │
         └─────────────────┬──────────────────┘
                           │
         ┌─────────────────▼──────────────────┐
         │      Orion-LD Context Broker       │
         │   - NGSI-LD Entity Management      │
         │   - Subscription Management        │
         │   - Real-time Notifications        │
         │   - Query & Discovery              │
         └───┬──────────────────┬──────────┬──┘
             │                  │          │
   ┌─────────▼────────┐  ┌─────▼─────┐   │
   │  QuantumLeap     │  │  Backend  │   │
   │  (Time Series)   │  │  (Spring) │   │
   │  - Historical    │  │  - API    │   │
   │  - Analytics     │  │  - Auth   │   │
   └──────────────────┘  │  - SSE    │   │
                         │  - Notif  │   │
                         └─────┬─────┘   │
                               │         │
                    ┌──────────▼─────┐   │
                    │   PostgreSQL   │   │
                    │   - Users      │   │
                    │   - Residents  │   │
                    │   - Metadata   │   │
                    └────────────────┘   │
                                         │
              ┌──────────────────────────┘
              │
   ┌──────────▼──────────┐
   │   Frontend (React)  │
   │   - Dashboard       │
   │   - Real-time UI    │
   │   - Maps            │
   └─────────────────────┘
```

---

## Components

### 1. IoT Layer

**Purpose:** Physical sensors and devices that collect environmental data.

**Supported Sensors:**
- PM2.5 / PM10 sensors (Air quality)
- Temperature sensors
- Humidity sensors
- CO2 sensors
- Atmospheric pressure sensors

**Communication:**
- MQTT protocol
- HTTP/HTTPS
- LoRaWAN
- Custom protocols via IoT Agent

### 2. IoT Agent (FIWARE)

**Purpose:** Bridge between IoT devices and Orion-LD Context Broker.

**Responsibilities:**
- Device registration and provisioning
- Protocol translation (MQTT → NGSI-LD)
- Device authentication
- Data normalization

**Port:** 4041

**Configuration:**
```yaml
iota:
  protocol: MQTT
  mqtt_broker: mosquitto:1883
  context_broker: http://orion:1026
```

### 3. Orion-LD Context Broker

**Purpose:** Core component for context information management using NGSI-LD standard.

**Responsibilities:**
- Store and manage NGSI-LD entities
- Process subscriptions
- Send notifications on entity changes
- Handle queries with geo-spatial support
- Maintain entity relationships

**Port:** 1026

**Key Endpoints:**
- `POST /ngsi-ld/v1/entities` - Create entity
- `GET /ngsi-ld/v1/entities` - Query entities
- `POST /ngsi-ld/v1/subscriptions` - Create subscription
- `PATCH /ngsi-ld/v1/entities/{id}/attrs` - Update entity

**Entity Types:**
- `AirQualityObserved`
- `WeatherObserved`
- `Sensor`
- `Device`
- `Platform`

### 4. QuantumLeap

**Purpose:** Time-series database for historical data storage and analytics.

**Responsibilities:**
- Store historical entity data
- Provide time-series queries
- Support aggregations (avg, min, max)
- Data retention policies

**Port:** 8668

**Backend:** TimescaleDB (PostgreSQL extension)

**Example Query:**
```bash
GET /v2/entities/urn:ngsi-ld:AirQuality:001/attrs/pm25?lastN=100
```

### 5. Smart Air Backend (Spring Boot)

**Purpose:** Application server handling business logic, authentication, and API.

**Responsibilities:**

#### 5.1 NGSI-LD Integration
- Receive notifications from Orion-LD
- Transform NGSI-LD entities to internal DTOs
- Create and manage subscriptions
- Query entities and historical data

#### 5.2 Authentication & Authorization
- JWT-based authentication
- Role-based access control (RBAC)
- User registration and login
- Token refresh mechanism

#### 5.3 API Layer
- **Public APIs:** Open data endpoints (no auth)
- **Protected APIs:** User-specific endpoints (JWT required)
- **Admin APIs:** Management endpoints (admin role required)
- OpenAPI/Swagger documentation

#### 5.4 Real-time Streaming (SSE)
- Server-Sent Events for live data
- District-based streams
- Alert streams based on thresholds
- Connection management

#### 5.5 Notification System
- Multi-channel notifications:
  - Email (SMTP)
  - Telegram Bot
  - Blynk IoT Platform
- Threshold-based alerts
- Customizable notification templates

#### 5.6 Data Management
- Resident management
- Station mapping
- Historical data queries
- GeoJSON support

**Port:** 8081

**Technology:**
- Java 21+
- Spring Boot 3.x
- Spring WebFlux (reactive)
- Spring Data JPA
- PostgreSQL

### 6. PostgreSQL Database

**Purpose:** Relational database for application data.

**Schema:**

```sql
-- Users & Authentication
users (id, email, password_hash, created_at)
roles (id, name)
user_roles (user_id, role_id)

-- Resident Management
residents (id, user_id, name, district, created_at)
resident_stations (resident_id, station_id)

-- Platform/Station Metadata
platforms (id, name, location, district, type)

-- Notification Settings
notification_settings (id, user_id, email_enabled, telegram_enabled)

-- Subscriptions Tracking
subscription_logs (id, subscription_id, status, created_at)
```

**Port:** 5432

### 7. Frontend (React)

**Purpose:** Web-based user interface for data visualization and interaction.

**Features:**
- Real-time dashboard with SSE
- Interactive maps (Leaflet/Mapbox)
- Air quality charts and graphs
- Weather displays
- User authentication
- Platform management
- Responsive design (mobile-friendly)

**Port:** 5173 (development), 80/443 (production)

**Technology:**
- React 18+
- TypeScript
- Tailwind CSS
- Recharts / Chart.js
- Leaflet for maps
- EventSource API (SSE)

---

## Data Flow

### 1. Sensor Data Ingestion Flow

```
Sensor → IoT Agent → Orion-LD → [QuantumLeap, Backend]
   │                    │              │           │
   │                    │              │           │
   │ (MQTT)         (NGSI-LD)     (Store)    (Notification)
   │                    │              │           │
   └────────────────────┴──────────────┴───────────┘
```

**Steps:**
1. Sensor measures PM2.5 = 45 μg/m³
2. Sends MQTT message to IoT Agent
3. IoT Agent transforms to NGSI-LD format
4. Creates/updates entity in Orion-LD
5. Orion-LD triggers subscriptions:
   - Sends to QuantumLeap for storage
   - Notifies Backend via webhook
6. Backend processes notification:
   - Transforms data
   - Checks alert thresholds
   - Pushes to SSE subscribers
   - Sends notifications if needed

### 2. Real-time Update Flow

```
Orion-LD Entity Update
         │
         ▼
   Subscription Triggered
         │
         ├──────────────┬──────────────┐
         │              │              │
         ▼              ▼              ▼
   QuantumLeap    Backend SSE    Notification
   (Historical)    (Real-time)    (Alerts)
         │              │              │
         └──────────────┴──────────────┘
                        │
                        ▼
                Frontend Updates
```

### 3. User Query Flow

```
Frontend → Backend API → Orion-LD / PostgreSQL → Backend → Frontend
    │           │              │                      │         │
    │      [Auth Check]   [Query Data]           [Format]  [Display]
    │           │              │                      │         │
    └───────────┴──────────────┴──────────────────────┴─────────┘
```

### 4. Subscription Management Flow

```
Backend Startup
      │
      ▼
OrionSubscriptionService
      │
      ├─── Check existing subscriptions
      │
      ├─── Create missing subscriptions
      │         │
      │         ├─── AirQuality entities
      │         ├─── Weather entities
      │         └─── Sensor entities
      │
      └─── Register notification URL
                │
                └─── http://backend:8081/api/notify/ngsi
```

---

## Technology Stack

### Backend Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Language | Java | 21+ |
| Framework | Spring Boot | 3.x |
| Web | Spring WebFlux | - |
| Database | PostgreSQL | 13+ |
| ORM | Hibernate/JPA | - |
| Security | Spring Security | - |
| API Docs | OpenAPI 3.0 | - |
| Build Tool | Maven | 3.6+ |

### Frontend Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Framework | React | 18+ |
| Language | TypeScript | 5+ |
| Styling | Tailwind CSS | 3.x |
| Charts | Recharts | - |
| Maps | Leaflet | - |
| State | React Hooks | - |
| Build Tool | Vite | - |

### FIWARE Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Context Broker | Orion-LD | 1.6.0+ |
| IoT Agent | FIWARE IoT Agent | Latest |
| Time Series | QuantumLeap | Latest |
| Database | TimescaleDB | Latest |

---

## Deployment Architecture

### Development Environment

```
┌─────────────────────────────────────┐
│         Developer Machine            │
│  ┌────────────┐   ┌──────────────┐ │
│  │  Backend   │   │   Frontend   │ │
│  │  (Local)   │   │   (npm dev)  │ │
│  │ :8081      │   │   :5173      │ │
│  └────────────┘   └──────────────┘ │
│                                     │
│  ┌─────────────────────────────┐   │
│  │   Docker Compose            │   │
│  │  - Orion-LD     :1026       │   │
│  │  - PostgreSQL   :5432       │   │
│  │  - QuantumLeap  :8668       │   │
│  │  - IoT Agent    :4041       │   │
│  └─────────────────────────────┘   │
└─────────────────────────────────────┘
```

### Production Environment

```
┌────────────────────────────────────────────┐
│              Cloud/VPS Server               │
│  ┌──────────────────────────────────────┐  │
│  │         Nginx Reverse Proxy           │  │
│  │         (SSL Termination)             │  │
│  │    :80 :443                           │  │
│  └────────┬─────────────────────┬────────┘  │
│           │                     │            │
│  ┌────────▼────────┐   ┌───────▼────────┐  │
│  │  Backend        │   │   Frontend     │  │
│  │  (Container)    │   │   (Static)     │  │
│  └────────┬────────┘   └────────────────┘  │
│           │                                  │
│  ┌────────▼─────────────────────────────┐  │
│  │      Docker Swarm / Kubernetes       │  │
│  │  - Orion-LD (HA)                     │  │
│  │  - PostgreSQL (HA)                   │  │
│  │  - QuantumLeap (HA)                  │  │
│  └──────────────────────────────────────┘  │
│                                             │
│  ┌──────────────────────────────────────┐  │
│  │   Monitoring & Logging               │  │
│  │   - Prometheus                       │  │
│  │   - Grafana                          │  │
│  │   - ELK Stack                        │  │
│  └──────────────────────────────────────┘  │
└────────────────────────────────────────────┘
```

---

## Security Architecture

### Authentication Flow

```
User → Frontend → Backend → Verify → JWT Token
  │        │         │         │         │
  │    [Login]   [Check]   [Generate]  [Store]
  │        │         │         │         │
  │        └─────────┴─────────┴─────────┘
  │                  │
  │            [Subsequent Requests]
  │                  │
  └──────────────────▼
          Authorization: Bearer <token>
```

### Security Layers

1. **Network Security**
   - Docker network isolation
   - Firewall rules
   - SSL/TLS encryption

2. **Application Security**
   - JWT authentication
   - Role-based access control
   - Input validation
   - SQL injection prevention
   - XSS protection

3. **Data Security**
   - Password hashing (BCrypt)
   - Encrypted database connections
   - Secure environment variables
   - API rate limiting

4. **API Security**
   - CORS configuration
   - API key authentication (for IoT)
   - Request signing
   - Token expiration

---

## Performance Considerations

### Scalability

- **Horizontal Scaling:** Add more backend instances behind load balancer
- **Database Replication:** PostgreSQL read replicas
- **Caching:** Redis for frequently accessed data
- **CDN:** Static frontend assets

### Optimization

- **Database Indexes:** On frequently queried fields
- **Connection Pooling:** HikariCP for database connections
- **Async Processing:** WebFlux for non-blocking I/O
- **Query Optimization:** N+1 query prevention

---

## Next Steps

- [[Quick Start Guide](https://claude.ai/chat/Quick-Start-Guide)](Quick-Start-Guide) - Get the system running
- [[Configuration](https://claude.ai/chat/Configuration)](Configuration) - Configure components
- [[API Reference](https://claude.ai/chat/REST-API-Reference)](REST-API-Reference) - Explore APIs
- [[Deployment](https://claude.ai/chat/Production-Setup)](Production-Setup) - Deploy to production

---

## Related Documentation

- [[FIWARE Orion-LD Documentation](https://fiware-orion.readthedocs.io/)](https://fiware-orion.readthedocs.io/)
- [[NGSI-LD Specification](https://www.etsi.org/deliver/etsi_gs/CIM/001_099/009/01.08.01_60/gs_CIM009v010801p.pdf)](https://www.etsi.org/deliver/etsi_gs/CIM/001_099/009/01.08.01_60/gs_CIM009v010801p.pdf)
- [[Spring Boot Documentation](https://docs.spring.io/spring-boot/)](https://docs.spring.io/spring-boot/)