<html>
<body>
<!--StartFragment--><html><head></head><body><h1>REST API Reference</h1>
<p>Complete API reference for Smart Air NGSI-LD Backend.</p>
<p><strong>Base URL:</strong> <code>http://localhost:8081</code><br>
<strong>API Version:</strong> 1.0.0<br>
<strong>Authentication:</strong> JWT Bearer Token (where required)</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#authentication">Authentication</a></li>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#open-data-api">Open Data API</a></li>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#sse-server-sent-events">SSE (Server-Sent Events)</a></li>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#resident-management">Resident Management</a></li>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#subscription-management">Subscription Management</a></li>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#admin-api">Admin API</a></li>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#health--monitoring">Health &amp; Monitoring</a></li>
<li><a href="https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#error-codes">Error Codes</a></li>
</ul>
<hr>
<h2>Authentication</h2>
<h3>Register New User</h3>
<p>Create a new user account.</p>
<p><strong>Endpoint:</strong> <code>POST /api/auth/register</code><br>
<strong>Authentication:</strong> None<br>
<strong>Content-Type:</strong> <code>application/json</code></p>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "password": "SecurePass123!"
}
</code></pre>
<p><strong>Response:</strong> <code>201 Created</code></p>
<pre><code class="language-json">{
  "id": 1,
  "name": "John Doe",
  "email": "john.doe@example.com",
  "createdAt": "2024-12-02T10:30:00Z"
}
</code></pre>
<p><strong>Validation Rules:</strong></p>
<ul>
<li><code>name</code>: 2-100 characters</li>
<li><code>email</code>: Valid email format, unique</li>
<li><code>password</code>: Min 8 characters, at least 1 uppercase, 1 lowercase, 1 number</li>
</ul>
<p><strong>Error Responses:</strong></p>
<pre><code class="language-json">// 400 Bad Request - Invalid input
{
  "error": "VALIDATION_ERROR",
  "message": "Password must contain at least one uppercase letter"
}

// 409 Conflict - Email already exists
{
  "error": "EMAIL_ALREADY_EXISTS",
  "message": "User with this email already exists"
}
</code></pre>
<hr>
<h3>Login</h3>
<p>Authenticate and receive JWT token.</p>
<p><strong>Endpoint:</strong> <code>POST /api/auth/login</code><br>
<strong>Authentication:</strong> None<br>
<strong>Content-Type:</strong> <code>application/json</code></p>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "email": "john.doe@example.com",
  "password": "SecurePass123!"
}
</code></pre>
<p><strong>Response:</strong> <code>200 OK</code></p>
<pre><code class="language-json">{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "expiresIn": 86400,
  "expiresAt": "2024-12-03T10:30:00Z",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john.doe@example.com",
    "roles": ["USER"]
  }
}
</code></pre>
<p><strong>Error Responses:</strong></p>
<pre><code class="language-json">// 401 Unauthorized - Invalid credentials
{
  "error": "INVALID_CREDENTIALS",
  "message": "Invalid email or password"
}

// 403 Forbidden - Account disabled
{
  "error": "ACCOUNT_DISABLED",
  "message": "Your account has been disabled"
}
</code></pre>
<p><strong>Using the Token:</strong></p>
<p>For all protected endpoints, include the token in the Authorization header:</p>
<pre><code class="language-bash">curl -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
     http://localhost:8081/api/residents/me
