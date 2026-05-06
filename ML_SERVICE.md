# Python ML Service - Threat Detection Engine

## Overview

The ML service is a FastAPI-based microservice that performs real-time threat detection using ensemble machine learning models. It processes network traffic features and returns confidence scores for threat classification.

---

## Technology Stack

- **Framework**: FastAPI 0.104+
- **ML Libraries**: scikit-learn, XGBoost, TensorFlow
- **Data Processing**: pandas, NumPy, scikit-image
- **Deployment**: Uvicorn, Docker, Kubernetes
- **Monitoring**: MLflow, Prometheus
- **Serialization**: joblib, ONNX

---

## Project Structure

```
ids-ml-service/
├── src/
│   ├── main.py                    # FastAPI app entry point
│   ├── config.py                  # Configuration settings
│   ├── models/
│   │   ├── __init__.py
│   │   ├── model_loader.py        # Load pre-trained models
│   │   ├── ensemble.py            # Ensemble predictor
│   │   └── threat_classifier.py   # Threat classification logic
│   ├── features/
│   │   ├── __init__.py
│   │   ├── extractor.py           # Feature extraction
│   │   ├── preprocessing.py       # Data preprocessing
│   │   └── feature_store.py       # Feature caching
│   ├── training/
│   │   ├── __init__.py
│   │   ├── trainer.py             # Model training pipeline
│   │   ├── evaluation.py          # Model evaluation metrics
│   │   └── datasets.py            # Data loading
│   ├── api/
│   │   ├── __init__.py
│   │   ├── routes.py              # API endpoints
│   │   ├── schemas.py             # Pydantic models
│   │   └── middleware.py          # Request/response middleware
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── logging.py             # Logging configuration
│   │   ├── metrics.py             # Performance metrics
│   │   └── cache.py               # Caching utilities
│   └── health/
│       ├── __init__.py
│       └── checker.py             # Health check logic
├── tests/
│   ├── test_prediction.py
│   ├── test_features.py
│   └── test_api.py
├── scripts/
│   ├── train_model.py
│   ├── evaluate_model.py
│   └── deploy_model.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## API Endpoints

### 1. Single Threat Prediction

```http
POST /predict
Content-Type: application/json

{
  "source_ip": "192.168.1.100",
  "destination_ip": "10.0.0.1",
  "source_port": 54321,
  "destination_port": 443,
  "protocol": "TCP",
  "packet_size": 512,
  "payload_entropy": 7.2,
  "flags": "SYN, ACK",
  "payload_hash": "a3d5f8c2e1b4..."
}

Response: 200 OK
{
  "threat_detected": true,
  "threat_type": "SQL Injection",
  "confidence": 98.5,
  "severity": "critical",
  "risk_score": 9.85,
  "features_used": 24,
  "model_version": "v2.1.0",
  "inference_time_ms": 45
}
```

### 2. Batch Prediction

```http
POST /predict_batch
Content-Type: application/json

{
  "packets": [
    {
      "source_ip": "192.168.1.100",
      "destination_ip": "10.0.0.1",
      ...
    },
    ...
  ]
}

Response: 200 OK
{
  "predictions": [
    {
      "threat_detected": true,
      "threat_type": "SQL Injection",
      "confidence": 98.5,
      ...
    },
    ...
  ],
  "total_threats": 5,
  "total_packets": 50,
  "batch_inference_time_ms": 245
}
```

### 3. Model Status

```http
GET /model/status
Authorization: Bearer {token}

Response: 200 OK
{
  "model_version": "v2.1.0",
  "model_type": "ensemble",
  "trained_at": "2024-04-22T10:30:00Z",
  "accuracy": 96.8,
  "precision": 98.5,
  "recall": 96.2,
  "f1_score": 97.3,
  "last_retrained": "2024-04-22T10:30:00Z",
  "training_samples": 1000000,
  "model_size_mb": 45.2,
  "status": "ready"
}
```

### 4. Model Metrics

```http
GET /metrics/performance
Authorization: Bearer {token}

