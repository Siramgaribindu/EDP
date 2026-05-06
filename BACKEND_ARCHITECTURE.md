# Blockchain-Based Intrusion Detection System - Backend Architecture

## Overview

The backend is built with **Java Spring Boot** as the primary service, with a **Python FastAPI** microservice for ML operations. This document outlines the complete backend architecture, services, database schema, and API specifications.

---

## Technology Stack

- **Framework**: Spring Boot 3.x with Spring Cloud
- **Language**: Java 17+
- **Build Tool**: Maven / Gradle
- **Database**: PostgreSQL 14+
- **Message Queue**: Kafka / RabbitMQ
- **Blockchain**: Ethereum (ethers.js library)
- **API**: RESTful with WebSocket support
- **Authentication**: JWT + Wallet Signatures

---

## Project Structure

```
blockchain-ids-backend/
├── src/
│   ├── main/
│   │   ├── java/com/ids/
│   │   │   ├── config/
│   │   │   │   ├── SecurityConfig.java
│   │   │   │   ├── WebSocketConfig.java
│   │   │   │   └── BlockchainConfig.java
│   │   │   ├── controller/
│   │   │   │   ├── AuthController.java
│   │   │   │   ├── ThreatController.java
│   │   │   │   ├── BlockchainController.java
│   │   │   │   └── AnalyticsController.java
│   │   │   ├── service/
│   │   │   │   ├── AuthenticationService.java
│   │   │   │   ├── ThreatManagementService.java
│   │   │   │   ├── BlockchainService.java
│   │   │   │   ├── MLService.java
│   │   │   │   ├── EventStreamingService.java
│   │   │   │   └── AuditLogService.java
│   │   │   ├── model/
│   │   │   │   ├── entity/
│   │   │   │   │   ├── User.java
│   │   │   │   │   ├── Threat.java
│   │   │   │   │   ├── AuthenticationLog.java
│   │   │   │   │   ├── BlockchainLog.java
│   │   │   │   │   └── NetworkPacket.java
│   │   │   │   ├── dto/
│   │   │   │   │   ├── AuthRequest.java
│   │   │   │   │   ├── ThreatDTO.java
│   │   │   │   │   ├── VerifyThreatRequest.java
│   │   │   │   │   └── MLPredictionResponse.java
│   │   │   │   └── enum/
│   │   │   │       ├── ThreatSeverity.java
│   │   │   │       ├── UserRole.java
│   │   │   │       └── ThreatType.java
│   │   │   ├── repository/
│   │   │   │   ├── UserRepository.java
│   │   │   │   ├── ThreatRepository.java
│   │   │   │   ├── AuthenticationLogRepository.java
│   │   │   │   └── BlockchainLogRepository.java
│   │   │   ├── security/
│   │   │   │   ├── JwtTokenProvider.java
│   │   │   │   ├── WalletSignatureValidator.java
│   │   │   │   └── CustomAuthenticationProvider.java
│   │   │   ├── websocket/
│   │   │   │   ├── ThreatWebSocketHandler.java
│   │   │   │   └── WebSocketManager.java
│   │   │   └── IdsApplication.java
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-prod.yml
│   │       └── application-dev.yml
│   └── test/
└── pom.xml
```

---

## Database Schema

### Users Table
```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    wallet_address VARCHAR(42) UNIQUE NOT NULL,
    email VARCHAR(255),
    role VARCHAR(50) NOT NULL DEFAULT 'VIEWER',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP,
    is_active BOOLEAN DEFAULT true,
    last_login TIMESTAMP
);

CREATE INDEX idx_users_wallet_address ON users(wallet_address);
```

### Threats Table
```sql
CREATE TABLE threats (
    id BIGSERIAL PRIMARY KEY,
    threat_type VARCHAR(100) NOT NULL,
    severity VARCHAR(20) NOT NULL,
    source_ip INET NOT NULL,
    timestamp TIMESTAMP NOT NULL,
    ml_confidence DECIMAL(5,2) NOT NULL,
    verified BOOLEAN DEFAULT false,
    blockchain_tx_hash VARCHAR(66),
    verifier_id BIGINT REFERENCES users(id),
    verified_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    metadata JSONB
);

CREATE INDEX idx_threats_timestamp ON threats(timestamp DESC);
CREATE INDEX idx_threats_severity ON threats(severity);
CREATE INDEX idx_threats_verified ON threats(verified);
```

### Authentication Logs Table
```sql
CREATE TABLE authentication_logs (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id),
    method VARCHAR(50) NOT NULL,
    success BOOLEAN NOT NULL,
    signature VARCHAR(132),
    nonce VARCHAR(100),
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ip_address INET,
    user_agent TEXT
);

CREATE INDEX idx_auth_logs_user_id ON authentication_logs(user_id);
CREATE INDEX idx_auth_logs_timestamp ON authentication_logs(timestamp DESC);
```