</code></pre>
<hr>
<h2>Open Data API</h2>
<p>Public endpoints for accessing environmental data without authentication.</p>
<h3>Get Latest Weather Data</h3>
<p>Retrieve the most recent weather observations.</p>
<p><strong>Endpoint:</strong> <code>GET /api/open/weather/latest</code><br>
<strong>Authentication:</strong> None</p>
<p><strong>Query Parameters:</strong></p>
<ul>
<li><code>district</code> (optional): Filter by district name (e.g., "HoanKiem")</li>
<li><code>limit</code> (optional): Max number of results (default: 10, max: 100)</li>
</ul>
<p><strong>Example Request:</strong></p>
<pre><code class="language-bash">GET /api/open/weather/latest?district=HoanKiem&amp;limit=5
</code></pre>
<p><strong>Response:</strong> <code>200 OK</code></p>
<pre><code class="language-json">[
  {
    "id": "urn:ngsi-ld:WeatherObserved:HoanKiem:001",
    "type": "WeatherObserved",
    "district": "HoanKiem",
    "temperature": 28.5,
    "humidity": 65.2,
    "pressure": 1013.25,
    "windSpeed": 12.5,
    "windDirection": 180,
    "location": {
      "type": "Point",
      "coordinates": [105.8542, 21.0285]
    },
    "timestamp": "2024-12-02T10:30:00Z",
    "observedAt": "2024-12-02T10:30:00Z"
  }
]
</code></pre>
<hr>
<h3>Get Latest Air Quality Data</h3>
<p>Retrieve the most recent air quality observations.</p>
<p><strong>Endpoint:</strong> <code>GET /api/open/airquality/latest</code><br>
<strong>Authentication:</strong> None</p>
<p><strong>Query Parameters:</strong></p>
<ul>
<li><code>district</code> (optional): Filter by district name</li>
<li><code>limit</code> (optional): Max number of results (default: 10, max: 100)</li>
</ul>
<p><strong>Example Request:</strong></p>
<pre><code class="language-bash">GET /api/open/airquality/latest?district=CauGiay&amp;limit=5
</code></pre>
<p><strong>Response:</strong> <code>200 OK</code></p>
<pre><code class="language-json">[
  {
    "id": "urn:ngsi-ld:AirQualityObserved:CauGiay:001",
    "type": "AirQualityObserved",
    "district": "CauGiay",
    "pm25": 35.5,
    "pm10": 52.3,
    "co2": 420,
    "no2": 25.5,
    "so2": 12.3,
    "aqi": 85,
    "aqiLevel": "Moderate",
    "location": {
      "type": "Point",
      "coordinates": [105.7938, 21.0333]
    },
    "timestamp": "2024-12-02T10:30:00Z",
    "observedAt": "2024-12-02T10:30:00Z"
  }
]
</code></pre>
<p><strong>AQI Levels:</strong></p>
<ul>
<li><code>Good</code>: AQI 0-50</li>
<li><code>Moderate</code>: AQI 51-100</li>
<li><code>Unhealthy for Sensitive Groups</code>: AQI 101-150</li>
<li><code>Unhealthy</code>: AQI 151-200</li>
<li><code>Very Unhealthy</code>: AQI 201-300</li>
<li><code>Hazardous</code>: AQI 301+</li>
</ul>
<hr>
<h3>Get Platforms</h3>
<p>Retrieve list of monitoring platforms/stations.</p>
<p><strong>Endpoint:</strong> <code>GET /api/open/platforms</code><br>
<strong>Authentication:</strong> None</p>
<p><strong>Response:</strong> <code>200 OK</code></p>
<pre><code class="language-json">[
  {
    "id": "platform-001",
    "name": "Hoan Kiem Station",
    "type": "fixed",
    "district": "HoanKiem",
    "location": {
      "type": "Point",
      "coordinates": [105.8542, 21.0285]
    },
    "sensors": [
      {
        "id": "sensor-pm25-001",
        "type": "PM2.5",
        "status": "active"
      },
      {
        "id": "sensor-temp-001",
        "type": "Temperature",
        "status": "active"
      }
    ],
    "status": "active",
    "lastUpdate": "2024-12-02T10:30:00Z"
  }
]
</code></pre>
<hr>
<h3>Get Districts</h3>
<p>Retrieve list of districts with monitoring coverage.</p>
<p><strong>Endpoint:</strong> <code>GET /api/open/districts</code><br>
<strong>Authentication:</strong> None</p>
<p><strong>Response:</strong> <code>200 OK</code></p>
<pre><code class="language-json">[
  {
    "name": "HoanKiem",
    "displayName": "Hoàn Kiếm",
    "platformCount": 5,
    "coverage": "full",
    "bounds": {
      "type": "Polygon",
      "coordinates": [[[105.84, 21.02], [105.86, 21.02], ...]]
    }
  },
  {
    "name": "CauGiay",
    "displayName": "Cầu Giấy",
    "platformCount": 3,
    "coverage": "partial",
    "bounds": {
      "type": "Polygon",
      "coordinates": [[[105.79, 21.03], [105.81, 21.03], ...]]
    }
  }
]
</code></pre>
<hr>
<h2>SSE (Server-Sent Events)</h2>
<p>Real-time data streaming endpoints using Server-Sent Events.</p>
<h3>Subscribe to Air Quality Alerts</h3>
<p>Receive real-time air quality alerts when thresholds are exceeded.</p>
<p><strong>Endpoint:</strong> <code>GET /api/sse/airquality/alerts</code><br>
<strong>Authentication:</strong> None<br>
<strong>Content-Type:</strong> <code>text/event-stream</code></p>
<p><strong>Example Request:</strong></p>
<pre><code class="language-bash">curl -N http://localhost:8081/api/sse/airquality/alerts
</code></pre>
<p><strong>Response Stream:</strong></p>
<pre><code>event: connected
data: {"message":"Connected to air quality alerts stream"}