Response: 200 OK
{
  "last_hour": {
    "predictions": 354620,
    "avg_inference_time_ms": 47.2,
    "threats_detected": 2847,
    "false_positive_rate": 2.1,
    "detection_accuracy": 96.8
  },
  "last_day": {
    "predictions": 8500000,
    "avg_inference_time_ms": 46.8,
    "threats_detected": 68900,
    "false_positive_rate": 2.3,
    "detection_accuracy": 96.5
  }
}
```

### 5. Trigger Retraining

```http
POST /model/retrain
Authorization: Bearer {admin_token}

{
  "reason": "scheduled_daily",
  "retrain_data_window_days": 30
}

Response: 202 Accepted
{
  "job_id": "retrain-20240424-001",
  "status": "queued",
  "estimated_duration_minutes": 120,
  "message": "Model retraining job queued"
}
```

### 6. Health Check

```http
GET /health
Response: 200 OK
{
  "status": "healthy",
  "uptime_seconds": 86400,
  "model_loaded": true,
  "database_connected": true,
  "memory_usage_mb": 1024,
  "prediction_queue_length": 245
}
```

---

## Feature Engineering

### Network Features Extracted

```python
class NetworkFeatureExtractor:
    """Extracts security-relevant features from network packets"""
    
    def extract_features(self, packet: NetworkPacket) -> np.ndarray:
        features = {}
        
        # IP-based features
        features['source_ip_entropy'] = self.entropy(packet.source_ip)
        features['dest_ip_entropy'] = self.entropy(packet.destination_ip)
        features['ip_bytes_ratio'] = self._calculate_ip_ratio()
        
        # Port-based features
        features['source_port'] = packet.source_port
        features['dest_port'] = packet.destination_port
        features['port_entropy'] = self.entropy([packet.source_port, packet.destination_port])
        features['known_port'] = self.is_known_port(packet.destination_port)
        
        # Protocol features
        features['protocol_type'] = self._encode_protocol(packet.protocol)
        features['tcp_flags'] = self._encode_flags(packet.flags)
        
        # Payload features
        features['payload_size'] = packet.payload_size
        features['payload_entropy'] = self._calculate_entropy(packet.payload)
        features['payload_compression_ratio'] = self._compression_ratio(packet.payload)
        
        # Statistical features
        features['packet_rate'] = self._calculate_packet_rate()
        features['bytes_per_second'] = self._calculate_throughput()
        features['inter_packet_delay'] = self._calculate_iat()
        
        # Behavioral features
        features['unusual_flags'] = self._detect_unusual_flags()
        features['syn_flood_score'] = self._calculate_syn_flood()
        features['port_scan_score'] = self._calculate_port_scan()
        
        return np.array(list(features.values()))
```

### Feature Engineering Pipeline

1. **Statistical Features** (8 features)
   - Packet size distribution
   - Entropy measures
   - Protocol distribution

2. **Flow-Based Features** (6 features)
   - Duration, packets, bytes
   - Protocols, flags
   - Connection state

3. **Behavioral Features** (5 features)
   - Port scanning patterns
   - DDoS signatures
   - Anomalous timing

4. **Payload Features** (5 features)
   - Entropy scores
   - Compression ratios
   - Encoding detection

---

## Model Architecture

### Ensemble Model Composition

```python
class EnsemblePredictor:
    """
    Ensemble of 4 models with weighted voting
    """
    def __init__(self):
        self.models = {
            'random_forest': {
                'model': RandomForestClassifier(n_estimators=200, max_depth=15),
                'weight': 0.25
            },
            'xgboost': {
                'model': XGBClassifier(n_estimators=150, max_depth=8),
                'weight': 0.35
            },
            'isolation_forest': {
                'model': IsolationForest(n_estimators=100, contamination=0.01),
                'weight': 0.20
            },
            'neural_network': {
                'model': MLPClassifier(hidden_layer_sizes=(128, 64, 32), max_iter=1000),
                'weight': 0.20
            }
        }
    
    def predict(self, features: np.ndarray) -> Prediction:
        """
        Make prediction using ensemble voting
        """
        predictions = {}
        probabilities = []
        
        for model_name, model_data in self.models.items():
            model = model_data['model']
            weight = model_data['weight']
            
            # Get prediction
            pred = model.predict_proba(features.reshape(1, -1))[0]
            predictions[model_name] = pred
            probabilities.append(pred * weight)
        
        # Weighted ensemble result
        final_pred = np.sum(probabilities, axis=0)
        confidence = np.max(final_pred)
        threat_class = np.argmax(final_pred)
        
        return Prediction(
            threat_detected=confidence > 0.5,
            threat_type=self.classes[threat_class],
            confidence=confidence,
            component_predictions=predictions
        )