### Blockchain Logs Table
```sql
CREATE TABLE blockchain_logs (
    id BIGSERIAL PRIMARY KEY,
    contract_address VARCHAR(42) NOT NULL,
    function_name VARCHAR(100) NOT NULL,
    params JSONB NOT NULL,
    tx_hash VARCHAR(66) UNIQUE,
    status VARCHAR(20) DEFAULT 'pending',
    gas_used BIGINT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_blockchain_logs_tx_hash ON blockchain_logs(tx_hash);
CREATE INDEX idx_blockchain_logs_status ON blockchain_logs(status);
```

### Network Packets Table
```sql
CREATE TABLE network_packets (
    id BIGSERIAL PRIMARY KEY,
    source_ip INET NOT NULL,
    destination_ip INET NOT NULL,
    source_port INT,
    destination_port INT,
    protocol VARCHAR(20),
    payload_hash VARCHAR(64),
    threat_id BIGINT REFERENCES threats(id),
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_packets_threat_id ON network_packets(threat_id);
```

---

## Core Services

### 1. AuthenticationService
Handles user authentication and wallet verification.

**Key Methods:**
- `authenticateWithWallet(walletAddress: String, signature: String): JwtToken`
- `verifyMFA(userId: Long, mfaCode: String): boolean`
- `validateToken(token: String): TokenClaims`
- `revokeToken(token: String): void`

**Features:**
- Wallet signature verification using ethers.js
- JWT token generation with 15-minute expiration
- Multi-factor authentication (TOTP)
- Rate limiting (max 5 attempts per minute)

### 2. ThreatManagementService
Core threat detection and management logic.

**Key Methods:**
- `detectThreat(packetData: NetworkPacket): ThreatDTO`
- `verifyThreat(threatId: Long, verified: boolean): ThreatDTO`
- `getThreatsByFilter(filter: ThreatFilter): List<ThreatDTO>`
- `aggregateThreats(timeWindow: Duration): AggregationResult`

**Features:**
- Call ML service for threat detection
- Rule-based threat filtering
- DDoS detection
- Rate-based anomaly detection

### 3. BlockchainService
Handles all Ethereum interactions.

**Key Methods:**
- `registerThreat(threat: Threat): String` (returns tx hash)
- `verifyThreat(threatId: Long): String`
- `queryThreatHistory(filter: BlockchainFilter): List<BlockchainEvent>`
- `estimateGasCost(operation: String): BigInteger`

**Features:**
- Contract interaction via ethers.js
- Gas optimization
- Transaction monitoring
- Automatic retry logic
- Event indexing

### 4. MLService (HTTP Client)
Communicates with Python ML service.

**Key Methods:**
- `predictThreat(packetData: byte[]): MLPredictionResponse`
- `predictBatch(packets: List<byte[]>): List<MLPredictionResponse>`
- `getModelMetrics(): ModelMetrics`
- `retrain(): void`

**Implementation:**
```java
@Service
public class MLService {
    private final RestTemplate restTemplate;
    private final MLServiceConfig config;

    public MLPredictionResponse predictThreat(PacketData data) {
        HttpEntity<PacketData> request = new HttpEntity<>(data);
        return restTemplate.postForObject(
            config.getServiceUrl() + "/predict",
            request,
            MLPredictionResponse.class
        );
    }
}
```

### 5. EventStreamingService
Real-time threat feed via WebSocket/Server-Sent Events.

**Key Methods:**
- `broadcastThreat(threat: Threat): void`
- `broadcastMetrics(metrics: SystemMetrics): void`
- `registerClient(clientId: String, handler: WebSocketHandler): void`
- `unregisterClient(clientId: String): void`

**Implementation:**
```java
@Service
public class EventStreamingService {
    private final Map<String, WebSocketSession> sessions;
    private final ObjectMapper objectMapper;

    public void broadcastThreat(Threat threat) {
        ThreatEvent event = new ThreatEvent(threat);
        String message = objectMapper.writeValueAsString(event);
        
        sessions.values().parallelStream()
            .forEach(session -> {
                if (session.isOpen()) {
                    session.sendMessage(new TextMessage(message));
                }
            });
    }
}
```

### 6. AuditLogService
Compliance and forensic logging.

**Key Methods:**
- `logAuthenticationEvent(event: AuthenticationEvent): void`
- `logThreatEvent(event: ThreatEvent): void`
- `generateComplianceReport(period: DateRange): ComplianceReport`

---

## API Endpoints

### Authentication Endpoints

```http
POST /api/auth/login
Content-Type: application/json

{
    "walletAddress": "0x742d35Cc6634C0532925a3b844Bc9e7595f8F6c0",
    "signature": "0x...",
    "nonce": "abc123"
}

Response: 200 OK
{
    "token": "eyJhbGc...",
    "expiresIn": 900,
    "user": {
        "id": 1,
        "walletAddress": "0x742d35Cc6634C0532925a3b844Bc9e7595f8F6c0",
        "role": "ADMIN"
    }
}
```

```http
POST /api/auth/mfa
Content-Type: application/json
Authorization: Bearer {token}

{
    "code": "123456"
}

Response: 200 OK
{
    "verified": true,
    "sessionToken": "eyJhbGc..."
}
```