event: airquality-alert
data: {"district":"CauGiay","pm25":45.5,"pm10":62.3,"aqi":120,"level":"Unhealthy for Sensitive Groups","timestamp":"2024-12-02T10:30:00Z"}

event: airquality-alert
data: {"district":"HoanKiem","pm25":38.2,"pm10":55.1,"aqi":105,"level":"Unhealthy for Sensitive Groups","timestamp":"2024-12-02T10:31:00Z"}
</code></pre>
<p><strong>JavaScript Example:</strong></p>
<pre><code class="language-javascript">const eventSource = new EventSource('http://localhost:8081/api/sse/airquality/alerts');

eventSource.addEventListener('airquality-alert', (event) =&gt; {
  const data = JSON.parse(event.data);
  console.log(`Alert for ${data.district}: PM2.5 = ${data.pm25}`);
});

eventSource.onerror = (error) =&gt; {
  console.error('SSE Error:', error);
};
</code></pre>
<hr>
<h3>Subscribe to Weather Updates by District</h3>
<p>Receive real-time weather updates for a specific district.</p>
<p><strong>Endpoint:</strong> <code>GET /api/sse/weather/{district}</code><br>
<strong>Authentication:</strong> None<br>
<strong>Path Parameters:</strong></p>
<ul>
<li><code>district</code>: District name (e.g., "HoanKiem")</li>
</ul>
<p><strong>Example Request:</strong></p>
<pre><code class="language-bash">curl -N http://localhost:8081/api/sse/weather/HoanKiem
</code></pre>
<p><strong>Response Stream:</strong></p>
<pre><code>event: connected
data: {"message":"Connected to weather stream for HoanKiem"}

event: weather-update
data: {"district":"HoanKiem","temperature":28.5,"humidity":65.2,"pressure":1013.25,"timestamp":"2024-12-02T10:30:00Z"}