```

### Model Training

```python
class ModelTrainer:
    """
    Training pipeline for IDS models
    """
    def train_ensemble(self, data: pd.DataFrame, labels: np.ndarray):
        # Split data
        X_train, X_test, y_train, y_test = train_test_split(
            data, labels, test_size=0.2, random_state=42
        )
        
        # Scale features
        scaler = StandardScaler()
        X_train_scaled = scaler.fit_transform(X_train)
        X_test_scaled = scaler.transform(X_test)
        
        # Train models
        models = {
            'rf': RandomForestClassifier(...),
            'xgb': XGBClassifier(...),
            'iso': IsolationForest(...),
            'nn': MLPClassifier(...)
        }
        
        # Evaluate
        for name, model in models.items():
            model.fit(X_train_scaled, y_train)
            self._evaluate_model(name, model, X_test_scaled, y_test)
        
        # Save ensemble
        joblib.dump(self.ensemble, 'models/ensemble_v2.1.0.pkl')
```

---

## Threat Classification

### Threat Types

```python
THREAT_TYPES = {
    'sql_injection': {
        'severity': 'critical',
        'indicators': ['UNION', 'SELECT', 'DROP', 'INSERT'],
        'feature_importance': [0.35, 0.28, 0.22, 0.15]
    },
    'ddos_attack': {
        'severity': 'high',
        'indicators': ['syn_flood', 'port_unreachable', 'icmp_flood'],
        'feature_importance': [0.40, 0.30, 0.20, 0.10]
    },
    'brute_force': {
        'severity': 'high',
        'indicators': ['repeated_failures', 'password_patterns'],
        'feature_importance': [0.45, 0.35, 0.15, 0.05]
    },
    'port_scan': {
        'severity': 'medium',
        'indicators': ['sequential_ports', 'tcp_syn'],
        'feature_importance': [0.50, 0.30, 0.15, 0.05]
    },
    'privilege_escalation': {
        'severity': 'critical',
        'indicators': ['sudo', 'admin_commands'],
        'feature_importance': [0.40, 0.35, 0.20, 0.05]
    }
}
```

---

## Performance Optimization

### Caching Strategy

```python
class FeatureCache:
    """
    Cache computed features to avoid redundant computation
    """
    def __init__(self, max_size=10000):
        self.cache = OrderedDict()
        self.max_size = max_size
        self.hits = 0
        self.misses = 0
    
    def get(self, packet_hash: str) -> Optional[np.ndarray]:
        if packet_hash in self.cache:
            self.hits += 1
            return self.cache[packet_hash]
        self.misses += 1
        return None
    
    def put(self, packet_hash: str, features: np.ndarray):
        if len(self.cache) >= self.max_size:
            self.cache.popitem(last=False)
        self.cache[packet_hash] = features
```

### Batch Processing

```python
class BatchPredictor:
    """
    Efficient batch prediction for high throughput
    """
    def predict_batch(self, packets: List[NetworkPacket], batch_size=1000):
        predictions = []
        
        for i in range(0, len(packets), batch_size):
            batch = packets[i:i + batch_size]
            features = np.array([self.extract_features(p) for p in batch])
            
            # Vectorized prediction
            batch_preds = self.model.predict_proba(features)
            predictions.extend(batch_preds)
        
        return predictions
```

---

## Deployment Configuration

### requirements.txt

```
fastapi==0.104.1
uvicorn[standard]==0.24.0
pandas==2.0.3
numpy==1.24.3
scikit-learn==1.3.0
xgboost==2.0.0
tensorflow==2.13.0
pydantic==2.3.0
joblib==1.3.0
mlflow==2.7.0
prometheus-client==0.17.1
python-dotenv==1.0.0
aioredis==2.0.1
```

### Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY src/ ./src/
COPY models/ ./models/

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
  CMD python -c "import requests; requests.get('http://localhost:8000/health')"

# Run application
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

### docker-compose.yml

```yaml
version: '3.8'

