# Complete API Specification - Blockchain IDS System

## Base URL

```
Production: https://api.ids.example.com/v1
Staging: https://staging-api.ids.example.com/v1
Development: http://localhost:8080/api
```

## Authentication

All endpoints except `/auth/login` require a Bearer token in the Authorization header:

```
Authorization: Bearer {jwt_token}
```

---

## Authentication Endpoints

### 1. Wallet Login

**Endpoint**: `POST /auth/login`

**Description**: Authenticate user with Ethereum wallet signature

**Request**:
```json
{
  "walletAddress": "0x742d35Cc6634C0532925a3b844Bc9e7595f8F6c0",
  "message": "Sign this message to authenticate",
  "signature": "0x...",
  "nonce": "abc123xyz"
}
```

**Response** (200):
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 900,
  "user": {
    "id": 1,
    "walletAddress": "0x742d35Cc6634C0532925a3b844Bc9e7595f8F6c0",
    "role": "ADMIN",
    "organization": "Security Corp"
  },
  "mfaRequired": true
}
```

**Error Responses**:
- 400: Invalid wallet address
- 401: Signature verification failed
- 429: Too many login attempts

---

### 2. Multi-Factor Authentication

**Endpoint**: `POST /auth/mfa`

**Headers**: `Authorization: Bearer {token}`

**Description**: Verify MFA code (TOTP)

**Request**:
```json
{
  "code": "123456"
}
```

**Response** (200):
```json
{
  "verified": true,
  "sessionToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 3600,
  "message": "MFA verification successful"
}
```

---

### 3. Token Refresh

**Endpoint**: `POST /auth/refresh`

**Headers**: `Authorization: Bearer {refresh_token}`

**Response** (200):
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 900
}
```

---

### 4. Logout

**Endpoint**: `POST /auth/logout`

**Headers**: `Authorization: Bearer {token}`

**Response** (200):
```json
{
  "message": "Logged out successfully"
}
```

---

## Threat Management Endpoints

### 1. Get All Threats

**Endpoint**: `GET /threats`

**Query Parameters**:
- `severity` (optional): critical, high, medium, low
- `verified` (optional): true, false
- `limit` (optional): 1-100, default 50
- `offset` (optional): default 0
- `sortBy` (optional): timestamp, severity, confidence
- `sortOrder` (optional): asc, desc

**Response** (200):
```json
{
  "data": [
    {
      "id": 1,
      "type": "SQL Injection",
      "severity": "critical",
      "sourceIP": "192.168.1.100",
      "timestamp": "2024-04-24T14:32:15Z",
      "confidence": 98.5,
      "verified": true,
      "blockchainTx": "0x...",
      "verifier": "0x742d35...",
      "verifiedAt": "2024-04-24T14:35:22Z"
    }
  ],
  "total": 247,
  "page": 1,
  "pageSize": 50,
  "totalPages": 5
}
```

---

### 2. Get Single Threat

**Endpoint**: `GET /threats/{threatId}`

**Response** (200):
```json
{
  "id": 1,
  "type": "SQL Injection",
  "severity": "critical",
  "sourceIP": "192.168.1.100",
  "timestamp": "2024-04-24T14:32:15Z",
  "confidence": 98.5,
  "verified": true,
  "blockchainTx": "0x...",
  "metadata": {
    "sourcePort": 54321,
    "destPort": 443,
    "protocol": "TCP",
    "payloadSize": 512,
    "mlModelVersion": "v2.1.0"
  }
}
```

---

### 3. Verify Threat

**Endpoint**: `POST /threats/{threatId}/verify`

**Headers**: `Authorization: Bearer {token}` (requires VERIFIER role)

**Request**:
```json
{
  "verified": true,
  "notes": "Confirmed SQL injection attempt",
  "remediationAction": "Block source IP 192.168.1.100"
}
```

**Response** (200):
```json
{
  "id": 1,
  "verified": true,
  "verifier": "0x742d35Cc6634C0532925a3b844Bc9e7595f8F6c0",
  "verifiedAt": "2024-04-24T14:35:22Z",
  "blockchainTx": "0x1234567890abcdef1234567890abcdef12345678",
  "txStatus": "confirmed"
}
```

---

### 4. Get Threat Statistics

