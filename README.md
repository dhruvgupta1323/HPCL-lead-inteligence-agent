# HPCL B2B Lead Intelligence Agent - CI/CD Pipeline

Complete CI/CD pipeline setup for deploying the HPCL Lead Intelligence system across multiple environments.

## 🚀 Quick Start

### Prerequisites
- GitHub account (or GitLab/Bitbucket)
- AWS account with appropriate permissions
- Docker installed locally
- kubectl configured for your Kubernetes cluster
- Terraform >= 1.5.0

### Repository Setup

1. **Clone and configure repository:**
```bash
git clone <your-repo-url>
cd hpcl-lead-intelligence

# Copy pipeline files
cp ci-cd-pipeline.yaml .github/workflows/main.yml
cp docker-compose.yml ./
cp k8s-deployment.yaml ./k8s/
cp terraform-main.tf ./terraform/
```

2. **Configure GitHub Secrets:**
Navigate to Settings → Secrets and Variables → Actions, add:
```
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
WHATSAPP_API_KEY
SMS_API_KEY
SLACK_WEBHOOK
CLOUDFRONT_DIST_ID_STAGING
CLOUDFRONT_DIST_ID_PROD
ALB_RULE_ARN
TG_GREEN_ARN
```

3. **Initialize Terraform:**
```bash
cd terraform
terraform init
terraform workspace new staging
terraform workspace new production
```

## 📁 Project Structure

```
hpcl-lead-intelligence/
├── .github/
│   └── workflows/
│       └── main.yml              # Main CI/CD pipeline
├── services/
│   ├── web-intelligence/         # Web scraping & intelligence service
│   │   ├── Dockerfile
│   │   ├── requirements.txt
│   │   └── tests/
│   ├── ml-inference/             # ML product recommendation engine
│   │   ├── Dockerfile
│   │   ├── requirements.txt
│   │   ├── models/
│   │   └── tests/
│   ├── notification-service/     # WhatsApp/SMS/Email notifications
│   │   ├── Dockerfile
│   │   ├── package.json
│   │   └── tests/
│   ├── mobile-pwa/               # Progressive Web App for sales officers
│   │   ├── Dockerfile
│   │   ├── Dockerfile.dev
│   │   └── package.json
│   └── dashboard/                # Executive analytics dashboard
│       ├── Dockerfile
│       └── package.json
├── k8s/                          # Kubernetes manifests
│   ├── deployment.yaml
│   ├── services.yaml
│   └── ingress.yaml
├── terraform/                    # Infrastructure as Code
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── scripts/                      # Deployment & monitoring scripts
├── tests/
│   └── integration/              # Integration tests
└── docker-compose.yml            # Local development environment
```

## 🔄 CI/CD Pipeline Flow

### Branch Strategy

| Branch | Environment | Auto-Deploy | Approval Required |
|--------|-------------|-------------|-------------------|
| `develop` | Staging | ✅ Yes | ❌ No |
| `main` | Production | ✅ Yes | ✅ Yes (GitHub Environment) |
| `feature/*` | - | ❌ No | - |

### Pipeline Stages

```
┌─────────────────────────────────────────────────────────────┐
│ 1. Code Quality & Security                                  │
│    • Linting (flake8, pylint, ESLint)                      │
│    • Code formatting (black, prettier)                      │
│    • Security scanning (Bandit, npm audit)                  │
│    • Dependency vulnerability check (Safety)                │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. Parallel Service Builds                                  │
│    • Web Intelligence (Python/FastAPI)                      │
│    • ML Inference (Python/TensorFlow)                       │
│    • Notification Service (Node.js)                         │
│    • Mobile PWA (React/Vite)                                │
│    • Executive Dashboard (React)                            │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. Testing                                                   │
│    • Unit tests (pytest, Jest)                              │
│    • ML model validation                                    │
│    • Bias & fairness checks                                 │
│    • E2E tests (Playwright)                                 │
│    • Lighthouse performance audit                           │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 4. Integration Tests                                         │
│    • Multi-service integration                              │
│    • Database migration tests                               │
│    • API contract testing                                   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 5. Deployment                                                │
│    STAGING (develop branch):                                │
│    • Deploy to ECS/EKS                                      │
│    • Update CloudFront                                      │
│    • Run smoke tests                                        │
│                                                              │
│    PRODUCTION (main branch):                                │
│    • Blue-Green deployment                                  │
│    • Canary release (10% traffic)                           │
│    • Full rollout after validation                         │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 6. Post-Deployment                                           │
│    • Monitor error rates                                    │
│    • Check ML model metrics                                │
│    • Validate data pipelines                               │
│    • Auto-rollback on failure                              │
└─────────────────────────────────────────────────────────────┘
```

## 🏗️ Local Development

### Start all services:
```bash
# Start infrastructure + all services
docker-compose up -d

# View logs
docker-compose logs -f

# Access services:
# - Web Intelligence API: http://localhost:8001
# - ML Inference API: http://localhost:8002
# - Notification Service: http://localhost:8003
# - Mobile PWA: http://localhost:3000
# - Dashboard: http://localhost:3001
# - API Gateway: http://localhost:8080
```

### Run individual service:
```bash
# Web intelligence only
docker-compose up web-intelligence postgres redis elasticsearch

# With hot reload
cd services/web-intelligence
uvicorn main:app --reload
```