### Threat Endpoints

```http
GET /api/threats?severity=high&limit=50
Authorization: Bearer {token}

Response: 200 OK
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
            "blockchainTx": "0x..."
        }
    ],
    "total": 247,
    "page": 1
}
```

```http
POST /api/threats/{threatId}/verify
Authorization: Bearer {token}

{
    "verified": true,
    "notes": "Confirmed SQL injection attempt"
}

Response: 200 OK
{
    "id": 1,
    "verified": true,
    "blockchainTx": "0x1234567890abcdef...",
    "verifiedAt": "2024-04-24T14:35:22Z"
}
```

### WebSocket Endpoint

```http
WS /api/ws/threats
Authorization: Bearer {token}

Message (threat detection):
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

### Blockchain Endpoints

```http
GET /api/blockchain/logs?limit=50
Authorization: Bearer {token}

Response: 200 OK
{
    "data": [
        {
            "transactionHash": "0x...",
            "type": "threat_verified",
            "timestamp": "2024-04-24T14:35:22Z",
            "status": "confirmed",
            "gasUsed": "45230"
        }
    ]
}
```

### Analytics Endpoints

```http
GET /api/analytics/metrics
Authorization: Bearer {token}

Response: 200 OK
{
    "detectionLatency": "45ms",
    "eventsPerMinute": 5847,
    "detectionAccuracy": 96.8,
    "falsePositiveRate": 2.1,
    "systemUptime": "99.94%"
}
```

---

## Configuration (application.yml)

```yaml
spring:
  application:
    name: blockchain-ids-backend
  jpa:
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQL10Dialect
        jdbc:
          batch_size: 100
  datasource:
    url: jdbc:postgresql://localhost:5432/ids_db
    username: ${DB_USER}
    password: ${DB_PASSWORD}
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      acks: all
      retries: 3

security:
  jwt:
    secret: ${JWT_SECRET}
    expiration: 900000
    mfa-enabled: true

blockchain:
  network: mainnet
  rpc-url: ${BLOCKCHAIN_RPC_URL}
  contract:
    threat-registry: 0x...
    auth-registry: 0x...
    access-control: 0x...
  gas-price-gwei: 50
  max-gas-limit: 5000000

ml-service:
  url: http://localhost:8000
  timeout: 10000
  retry-attempts: 3

websocket:
  max-connections: 1000
  message-buffer-size: 65536
  idle-timeout: 300000
```

---

## Security Implementation

### JWT Token Structure
```
Header: {
  "alg": "HS256",
  "typ": "JWT"
}

Payload: {
  "sub": "1",
  "walletAddress": "0x742d35...",
  "role": "ADMIN",
  "iat": 1682337135,
  "exp": 1682338035
}
```

### Wallet Signature Verification
```java
public class WalletSignatureValidator {
    public boolean validateSignature(String address, String message, String signature) {
        // Recover public key from signature
        // Verify address matches recovered public key
        // Ensure nonce matches and hasn't expired (60 seconds)
    }
}
```

### Role-Based Access Control
```
ADMIN: Full system access, can verify threats, manage users
VERIFIER: Can verify threats, view all data
OPERATOR: Can view threats, cannot verify
VIEWER: Read-only access to dashboard
```

---

## Deployment

### Docker
```dockerfile
FROM openjdk:17-slim
COPY target/ids-backend-1.0.0.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
EXPOSE 8080
```

### Kubernetes
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ids-backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ids-backend
  template:
    metadata:
      labels:
        app: ids-backend
    spec:
      containers:
      - name: ids-backend
        image: ids-backend:1.0.0
        ports:
        - containerPort: 8080
        env:
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: username
```

---

## Performance Optimization

1. **Connection Pooling**: HikariCP with 20-30 connections
2. **Database Indexing**: Indexes on frequently queried columns
3. **Caching**: Redis cache for ML model predictions
4. **Batch Processing**: Kafka for high-throughput event processing
5. **Async Processing**: CompletableFuture for non-blocking operations
6. **Rate Limiting**: Token bucket algorithm for API endpoints

---

## Monitoring & Metrics

- **Prometheus Metrics**: /actuator/prometheus
- **Health Check**: /actuator/health
- **Database Connections**: Monitored via HikariCP
- **API Response Times**: Tracked per endpoint
- **Threat Detection Latency**: Real-time metrics
- **Blockchain Transaction Success Rate**: Tracked separately

---

## Testing Strategy

- Unit Tests: 85% code coverage
- Integration Tests: Database + Service interaction
- E2E Tests: Full API flow with real blockchain (testnet)
- Load Tests: 10,000 req/sec target

---

## Production Checklist

- [ ] Database backups configured
- [ ] SSL/TLS certificates installed
- [ ] Rate limiting enabled
- [ ] DDoS protection configured
- [ ] Monitoring and alerting active
- [ ] Security audit completed
- [ ] Blockchain testnet verification passed
- [ ] Load testing successful