**Endpoint**: `GET /threats/stats/summary`

**Query Parameters**:
- `timeWindow` (optional): 1h, 24h, 7d, 30d, default 24h

**Response** (200):
```json
{
  "totalThreats": 247,
  "threatsInWindow": 12,
  "verifiedThreats": 189,
  "unverifiedThreats": 23,
  "bySeverity": {
    "critical": 3,
    "high": 5,
    "medium": 3,
    "low": 1
  },
  "byType": {
    "sqlInjection": 2,
    "ddosAttack": 3,
    "bruteForce": 4,
    "portScan": 2,
    "other": 1
  },
  "averageConfidence": 87.3,
  "detectionRate": {
    "eventsPerMinute": 125.4,
    "threatsPerMinute": 2.8
  }
}
```

---

## Blockchain Endpoints

### 1. Get Blockchain Logs

**Endpoint**: `GET /blockchain/logs`

**Query Parameters**:
- `type` (optional): threat_registered, threat_verified, auth_event, agent_registered
- `status` (optional): confirmed, pending
- `limit` (optional): 1-100, default 50

**Response** (200):
```json
{
  "data": [
    {
      "id": 1,
      "transactionHash": "0x1234567890abcdef1234567890abcdef12345678",
      "type": "threat_verified",
      "timestamp": "2024-04-24T14:35:22Z",
      "status": "confirmed",
      "blockNumber": 19847325,
      "gasUsed": 45230,
      "gasPriceGwei": 50,
      "data": {
        "threatId": 1,
        "verified": true,
        "verifier": "0x742d35..."
      }
    }
  ],
  "total": 156,
  "confirmedCount": 155,
  "pendingCount": 1
}
```

---

### 2. Get Blockchain Status

**Endpoint**: `GET /blockchain/status`

**Response** (200):
```json
{
  "network": "Ethereum Mainnet",
  "chainId": 1,
  "currentBlockNumber": 19847325,
  "lastSyncTime": "2024-04-24T14:35:22Z",
  "connectorStatus": "connected",
  "gasPrice": {
    "standard": 50,
    "fast": 65,
    "instant": 100
  },
  "contractAddresses": {
    "threatRegistry": "0x...",
    "authenticationRegistry": "0x...",
    "accessControl": "0x..."
  },
  "totalTransactions": 156,
  "failedTransactions": 0,
  "averageConfirmationTime": "45s"
}
```

---

### 3. Verify Threat on Blockchain

**Endpoint**: `POST /blockchain/threats/{threatId}/register`

**Headers**: `Authorization: Bearer {token}` (requires ADMIN role)

**Request**:
```json
{
  "gasPrice": 50
}
```

**Response** (202 Accepted):
```json
{
  "transactionHash": "0x...",
  "status": "pending",
  "estimatedConfirmationTime": "45s",
  "estimatedCost": "0.00225 ETH",
  "message": "Transaction submitted to blockchain"
}
```

---

## Analytics Endpoints

### 1. Get Dashboard Metrics

**Endpoint**: `GET /analytics/dashboard`

**Query Parameters**:
- `timeWindow` (optional): 1h, 24h, 7d, 30d, default 24h

**Response** (200):
```json
{
  "threatMetrics": {
    "totalThreats": 247,
    "detectedToday": 12,
    "verifiedThreats": 189,
    "criticalThreats": 3
  },
  "performanceMetrics": {
    "detectionLatency": "45ms",
    "eventsPerMinute": 5847,
    "detectionAccuracy": 96.8,
    "falsePositiveRate": 2.1,
    "systemUptime": "99.94%"
  },
  "mlModelMetrics": {
    "precision": 98.5,
    "recall": 96.2,
    "f1Score": 97.3,
    "modelVersion": "v2.1.0"
  },
  "blockchainMetrics": {
    "totalTransactions": 156,
    "successRate": 100,
    "averageGasUsed": 45230,
    "totalCostETH": 3.245
  },
  "timeSeriesData": {
    "hourly": [...]
  }
}
```

---

### 2. Get Threat Trends

**Endpoint**: `GET /analytics/trends`

**Query Parameters**:
- `timeWindow` (required): 1h, 24h, 7d, 30d
- `granularity` (optional): minute, hour, day