### Run tests locally:
```bash
# All tests
docker-compose run web-intelligence pytest

# With coverage
docker-compose run web-intelligence pytest --cov=. --cov-report=html

# Integration tests
docker-compose -f docker-compose.test.yml up
```

## ☸️ Kubernetes Deployment

### Deploy to cluster:
```bash
# Create namespace
kubectl create namespace hpcl-leads-prod

# Apply secrets
kubectl apply -f k8s/secrets.yaml

# Deploy services
kubectl apply -f k8s-deployment.yaml

# Check status
kubectl get pods -n hpcl-leads-prod
kubectl get services -n hpcl-leads-prod

# View logs
kubectl logs -f deployment/web-intelligence -n hpcl-leads-prod
```

### Scaling:
```bash
# Manual scaling
kubectl scale deployment web-intelligence --replicas=5 -n hpcl-leads-prod

# Auto-scaling is configured via HPA in k8s-deployment.yaml
kubectl get hpa -n hpcl-leads-prod
```

## 🏢 AWS Infrastructure

### Deploy with Terraform:
```bash
cd terraform

# Initialize
terraform init

# Plan changes
terraform plan -var="environment=production"

# Apply
terraform apply -var="environment=production"

# View outputs
terraform output
```

### Infrastructure includes:
- **VPC** with public/private subnets across 3 AZs
- **RDS PostgreSQL** (Multi-AZ in production)
- **ElastiCache Redis** (Clustered in production)
- **ECS Fargate** for container orchestration
- **Application Load Balancer** with SSL/TLS
- **S3 + CloudFront** for PWA hosting
- **ECR** for Docker image registry
- **Secrets Manager** for credentials
- **CloudWatch** for logging & monitoring

## 📊 Monitoring & Observability

### Key Metrics:
- **Pipeline Success Rate**: Target >95%
- **Deployment Frequency**: Daily to main
- **Lead Time**: <30 minutes from commit to production
- **MTTR**: <15 minutes
- **Model Accuracy**: >85% on product recommendations

### Monitoring Tools:
```bash
# CloudWatch Logs Insights query
aws logs tail /ecs/web-intelligence-production --follow

# Check ECS service health
aws ecs describe-services --cluster hpcl-production --services web-intelligence

# View metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/ECS \
  --metric-name CPUUtilization \
  --dimensions Name=ServiceName,Value=web-intelligence \
  --start-time 2024-01-01T00:00:00Z \
  --end-time 2024-01-02T00:00:00Z \
  --period 3600 \
  --statistics Average
```

## 🔐 Security Best Practices

1. **Secrets Management**:
   - All credentials in AWS Secrets Manager or GitHub Secrets
   - Never commit secrets to repository
   - Rotate credentials quarterly

2. **Container Security**:
   - Base images scanned with Trivy
   - Non-root user in containers
   - Read-only root filesystem where possible

3. **Network Security**:
   - Private subnets for application tier
   - Security groups with least privilege
   - TLS/SSL everywhere

4. **Compliance**:
   - Audit logging enabled
   - Encryption at rest and in transit
   - Regular security scans in pipeline

## 🚨 Rollback Procedures

### Automatic Rollback:
The pipeline automatically rolls back if:
- Post-deployment error rate > 5%
- Model confidence < 75%
- Health checks fail

### Manual Rollback:
```bash
# Kubernetes
kubectl rollout undo deployment/web-intelligence -n hpcl-leads-prod

# ECS
aws ecs update-service \
  --cluster hpcl-production \
  --service web-intelligence \
  --task-definition web-intelligence:PREVIOUS_VERSION

# Terraform
terraform apply -var="environment=production" -target=module.ecs
```

## 📝 Environment Variables

### Required for all environments:
```env
DATABASE_URL=postgresql://user:pass@host:5432/dbname
REDIS_URL=redis://host:6379
LOG_LEVEL=INFO
```

### Staging specific:
```env
ENVIRONMENT=staging
DEBUG=true
```

### Production specific:
```env
ENVIRONMENT=production
DEBUG=false
WHATSAPP_API_KEY=<secret>
SMS_API_KEY=<secret>
```

## 🆘 Troubleshooting

### Pipeline failing on tests?
```bash
# Run tests locally first
docker-compose run web-intelligence pytest -v

# Check test coverage
docker-compose run web-intelligence pytest --cov=.
```

### Deployment stuck?
```bash
# Check ECS task status
aws ecs describe-tasks --cluster hpcl-production --tasks <task-id>

# View container logs
aws logs tail /ecs/web-intelligence-production --follow
```

### High error rates after deployment?
```bash
# View recent errors
aws logs filter-pattern "[ERROR]" --log-group /ecs/web-intelligence-production

# Trigger manual rollback
./scripts/rollback.sh production web-intelligence
```

## 📚 Additional Resources

- [GitHub Actions Documentation](https://docs.github.com/actions)
- [AWS ECS Best Practices](https://docs.aws.amazon.com/AmazonECS/latest/bestpracticesguide/)
- [Kubernetes Production Best Practices](https://kubernetes.io/docs/setup/best-practices/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

## 🤝 Contributing

1. Create feature branch: `git checkout -b feature/new-feature`
2. Make changes and test locally
3. Commit: `git commit -m "Add new feature"`
4. Push: `git push origin feature/new-feature`
5. Create Pull Request to `develop`

## 📄 License

Proprietary - HPCL Internal Use Only