event: weather-update
data: {"district":"HoanKiem","temperature":28.7,"humidity":64.8,"pressure":1013.30,"timestamp":"2024-12-02T10:31:00Z"}
</code></pre>
<hr>
<h3>Subscribe to Air Quality Updates by District</h3>
<p>Receive real-time air quality updates for a specific district.</p>
<p><strong>Endpoint:</strong> <code>GET /api/sse/airquality/{district}</code><br>
<strong>Authentication:</strong> None</p>
<p><strong>Example Request:</strong></p>
<pre><code class="language-bash">curl -N http://localhost:8081/api/sse/airquality/CauGiay
</code></pre>
<hr>
<h2>Resident Management</h2>
<p>Protected endpoints for managing resident profiles and preferences.</p>
<h3>Get Current User Profile</h3>
<p>Retrieve the authenticated user's resident profile.</p>
<p><strong>Endpoint:</strong> <code>GET /api/residents/me</code><br>
<strong>Authentication:</strong> Required (JWT)</p>
<p><strong>Response:</strong> <code>200 OK</code></p>
<pre><code class="language-json">{
  "id": 123,
  "userId": 1,
  "name": "John Doe",
  "email": "john.doe@example.com",
  "district": "HoanKiem",
  "stations": [
    "platform-001",
    "platform-002"
  ],
  "notificationSettings": {
    "emailEnabled": true,
    "telegramEnabled": false,
    "blynkEnabled": false,
    "alertThreshold": {
      "pm25": 35.0,
      "aqi": 100
    }
  },
  "createdAt": "2024-11-01T08:00:00Z",
  "updatedAt": "2024-12-01T10:30:00Z"
}
</code></pre>
<hr>
<h3>Update Current User Profile</h3>
<p>Update the authenticated user's resident profile.</p>
<p><strong>Endpoint:</strong> <code>PUT /api/residents/me</code><br>
<strong>Authentication:</strong> Required (JWT)<br>
<strong>Content-Type:</strong> <code>application/json</code></p>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "name": "John Smith",
  "district": "CauGiay",
  "stations": ["platform-003"],
  "notificationSettings": {
    "emailEnabled": true,
    "telegramEnabled": true,
    "alertThreshold": {
      "pm25": 25.0,
      "aqi": 80
    }
  }
}
</code></pre>
<p><strong>Response:</strong> <code>200 OK</code></p>
<pre><code class="language-json">{
  "id": 123,
  "name": "John Smith",
  "district": "CauGiay",
  "stations": ["platform-003"],
  "updatedAt": "2024-12-02T10:35:00Z"
}
</code></pre>
<hr>
<h2>Subscription Management</h2>
<p>Manage NGSI-LD subscriptions with Orion-LD.</p>
<h3>Create Subscription</h3>
<p>Create a new subscription in Orion-LD for receiving notifications.</p>
<p><strong>Endpoint:</strong> <code>POST /api/subscriptions/create</code><br>
<strong>Authentication:</strong> Required (JWT, Admin role)<br>
<strong>Content-Type:</strong> <code>application/json</code></p>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "type": "AirQuality",
  "district": "HoanKiem",
  "notificationUrl": "http://backend:8081/api/notify/ngsi",
  "throttling": 5,
  "description": "Air quality monitoring for Hoan Kiem district"
}
</code></pre>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>type</code>: Entity type ("AirQuality", "Weather", "Sensor")</li>
<li><code>district</code> (optional): Filter by district</li>
<li><code>notificationUrl</code>: Callback URL for notifications</li>
<li><code>throttling</code> (optional): Minimum seconds between notifications</li>
<li><code>description</code> (optional): Human-readable description</li>
</ul>
<p><strong>Response:</strong> <code>201 Created</code></p>
<pre><code class="language-json">{
  "subscriptionId": "urn:ngsi-ld:Subscription:airquality-hoankiem-001",
  "status": "active",
  "createdAt": "2024-12-02T10:40:00Z"
}
</code></pre>
<hr>
<h3>List Subscriptions</h3>
<p>Retrieve all active subscriptions.</p>
<p><strong>Endpoint:</strong> <code>GET /api/subscriptions/list</code><br>
<strong>Authentication:</strong> Required (JWT, Admin role)</p>
<p><strong>Response:</strong> <code>200 OK</code></p>
<pre><code class="language-json">[
  {
    "id": "urn:ngsi-ld:Subscription:airquality-hoankiem-001",
    "type": "AirQuality",
    "district": "HoanKiem",
    "status": "active",
    "notificationUrl": "http://backend:8081/api/notify/ngsi",
    "createdAt": "2024-12-02T10:40:00Z",
    "lastNotification": "2024-12-02T11:00:00Z"
  }
]
</code></pre>
<hr>
<h2>Admin API</h2>
<p>Administrative endpoints (requires Admin role).</p>
<h3>List All Residents</h3>
<p><strong>Endpoint:</strong> <code>GET /api/admin/residents</code><br>
<strong>Authentication:</strong> Required (JWT, Admin role)</p>
<p><strong>Query Parameters:</strong></p>
<ul>
<li><code>page</code> (optional): Page number (default: 0)</li>
<li><code>size</code> (optional): Page size (default: 20)</li>
<li><code>district</code> (optional): Filter by district</li>
</ul>
<p><strong>Response:</strong> <code>200 OK</code></p>
<pre><code class="language-json">{
  "content": [...],
  "totalElements": 150,
  "totalPages": 8,
  "page": 0,
  "size": 20
}
</code></pre>
<hr>
<h3>Create Resident (Admin)</h3>
<p><strong>Endpoint:</strong> <code>POST /api/admin/residents</code><br>
<strong>Authentication:</strong> Required (JWT, Admin role)</p>
<hr>
<h2>Health &amp; Monitoring</h2>
<h3>Health Check</h3>
<p><strong>Endpoint:</strong> <code>GET /actuator/health</code><br>
<strong>Authentication:</strong> None</p>
<p><strong>Response:</strong> <code>200 OK</code></p>
<pre><code class="language-json">{
  "status": "UP",
  "components": {
    "db": {
      "status": "UP",
      "details": {
        "database": "PostgreSQL",
        "validationQuery": "isValid()"
      }
    },
    "diskSpace": {
      "status": "UP",
      "details": {
        "total": 107374182400,
        "free": 53687091200,
        "threshold": 10485760
      }
    }
  }
}
</code></pre>
<hr>
<h3>API Info</h3>
<p><strong>Endpoint:</strong> <code>GET /api/health</code><br>
<strong>Authentication:</strong> None</p>
<p><strong>Response:</strong> <code>200 OK</code></p>
<pre><code class="language-json">{
  "service": "Smart Air Backend",
  "version": "1.0.0",
  "status": "healthy",
  "timestamp": "2024-12-02T10:45:00Z"
}
</code></pre>
<hr>
<h2>Error Codes</h2>