**Response** (200):
```json
{
  "data": [
    {
      "timestamp": "2024-04-24T14:00:00Z",
      "detectedThreats": 8,
      "verifiedThreats": 6,
      "events": 1250,
      "averageConfidence": 87.3
    },
    {
      "timestamp": "2024-04-24T15:00:00Z",
      "detectedThreats": 12,
      "verifiedThreats": 10,
      "events": 1847,
      "averageConfidence": 88.1
    }
  ],
  "summary": {
    "totalDetected": 247,
    "totalVerified": 189,
    "trend": "increasing"
  }
}
```

---

### 3. Get Report

**Endpoint**: `GET /analytics/report`

**Query Parameters**:
- `format` (optional): pdf, json, csv, default json
- `startDate` (required): ISO 8601 date
- `endDate` (required): ISO 8601 date

**Response** (200):
```json
{
  "reportId": "rpt-20240424-001",
  "period": "2024-04-18 to 2024-04-24",
  "generatedAt": "2024-04-24T14:35:22Z",
  "summary": {
    "totalThreats": 247,
    "criticalThreats": 3,
    "highThreats": 5,
    "detectionAccuracy": 96.8,
    "systemUptime": "99.94%"
  },
  "complianceMetrics": {
    "threatVerificationRate": 76.5,
    "blockchainAuditTrail": "Complete",
    "accessControlCompliance": "100%"
  }
}
```

---

## WebSocket Endpoint

### Real-Time Threat Feed

**Endpoint**: `WS /ws/threats`

**Authentication**: Include token as query parameter: `ws://localhost:8080/ws/threats?token={jwt_token}`

**Messages**:

**Server → Client (Threat Detected)**:
```json
{
  "event": "threat_detected",
  "data": {
    "id": 1,
    "type": "DDoS Attempt",
    "severity": "high",
    "sourceIP": "203.0.113.45",
    "timestamp": "2024-04-24T14:32:15Z",
    "confidence": 92.3
  }
}
```

**Server → Client (Metrics Update)**:
```json
{
  "event": "metrics_update",
  "data": {
    "eventsPerMinute": 5847,
    "threatsPerMinute": 2.8,
    "detectionLatency": 45,
    "systemUptime": "99.94%"
  }
}
```

---

## Error Handling

### Error Response Format

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Invalid threat ID format",
    "timestamp": "2024-04-24T14:35:22Z",
    "requestId": "req-20240424-001"
  }
}
```

### HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK - Success |
| 201 | Created - Resource created |
| 202 | Accepted - Async operation accepted |
| 400 | Bad Request - Invalid parameters |
| 401 | Unauthorized - Invalid/missing token |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource not found |
| 429 | Too Many Requests - Rate limited |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

---

## Rate Limiting

All endpoints are rate limited:

**Headers in Response**:
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1682337600
```

**Limits by Role**:
- ADMIN: 10,000 req/min
- VERIFIER: 5,000 req/min
- OPERATOR: 2,000 req/min
- VIEWER: 1,000 req/min

---

## SDK Examples

### JavaScript/TypeScript

```typescript
import { IDSClient } from '@ids/sdk-js';

const client = new IDSClient({
  baseURL: 'https://api.ids.example.com/v1',
  apiKey: 'your-api-key'
});

// Login with wallet
const loginRes = await client.auth.loginWithWallet({
  walletAddress: '0x742d35...',
  signature: '0x...'
});

// Get threats
const threats = await client.threats.list({
  severity: 'high',
  limit: 50
});

// Real-time updates
client.threats.subscribe((threat) => {
  console.log('New threat detected:', threat);
});
```

### Python

```python
from ids_sdk import IDSClient

client = IDSClient(
    base_url='https://api.ids.example.com/v1',
    api_key='your-api-key'
)

# Get threats
threats = client.threats.list(severity='high', limit=50)

# Verify threat
result = client.threats.verify(
    threat_id=1,
    verified=True,
    notes='Confirmed attack'
)
```

---

## Versioning

API version specified in URL path: `/v1/`

Future versions: `/v2/`, `/v3/`, etc.

Backward compatibility maintained within major version.

---

## Documentation

- **Swagger UI**: `/api/docs`
- **ReDoc**: `/api/redoc`
- **OpenAPI JSON**: `/api/openapi.json`