services:
  ml-service:
    build: .
    ports:
      - "8000:8000"
    environment:
      - LOG_LEVEL=INFO
      - BATCH_SIZE=1000
      - CACHE_SIZE=10000
    volumes:
      - ./models:/app/models
      - ./logs:/app/logs
    restart: unless-stopped
    
  postgres:
    image: postgres:14
    environment:
      - POSTGRES_DB=ids_ml
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

---

## Monitoring & Metrics

### Prometheus Metrics

```python
from prometheus_client import Counter, Histogram, Gauge

prediction_counter = Counter(
    'ids_predictions_total',
    'Total predictions made',
    ['threat_type', 'confidence_level']
)

inference_time = Histogram(
    'ids_inference_duration_seconds',
    'Inference time in seconds',
    buckets=[0.01, 0.05, 0.1, 0.5, 1.0]
)

threats_detected = Gauge(
    'ids_threats_detected',
    'Current threats detected'
)

model_accuracy = Gauge(
    'ids_model_accuracy',
    'Current model accuracy'
)
```

---

## Model Retraining

### Automated Retraining Pipeline

```python
class RetrainingScheduler:
    """
    Automated model retraining and deployment
    """
    async def schedule_retraining(self):
        """
        Daily retraining at 2 AM UTC
        """
        scheduler = AsyncIOScheduler()
        scheduler.add_job(
            self.retrain_models,
            'cron',
            hour=2,
            minute=0,
            id='daily_retrain'
        )
        scheduler.start()
    
    async def retrain_models(self):
        # Fetch recent data
        recent_data = self.data_loader.fetch_recent_threats(days=30)
        
        # Train new models
        new_model = self.trainer.train_ensemble(
            recent_data['features'],
            recent_data['labels']
        )
        
        # Evaluate against current model
        new_metrics = self.evaluator.evaluate(new_model)
        current_metrics = self.evaluator.evaluate(self.current_model)
        
        # Deploy if improved
        if new_metrics['f1_score'] > current_metrics['f1_score']:
            self.deploy_model(new_model)
            self.notify_deployment(new_metrics)
```

---

## Integration with Java Backend

The Java backend calls the ML service via HTTP:

```java
@Service
public class MLServiceClient {
    @Autowired
    private RestTemplate restTemplate;
    
    public MLPredictionResponse predict(NetworkPacket packet) {
        String url = mlServiceUrl + "/predict";
        return restTemplate.postForObject(url, packet, MLPredictionResponse.class);
    }
    
    public List<MLPredictionResponse> predictBatch(List<NetworkPacket> packets) {
        String url = mlServiceUrl + "/predict_batch";
        return restTemplate.postForObject(url, packets, List.class);
    }
}
```

---

## Testing

### Unit Tests

```python
def test_feature_extraction():
    """Test feature extraction consistency"""
    packet = NetworkPacket(...)
    features = extractor.extract_features(packet)
    assert len(features) == 24  # Expected feature count
    assert all(np.isfinite(features))  # No NaN or inf values

def test_model_prediction():
    """Test model prediction on known threats"""
    features = np.array([...])
    prediction = model.predict(features)
    assert 0 <= prediction.confidence <= 1
    assert prediction.threat_type in THREAT_TYPES

def test_api_endpoints():
    """Test FastAPI endpoints"""
    client = TestClient(app)
    response = client.post("/predict", json=test_packet_data)
    assert response.status_code == 200
    assert "threat_detected" in response.json()
```

---

## Production Deployment

1. Train models on historical data
2. Validate on holdout test set
3. Deploy to staging environment
4. Run load tests (10,000 req/sec)
5. Monitor false positive rate
6. Deploy to production with canary rollout
7. Set up automated retraining (daily at 2 AM UTC)
8. Configure monitoring and alerting

---

## Key Performance Targets

- **Latency**: <50ms per prediction (p95)
- **Throughput**: 10,000 predictions/second
- **Accuracy**: >96% on test set
- **False Positive Rate**: <3%
- **Model Size**: <50MB (enables edge deployment)