HTTP Status | Error Code | Description
-- | -- | --
400 | VALIDATION_ERROR | Invalid request data
401 | UNAUTHORIZED | Missing or invalid token
403 | FORBIDDEN | Insufficient permissions
404 | NOT_FOUND | Resource not found
409 | CONFLICT | Resource already exists
429 | RATE_LIMIT_EXCEEDED | Too many requests
500 | INTERNAL_ERROR | Server error
503 | SERVICE_UNAVAILABLE | Service temporarily unavailable


<p><strong>Error Response Format:</strong></p>
<pre><code class="language-json">{
  "error": "ERROR_CODE",
  "message": "Human-readable error message",
  "timestamp": "2024-12-02T10:50:00Z",
  "path": "/api/residents/me"
}
</code></pre>
<hr>
<h2>Rate Limiting</h2>
<p>Public endpoints are rate-limited:</p>
<ul>
<li><strong>Open Data API:</strong> 100 requests/minute per IP</li>
<li><strong>Authentication:</strong> 10 requests/minute per IP</li>
<li><strong>SSE:</strong> 5 connections per IP</li>
</ul>
<hr>
<h2>Next Steps</h2>
<ul>
<li><a href="https://claude.ai/chat/Quick-Start-Guide">Quick Start Guide</a> - Get started</li>
<li><a href="https://claude.ai/chat/Authentication-Authorization">Authentication Guide</a> - Detailed auth info</li>
<li><a href="https://claude.ai/chat/SSE-Implementation">SSE Implementation</a> - Real-time streaming guide</li>
<li><a href="https://claude.ai/chat/Real-time-Data-Handling">Frontend Integration</a> - Integrate with frontend</li>
</ul>
<hr>
<p><strong>Interactive API Documentation:</strong> http://localhost:8081/swagger-ui.html</p></body></html><!--EndFragment-->
</body>
</html># REST API Reference

Complete API reference for Smart Air NGSI-LD Backend.

**Base URL:** `http://localhost:8081`  
**API Version:** 1.0.0  
**Authentication:** JWT Bearer Token (where required)

---

## Table of Contents

