# Deployment Guide - Blockchain IDS System

## Overview

This guide covers the complete deployment strategy for the enterprise-grade Blockchain-Based Intrusion Detection System across development, staging, and production environments.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      End Users (Web)                         │
└────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    ↓                   ↓
        ┌──────────────────┐    ┌──────────────────┐
        │   CDN (CloudFront│    │  Load Balancer   │
        │   or Cloudflare) │    │  (AWS ALB/NLB)   │
        └──────────────────┘    └──────────────────┘
                    ├─────────────┬─────────────────────┐
                    ↓             ↓                     ↓
        ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
        │ Backend Service  │ │ Backend Service  │ │ Backend Service  │
        │ Instance 1       │ │ Instance 2       │ │ Instance 3       │
        │ (Java Spring)    │ │ (Java Spring)    │ │ (Java Spring)    │
        └──────────────────┘ └──────────────────┘ └──────────────────┘
                    │             │                     │
                    └─────────────┬─────────────────────┘
                                  ↓
        ┌─────────────────────────────────────────────────────────┐
        │         PostgreSQL Database Cluster                      │
        │  (Primary + Read Replicas + Backups)                    │
        └─────────────────────────────────────────────────────────┘
                    │             │
        ┌───────────┴─────────────┴──────────────┐
        ↓                                        ↓
    ┌─────────────┐                      ┌─────────────┐
    │  Redis Cache│                      │ ML Service  │
    │  (Cluster)  │                      │  (FastAPI)  │
    └─────────────┘                      └─────────────┘
        │                                        │
        └────────────────┬───────────────────────┘
                         ↓
            ┌──────────────────────────────┐
            │  Ethereum Nodes (RPC)        │
            │  (Infura / Alchemy)          │
            └──────────────────────────────┘
```

---

## Prerequisites

### Required Tools

- Docker & Docker Compose 20.10+
- Kubernetes 1.24+ (for production)
- Helm 3.x
- Terraform 1.x (for infrastructure as code)
- AWS CLI v2 (if using AWS)
- Git

### AWS Account Setup

Required services:
- EC2 (Kubernetes nodes)
- RDS (PostgreSQL)
- ElastiCache (Redis)
- ECR (Docker registry)
- S3 (backups, logs)
- ALB (Load balancer)
- Route 53 (DNS)
- CloudWatch (Monitoring)

---

## Development Environment

### Local Setup

**1. Clone Repository**
```bash
git clone https://github.com/yourorgs/blockchain-ids.git
cd blockchain-ids
```

**2. Set Environment Variables**
```bash
cp .env.example .env.local
# Edit .env.local with your development settings
```

**3. Start Services with Docker Compose**
```bash
docker-compose -f docker-compose.dev.yml up -d