- [[Authentication](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#authentication)](#authentication)
- [[Open Data API](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#open-data-api)](#open-data-api)
- [[SSE (Server-Sent Events)](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#sse-server-sent-events)](#sse-server-sent-events)
- [[Resident Management](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#resident-management)](#resident-management)
- [[Subscription Management](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#subscription-management)](#subscription-management)
- [[Admin API](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#admin-api)](#admin-api)
- [[Health & Monitoring](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#health--monitoring)](#health--monitoring)
- [[Error Codes](https://claude.ai/chat/035f9401-65f4-4ef0-8409-ea569b4861be#error-codes)](#error-codes)

---

## Authentication

### Register New User

Create a new user account.

**Endpoint:** `POST /api/auth/register`  
**Authentication:** None  
**Content-Type:** `application/json`

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "password": "SecurePass123!"
}
```

**Response:** `201 Created`
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john.doe@example.com",
  "createdAt": "2024-12-02T10:30:00Z"
}
```

**Validation Rules:**
- `name`: 2-100 characters
- `email`: Valid email format, unique
- `password`: Min 8 characters, at least 1 uppercase, 1 lowercase, 1 number

**Error Responses:**
```json
// 400 Bad Request - Invalid input
{
  "error": "VALIDATION_ERROR",
  "message": "Password must contain at least one uppercase letter"
}

// 409 Conflict - Email already exists
{
  "error": "EMAIL_ALREADY_EXISTS",
  "message": "User with this email already exists"
}
```

---

### Login

Authenticate and receive JWT token.

**Endpoint:** `POST /api/auth/login`  
**Authentication:** None  
**Content-Type:** `application/json`

**Request Body:**
```json
{
  "email": "john.doe@example.com",
  "password": "SecurePass123!"
}
```

**Response:** `200 OK`
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "expiresIn": 86400,
  "expiresAt": "2024-12-03T10:30:00Z",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john.doe@example.com",
    "roles": ["USER"]
  }
}
```

**Error Responses:**
```json
// 401 Unauthorized - Invalid credentials
{
  "error": "INVALID_CREDENTIALS",
  "message": "Invalid email or password"
}

// 403 Forbidden - Account disabled
{
  "error": "ACCOUNT_DISABLED",
  "message": "Your account has been disabled"
}
```

**Using the Token:**

For all protected endpoints, include the token in the Authorization header:

```bash
curl -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
     http://localhost:8081/api/residents/me
```

---

## Open Data API

Public endpoints for accessing environmental data without authentication.

### Get Latest Weather Data

Retrieve the most recent weather observations.

**Endpoint:** `GET /api/open/weather/latest`  
**Authentication:** None

**Query Parameters:**
- `district` (optional): Filter by district name (e.g., "HoanKiem")
- `limit` (optional): Max number of results (default: 10, max: 100)

**Example Request:**
```bash
GET /api/open/weather/latest?district=HoanKiem&limit=5
```

**Response:** `200 OK`
```json
[
  {
    "id": "urn:ngsi-ld:WeatherObserved:HoanKiem:001",
    "type": "WeatherObserved",
    "district": "HoanKiem",
    "temperature": 28.5,
    "humidity": 65.2,
    "pressure": 1013.25,
    "windSpeed": 12.5,
    "windDirection": 180,
    "location": {
      "type": "Point",
      "coordinates": [105.8542, 21.0285]
    },
    "timestamp": "2024-12-02T10:30:00Z",
    "observedAt": "2024-12-02T10:30:00Z"
  }
]
```

---

### Get Latest Air Quality Data

Retrieve the most recent air quality observations.

**Endpoint:** `GET /api/open/airquality/latest`  
**Authentication:** None

**Query Parameters:**
- `district` (optional): Filter by district name
- `limit` (optional): Max number of results (default: 10, max: 100)

**Example Request:**
```bash
GET /api/open/airquality/latest?district=CauGiay&limit=5
```

**Response:** `200 OK`
```json
[
  {
    "id": "urn:ngsi-ld:AirQualityObserved:CauGiay:001",
    "type": "AirQualityObserved",
    "district": "CauGiay",
    "pm25": 35.5,
    "pm10": 52.3,
    "co2": 420,
    "no2": 25.5,
    "so2": 12.3,
    "aqi": 85,
    "aqiLevel": "Moderate",
    "location": {
      "type": "Point",
      "coordinates": [105.7938, 21.0333]
    },
    "timestamp": "2024-12-02T10:30:00Z",
    "observedAt": "2024-12-02T10:30:00Z"
  }
]
```

**AQI Levels:**
- `Good`: AQI 0-50
- `Moderate`: AQI 51-100
- `Unhealthy for Sensitive Groups`: AQI 101-150
- `Unhealthy`: AQI 151-200
- `Very Unhealthy`: AQI 201-300
- `Hazardous`: AQI 301+

---

### Get Platforms

Retrieve list of monitoring platforms/stations.

**Endpoint:** `GET /api/open/platforms`  
**Authentication:** None

**Response:** `200 OK`
```json
[
  {
    "id": "platform-001",
    "name": "Hoan Kiem Station",
    "type": "fixed",
    "district": "HoanKiem",
    "location": {
      "type": "Point",
      "coordinates": [105.8542, 21.0285]
    },
    "sensors": [
      {
        "id": "sensor-pm25-001",
        "type": "PM2.5",
        "status": "active"
      },
      {
        "id": "sensor-temp-001",
        "type": "Temperature",
        "status": "active"
      }
    ],
    "status": "active",
    "lastUpdate": "2024-12-02T10:30:00Z"
  }
]
```

---

### Get Districts

Retrieve list of districts with monitoring coverage.

**Endpoint:** `GET /api/open/districts`  
**Authentication:** None

**Response:** `200 OK`
```json
[
  {
    "name": "HoanKiem",
    "displayName": "Hoàn Kiếm",
    "platformCount": 5,
    "coverage": "full",
    "bounds": {
      "type": "Polygon",
      "coordinates": [[[105.84, 21.02], [105.86, 21.02], ...]]
    }
  },
  {
    "name": "CauGiay",
    "displayName": "Cầu Giấy",
    "platformCount": 3,
    "coverage": "partial",
    "bounds": {
      "type": "Polygon",
      "coordinates": [[[105.79, 21.03], [105.81, 21.03], ...]]
    }
  }
]
```

---

## SSE (Server-Sent Events)

Real-time data streaming endpoints using Server-Sent Events.

### Subscribe to Air Quality Alerts

Receive real-time air quality alerts when thresholds are exceeded.

**Endpoint:** `GET /api/sse/airquality/alerts`  
**Authentication:** None  
**Content-Type:** `text/event-stream`

**Example Request:**
```bash
curl -N http://localhost:8081/api/sse/airquality/alerts
```

**Response Stream:**
```
event: connected
data: {"message":"Connected to air quality alerts stream"}

event: airquality-alert
data: {"district":"CauGiay","pm25":45.5,"pm10":62.3,"aqi":120,"level":"Unhealthy for Sensitive Groups","timestamp":"2024-12-02T10:30:00Z"}

event: airquality-alert
data: {"district":"HoanKiem","pm25":38.2,"pm10":55.1,"aqi":105,"level":"Unhealthy for Sensitive Groups","timestamp":"2024-12-02T10:31:00Z"}
```

**JavaScript Example:**
```javascript
const eventSource = new EventSource('http://localhost:8081/api/sse/airquality/alerts');

eventSource.addEventListener('airquality-alert', (event) => {
  const data = JSON.parse(event.data);
  console.log(`Alert for ${data.district}: PM2.5 = ${data.pm25}`);
});

eventSource.onerror = (error) => {
  console.error('SSE Error:', error);
};
```

---

### Subscribe to Weather Updates by District

Receive real-time weather updates for a specific district.

**Endpoint:** `GET /api/sse/weather/{district}`  
**Authentication:** None  
**Path Parameters:**
- `district`: District name (e.g., "HoanKiem")

**Example Request:**
```bash
curl -N http://localhost:8081/api/sse/weather/HoanKiem
```

**Response Stream:**
```
event: connected
data: {"message":"Connected to weather stream for HoanKiem"}

event: weather-update
data: {"district":"HoanKiem","temperature":28.5,"humidity":65.2,"pressure":1013.25,"timestamp":"2024-12-02T10:30:00Z"}

event: weather-update
data: {"district":"HoanKiem","temperature":28.7,"humidity":64.8,"pressure":1013.30,"timestamp":"2024-12-02T10:31:00Z"}
```

---

### Subscribe to Air Quality Updates by District

Receive real-time air quality updates for a specific district.

**Endpoint:** `GET /api/sse/airquality/{district}`  
**Authentication:** None

**Example Request:**
```bash
curl -N http://localhost:8081/api/sse/airquality/CauGiay
```

---

## Resident Management

Protected endpoints for managing resident profiles and preferences.

### Get Current User Profile

Retrieve the authenticated user's resident profile.

**Endpoint:** `GET /api/residents/me`  
**Authentication:** Required (JWT)

**Response:** `200 OK`
```json
{
  "id": 123,
  "userId": 1,
  "name": "John Doe",
  "email": "john.doe@example.com",
  "district": "HoanKiem",
  "stations": [
    "platform-001",
    "platform-002"
  ],
  "notificationSettings": {
    "emailEnabled": true,
    "telegramEnabled": false,
    "blynkEnabled": false,
    "alertThreshold": {
      "pm25": 35.0,
      "aqi": 100
    }
  },
  "createdAt": "2024-11-01T08:00:00Z",
  "updatedAt": "2024-12-01T10:30:00Z"
}
```

---

### Update Current User Profile

Update the authenticated user's resident profile.

**Endpoint:** `PUT /api/residents/me`  
**Authentication:** Required (JWT)  
**Content-Type:** `application/json`

**Request Body:**
```json
{
  "name": "John Smith",
  "district": "CauGiay",
  "stations": ["platform-003"],
  "notificationSettings": {
    "emailEnabled": true,
    "telegramEnabled": true,
    "alertThreshold": {
      "pm25": 25.0,
      "aqi": 80
    }
  }
}
```

**Response:** `200 OK`
```json
{
  "id": 123,
  "name": "John Smith",
  "district": "CauGiay",
  "stations": ["platform-003"],
  "updatedAt": "2024-12-02T10:35:00Z"
}
```

---

## Subscription Management

Manage NGSI-LD subscriptions with Orion-LD.

### Create Subscription

Create a new subscription in Orion-LD for receiving notifications.

**Endpoint:** `POST /api/subscriptions/create`  
**Authentication:** Required (JWT, Admin role)  
**Content-Type:** `application/json`

**Request Body:**
```json
{
  "type": "AirQuality",
  "district": "HoanKiem",
  "notificationUrl": "http://backend:8081/api/notify/ngsi",
  "throttling": 5,
  "description": "Air quality monitoring for Hoan Kiem district"
}
```

**Parameters:**
- `type`: Entity type ("AirQuality", "Weather", "Sensor")
- `district` (optional): Filter by district
- `notificationUrl`: Callback URL for notifications
- `throttling` (optional): Minimum seconds between notifications
- `description` (optional): Human-readable description

**Response:** `201 Created`
```json
{
  "subscriptionId": "urn:ngsi-ld:Subscription:airquality-hoankiem-001",
  "status": "active",
  "createdAt": "2024-12-02T10:40:00Z"
}
```

---

### List Subscriptions

Retrieve all active subscriptions.

**Endpoint:** `GET /api/subscriptions/list`  
**Authentication:** Required (JWT, Admin role)

**Response:** `200 OK`
```json
[
  {
    "id": "urn:ngsi-ld:Subscription:airquality-hoankiem-001",
    "type": "AirQuality",
    "district": "HoanKiem",
    "status": "active",
    "notificationUrl": "http://backend:8081/api/notify/ngsi",
    "createdAt": "2024-12-02T10:40:00Z",
    "lastNotification": "2024-12-02T11:00:00Z"
  }
]
```

---

## Admin API

Administrative endpoints (requires Admin role).

### List All Residents

**Endpoint:** `GET /api/admin/residents`  
**Authentication:** Required (JWT, Admin role)

**Query Parameters:**
- `page` (optional): Page number (default: 0)
- `size` (optional): Page size (default: 20)
- `district` (optional): Filter by district

**Response:** `200 OK`
```json
{
  "content": [...],
  "totalElements": 150,
  "totalPages": 8,
  "page": 0,
  "size": 20
}
```

---

### Create Resident (Admin)

**Endpoint:** `POST /api/admin/residents`  
**Authentication:** Required (JWT, Admin role)

---

## Health & Monitoring

### Health Check

**Endpoint:** `GET /actuator/health`  
**Authentication:** None

**Response:** `200 OK`
```json
{
  "status": "UP",
  "components": {
    "db": {
      "status": "UP",
      "details": {
        "database": "PostgreSQL",
        "validationQuery": "isValid()"
      }
    },
    "diskSpace": {
      "status": "UP",
      "details": {
        "total": 107374182400,
        "free": 53687091200,
        "threshold": 10485760
      }
    }
  }
}
```

---

### API Info

**Endpoint:** `GET /api/health`  
**Authentication:** None

**Response:** `200 OK`
```json
{
  "service": "Smart Air Backend",
  "version": "1.0.0",
  "status": "healthy",
  "timestamp": "2024-12-02T10:45:00Z"
}
```

---

## Error Codes

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | `VALIDATION_ERROR` | Invalid request data |
| 401 | `UNAUTHORIZED` | Missing or invalid token |
| 403 | `FORBIDDEN` | Insufficient permissions |
| 404 | `NOT_FOUND` | Resource not found |
| 409 | `CONFLICT` | Resource already exists |
| 429 | `RATE_LIMIT_EXCEEDED` | Too many requests |
| 500 | `INTERNAL_ERROR` | Server error |
| 503 | `SERVICE_UNAVAILABLE` | Service temporarily unavailable |

**Error Response Format:**
```json
{
  "error": "ERROR_CODE",
  "message": "Human-readable error message",
  "timestamp": "2024-12-02T10:50:00Z",
  "path": "/api/residents/me"
}
```

---

## Rate Limiting

Public endpoints are rate-limited:
- **Open Data API:** 100 requests/minute per IP
- **Authentication:** 10 requests/minute per IP
- **SSE:** 5 connections per IP

---

## Next Steps

- [[Quick Start Guide](https://claude.ai/chat/Quick-Start-Guide)](Quick-Start-Guide) - Get started
- [[Authentication Guide](https://claude.ai/chat/Authentication-Authorization)](Authentication-Authorization) - Detailed auth info
- [[SSE Implementation](https://claude.ai/chat/SSE-Implementation)](SSE-Implementation) - Real-time streaming guide
- [[Frontend Integration](https://claude.ai/chat/Real-time-Data-Handling)](Real-time-Data-Handling) - Integrate with frontend

---

**Interactive API Documentation:** http://localhost:8081/swagger-ui.html