# Services started:
# - PostgreSQL (localhost:5432)
# - Redis (localhost:6379)
# - Backend (localhost:8080)
# - ML Service (localhost:8000)
# - Frontend (localhost:3000)
```

**4. Initialize Database**
```bash
docker exec ids-backend java -cp /app/lib/* \
  com.ids.migration.Migrator migrate --env dev
```

**5. Seed Test Data**
```bash
./scripts/seed-dev-data.sh
```

**6. Access Services**
- Frontend: http://localhost:3000
- Backend API: http://localhost:8080/api
- ML Service: http://localhost:8000
- Swagger UI: http://localhost:8080/api/docs

---

## Staging Environment

### AWS Deployment via Terraform

**1. Prepare Terraform Variables**
```hcl
# terraform/staging/terraform.tfvars
environment = "staging"
region      = "us-east-1"
instance_type = "t3.large"
db_instance_class = "db.t3.medium"
```

**2. Initialize Terraform**
```bash
cd terraform/staging
terraform init -backend-config="bucket=ids-terraform-state" \
  -backend-config="key=staging/terraform.tfstate"
```

**3. Plan and Apply**
```bash
terraform plan -out=plan.tfplan
terraform apply plan.tfplan
```

**4. Configure Kubernetes Cluster**
```bash
# Update kubeconfig
aws eks update-kubeconfig --region us-east-1 --name ids-staging-cluster

# Verify connection
kubectl cluster-info
```

**5. Create Kubernetes Namespaces**
```bash
kubectl create namespace ids-staging
kubectl label namespace ids-staging environment=staging
```

**6. Deploy with Helm**
```bash
helm repo add ids-charts https://charts.ids.example.com
helm repo update

helm install ids-backend ids-charts/backend \
  -f values-staging.yaml \
  -n ids-staging

helm install ids-ml ids-charts/ml-service \
  -f values-staging.yaml \
  -n ids-staging
```

### Manual Kubernetes Deployment

**1. Build and Push Docker Images**
```bash
# Build backend
docker build -t ids-backend:staging-1.0.0 -f Dockerfile.backend .
docker tag ids-backend:staging-1.0.0 \
  123456789.dkr.ecr.us-east-1.amazonaws.com/ids-backend:staging-1.0.0
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/ids-backend:staging-1.0.0

# Build ML service
docker build -t ids-ml:staging-1.0.0 -f Dockerfile.ml .
docker tag ids-ml:staging-1.0.0 \
  123456789.dkr.ecr.us-east-1.amazonaws.com/ids-ml:staging-1.0.0
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/ids-ml:staging-1.0.0
```

**2. Deploy Backend Service**
```yaml
# k8s/staging/backend-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ids-backend
  namespace: ids-staging
spec:
  replicas: 2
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
        image: 123456789.dkr.ecr.us-east-1.amazonaws.com/ids-backend:staging-1.0.0
        ports:
        - containerPort: 8080
        env:
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: ids-config
              key: db_host
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: ids-secrets
              key: db_user
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
```

**3. Create Kubernetes Service**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: ids-backend
  namespace: ids-staging
spec:
  type: LoadBalancer
  selector:
    app: ids-backend
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
```

**4. Apply Configurations**
```bash
kubectl apply -f k8s/staging/configmap.yaml
kubectl apply -f k8s/staging/secrets.yaml
kubectl apply -f k8s/staging/backend-deployment.yaml
kubectl apply -f k8s/staging/backend-service.yaml
```

---

## Production Environment

### High-Availability Architecture

**1. Multi-Region Deployment**
```bash
# Primary region (us-east-1)
# Failover region (us-west-2)
# Disaster recovery region (eu-west-1)
```

**2. Kubernetes Setup**
```bash
# Create prod cluster with auto-scaling
aws eks create-cluster \
  --name ids-prod-cluster \
  --version 1.28 \
  --role-arn arn:aws:iam::ACCOUNT:role/eks-service-role \
  --resources-config nodeGroups=...
```

**3. Database Replication**
```bash
# Create RDS Multi-AZ PostgreSQL
aws rds create-db-instance \
  --db-instance-identifier ids-prod-db \
  --db-instance-class db.r6g.xlarge \
  --engine postgres \
  --master-username admin \
  --allocated-storage 500 \
  --multi-az \
  --backup-retention-period 30 \
  --enable-cloudwatch-logs-exports postgresql
```

**4. Redis Cluster**
```bash
# Create ElastiCache cluster for caching
aws elasticache create-replication-group \
  --replication-group-description "IDS Cache Cluster" \
  --engine redis \
  --cache-node-type cache.r6g.xlarge \
  --num-cache-clusters 3 \
  --automatic-failover-enabled
```

**5. Load Balancer Configuration**
```bash
# Create Application Load Balancer
aws elbv2 create-load-balancer \
  --name ids-prod-alb \
  --subnets subnet-xxx subnet-yyy subnet-zzz \
  --security-groups sg-xxx \
  --scheme internet-facing \
  --type application
```

### Helm Deployment for Production

```bash
helm install ids-prod ids-charts/ids-system \
  -f values-prod.yaml \
  -n ids-prod \
  --set-string image.tag=1.0.0 \
  --set replicas=5 \
  --set autoscaling.enabled=true \
  --set autoscaling.minReplicas=5 \
  --set autoscaling.maxReplicas=20 \
  --set autoscaling.targetCPUUtilizationPercentage=70
```

### Monitoring and Logging

**1. Prometheus Setup**
```yaml
# prometheus-config.yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
- job_name: 'ids-backend'
  static_configs:
  - targets: ['ids-backend:8080']
    
- job_name: 'ids-ml'
  static_configs:
  - targets: ['ids-ml:8000']
```

**2. Grafana Dashboards**
```bash
# Import dashboards
kubectl apply -f k8s/prod/grafana-dashboards.yaml
```

**3. ELK Stack for Logging**
```bash
# Deploy Elasticsearch, Logstash, Kibana
helm install elasticsearch elastic/elasticsearch -n logging
helm install kibana elastic/kibana -n logging
```

---

## Smart Contract Deployment

### Testnet Deployment (Sepolia)

**1. Deploy Contracts**
```bash
npx hardhat run scripts/deploy.js --network sepolia
```

**2. Verify Contracts**
```bash
npx hardhat verify --network sepolia \
  0xContractAddress "Constructor Args"
```

**3. Test Contract Interactions**
```bash
npx hardhat test --network sepolia
```

### Mainnet Deployment

**1. Pre-Deployment Checklist**
- [ ] Contracts audited by third party
- [ ] Test deployment successful on testnet
- [ ] Sufficient funds for gas
- [ ] Multi-sig wallet setup
- [ ] Rate limiting configured

**2. Deploy with Gnosis Safe**
```bash
# Use multi-sig wallet for mainnet deployment
gnosis-safe-cli --config mainnet-config.json \
  --transaction deploy.json
```

**3. Post-Deployment**
```bash
# Update contract addresses in environment
echo "THREAT_REGISTRY=0x..." >> .env.prod
echo "AUTH_REGISTRY=0x..." >> .env.prod
echo "ACCESS_CONTROL=0x..." >> .env.prod

# Initialize contracts
python scripts/initialize_contracts.py --network mainnet
```

---

## Database Migrations

### Development
```bash
./scripts/migrate.sh --env dev
```

### Staging
```bash
./scripts/migrate.sh --env staging --backup
```

### Production
```bash
./scripts/migrate.sh --env prod --backup --validate

# Rollback if needed
./scripts/migrate-rollback.sh --env prod
```

---

## Security Hardening

### SSL/TLS Certificates

```bash
# Use AWS Certificate Manager
aws acm request-certificate \
  --domain-name ids.example.com \
  --validation-method DNS
```

### Network Security

```yaml
# Security Group Rules
- Type: Ingress
  Protocol: TCP
  Port: 443
  CIDR: 0.0.0.0/0
  
- Type: Ingress
  Protocol: TCP
  Port: 8080
  CIDR: 10.0.0.0/8 (internal only)
  
- Type: Egress
  Protocol: TCP
  Port: 443
  CIDR: 0.0.0.0/0
```

### Secrets Management

```bash
# Store secrets in AWS Secrets Manager
aws secretsmanager create-secret \
  --name ids/prod/db-password \
  --secret-string $(openssl rand -base64 32)

# Reference in Kubernetes
kubectl create secret generic ids-secrets \
  --from-literal=db-user=admin \
  --from-literal=db-password=$(aws secretsmanager get-secret-value \
    --secret-id ids/prod/db-password \
    --query SecretString --output text)
```

---

## Backup & Disaster Recovery

### Database Backups

```bash
# Automated daily backups via RDS
aws rds create-db-snapshot \
  --db-instance-identifier ids-prod-db \
  --db-snapshot-identifier ids-prod-backup-$(date +%Y%m%d)

# Backup retention: 30 days
```

### Disaster Recovery Plan

**RTO (Recovery Time Objective)**: 1 hour
**RPO (Recovery Point Objective)**: 5 minutes

1. **Database Failover**
   - Automatic failover to read replica (< 2 minutes)
   - Data loss: 5 minutes max

2. **Application Recovery**
   - Kubernetes automatically restarts services
   - Health checks monitor service availability
   - ALB routes traffic to healthy instances

3. **Multi-region Failover**
   - Route 53 health checks
   - Automatic DNS failover to secondary region
   - RDS cross-region read replica promotion

---

## Performance Optimization

### Autoscaling Configuration

```yaml
# HPA for Backend
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ids-backend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ids-backend
  minReplicas: 5
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### Caching Strategy

- **Frontend**: CloudFront CDN
- **API responses**: Redis cache (5 min TTL)
- **ML predictions**: In-memory cache
- **Database**: Query result caching

---

## Monitoring & Alerting

### Key Metrics to Monitor

1. **Application Metrics**
   - Request latency (p50, p95, p99)
   - Error rate
   - Threat detection rate
   - Blockchain transaction success rate

2. **Infrastructure Metrics**
   - CPU utilization
   - Memory usage
   - Disk I/O
   - Network throughput

3. **Business Metrics**
   - Threats detected per day
   - Mean time to detection
   - Mean time to verification
   - False positive rate

### Alert Rules

```yaml
- alert: HighLatency
  expr: histogram_quantile(0.95, request_duration_seconds) > 1
  for: 5m
  annotations:
    summary: "API latency above 1 second"

- alert: BackendDown
  expr: up{job="ids-backend"} == 0
  for: 1m
  annotations:
    summary: "Backend service is down"
    
- alert: DatabaseDown
  expr: up{job="postgres"} == 0
  for: 1m
  annotations:
    summary: "Database connection lost"
```

---

## Maintenance Windows

- **Weekly**: Security patches (Tuesday 2 AM UTC)
- **Monthly**: Database optimization (First Sunday 1 AM UTC)
- **Quarterly**: Major version upgrades (Scheduled with stakeholders)

---

## Cost Optimization

### Recommended Configuration by Environment

| Resource | Dev | Staging | Prod |
|----------|-----|---------|------|
| Backend Instances | t3.medium (1) | t3.large (2) | t3.xlarge (5) |
| DB Instance | db.t3.micro | db.t3.medium | db.r6g.xlarge |
| Redis Nodes | 1 | 2 | 3 |
| NAT Gateways | 0 | 1 | 3 |
| Estimated Cost | $300/mo | $1,500/mo | $8,000/mo |

---

## Rollback Procedures

### Application Rollback

```bash
# Revert to previous version
kubectl rollout undo deployment/ids-backend -n ids-prod

# Verify rollback
kubectl rollout history deployment/ids-backend -n ids-prod
```

### Database Rollback

```bash
# Restore from snapshot
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier ids-prod-db-rollback \
  --db-snapshot-identifier ids-prod-backup-20240424
```

---

## Incident Response

1. **Alert Received**: On-call engineer notified
2. **Investigation**: Check logs and metrics
3. **Mitigation**: Scale up, restart services, or failover
4. **Resolution**: Fix root cause
5. **Postmortem**: Document incident and prevention measures

---

## Compliance & Compliance

- GDPR compliance via data encryption and access controls
- SOC 2 audits quarterly
- Security patches applied within 24 hours
- Vulnerability scans weekly
- Penetration testing annually

