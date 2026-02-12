# Infrastructure and Deployment

## Overview

The Lender Portal system is deployed on AWS using a combination of managed services and containerized applications orchestrated through Kubernetes. This document outlines the infrastructure architecture, deployment processes, and operational procedures.

## Cloud Architecture

### AWS Services Used

```mermaid
graph TB
    subgraph "Content Delivery"
        CloudFront[CloudFront<br/>CDN]
        WAF[WAF<br/>Web Firewall]
    end

    subgraph "Compute Layer"
        EKS[Amazon EKS<br/>Kubernetes Cluster]
        Fargate[Fargate<br/>Serverless Containers]
        Lambda[Lambda<br/>Serverless Functions]
    end

    subgraph "API Gateway"
        API Gateway[API Gateway<br/>REST/GraphQL]
        Cognito[Cognito<br/>User Authentication]
    end

    subgraph "Data Layer"
        RDS[RDS PostgreSQL<br/>Primary Database]
        Aurora[Aurora PostgreSQL<br/>Read Replicas]
        ElastiCache[ElastiCache Redis<br/>Session Cache]
        DocumentDB[DocumentDB<br/>Audit Database]
    end

    subgraph "Storage"
        S3[S3 Buckets<br/>File Storage]
        Glacier[Glacier<br/>Archive Storage]
    end

    subgraph "Security & Monitoring"
        KMS[KMS<br/>Key Management]
        CloudWatch[CloudWatch<br/>Monitoring]
        XRay[X-Ray<br/>Tracing]
        GuardDuty[GuardDuty<br/>Threat Detection]
    end

    subgraph "CI/CD Pipeline"
        CodePipeline[CodePipeline<br/>CI/CD]
        CodeBuild[CodeBuild<br/>Build Service]
        ECR[ECR<br/>Container Registry]
    end

    %% Connections
    CloudFront --> WAF
    WAF --> API Gateway
    API Gateway --> Cognito
    API Gateway --> EKS
    EKS --> RDS
    EKS --> Aurora
    EKS --> ElastiCache
    EKS --> DocumentDB
    EKS --> S3
    EKS --> KMS

    CodePipeline --> CodeBuild
    CodeBuild --> ECR
    ECR --> EKS

    EKS --> CloudWatch
    EKS --> XRay
    CloudWatch --> GuardDuty
```

## Environment Architecture

### Production Environment
- **Region**: us-east-1 (Primary), us-west-2 (DR)
- **Availability Zones**: 3 AZs for high availability
- **Kubernetes**: EKS cluster with 3 node groups
- **Database**: Multi-AZ RDS PostgreSQL with read replicas
- **CDN**: CloudFront with WAF protection
- **Monitoring**: Full CloudWatch, X-Ray, and third-party APM

### Staging Environment
- **Region**: us-east-1
- **Availability Zones**: Single AZ (cost optimization)
- **Kubernetes**: EKS cluster with auto-scaling
- **Database**: Single RDS instance (subset of production data)
- **Monitoring**: CloudWatch basic metrics

### Development Environment
- **Region**: us-east-1
- **Infrastructure**: Ephemeral environments via CDK/Terraform
- **Database**: Shared RDS instance with database isolation
- **Access**: VPN required for security

## Container Strategy

### Microservices Architecture

Each service runs as a container in Kubernetes:

```yaml
# Example deployment manifest
apiVersion: apps/v1
kind: Deployment
metadata:
  name: application-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: application-service
  template:
    metadata:
      labels:
        app: application-service
    spec:
      containers:
      - name: application-service
        image: lenderportal/application-service:v1.2.3
        ports:
        - containerPort: 3000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: connection-string
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
```

### Service Mesh

- **Istio**: Service mesh for traffic management, security, and observability
- **Mutual TLS**: Encrypted service-to-service communication
- **Circuit Breakers**: Fault tolerance and resilience
- **Canary Deployments**: Gradual rollout of new versions

## CI/CD Pipeline

### GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    - name: Install dependencies
      run: npm ci
    - name: Run tests
      run: npm test
    - name: Build
      run: npm run build

  build-and-push:
    needs: test
    runs-on: ubuntu-latest
    steps:
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v2
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-east-1
    - name: Login to Amazon ECR
      id: login-ecr
      uses: aws-actions/amazon-ecr-login@v1
    - name: Build and push Docker image
      run: |
        docker build -t lenderportal/app-service .
        docker tag lenderportal/app-service:latest ${{ steps.login-ecr.outputs.registry }}/lenderportal/app-service:${{ github.sha }}
        docker push ${{ steps.login-ecr.outputs.registry }}/lenderportal/app-service:${{ github.sha }}

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v2
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-east-1
    - name: Deploy to EKS
      run: |
        aws eks update-kubeconfig --name lenderportal-prod
        kubectl set image deployment/application-service application-service=${{ steps.login-ecr.outputs.registry }}/lenderportal/app-service:${{ github.sha }}
        kubectl rollout status deployment/application-service
```

## Database Architecture

### Primary Database (PostgreSQL)

```sql
-- Example schema
CREATE TABLE applications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    status VARCHAR(50) NOT NULL DEFAULT 'draft',
    loan_amount DECIMAL(12,2) NOT NULL,
    loan_type VARCHAR(50) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    application_id UUID NOT NULL REFERENCES applications(id),
    type VARCHAR(50) NOT NULL,
    filename VARCHAR(255) NOT NULL,
    s3_key VARCHAR(500) NOT NULL,
    ocr_text TEXT,
    status VARCHAR(50) DEFAULT 'processing',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Read Replicas

- **Purpose**: Offload read traffic from primary database
- **Configuration**: 2 read replicas in different AZs
- **Failover**: Automatic promotion to primary if needed

### Backup Strategy

- **Daily backups**: Automated snapshots retained for 30 days
- **Weekly backups**: Retained for 1 year
- **Point-in-time recovery**: Up to 5 minutes granularity
- **Cross-region backup**: Critical data replicated to DR region

## Monitoring and Observability

### Application Monitoring

- **CloudWatch**: Infrastructure and application metrics
- **X-Ray**: Distributed tracing for request flows
- **Application Insights**: Custom business metrics

### Logging Strategy

- **Centralized logging**: All logs aggregated in CloudWatch Logs
- **Log retention**: 1 year for application logs, 7 years for audit logs
- **Log analysis**: Automated alerting on error patterns

### Alerting

```yaml
# Example CloudWatch alarm
Resources:
  HighErrorRateAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: High Application Error Rate
      ComparisonOperator: GreaterThanThreshold
      EvaluationPeriods: 2
      MetricName: ErrorRate
      Namespace: AWS/ApplicationELB
      Period: 300
      Statistic: Average
      Threshold: 5.0
      AlarmActions:
        - !Ref ErrorNotificationTopic
```

## Security Measures

### Network Security

- **VPC**: Isolated network with public/private subnets
- **Security Groups**: Least-privilege access rules
- **NACLs**: Network-level access control
- **WAF**: Protection against common web attacks

### Data Protection

- **Encryption at rest**: All data encrypted using KMS
- **Encryption in transit**: TLS 1.3 for all communications
- **Data classification**: PII, financial data properly classified and protected

### Access Control

- **IAM**: Least-privilege access for AWS resources
- **RBAC**: Role-based access within applications
- **MFA**: Required for all administrative access
- **Audit logging**: All access attempts logged and monitored

## Disaster Recovery

### RTO/RPO Objectives

- **Recovery Time Objective (RTO)**: 4 hours for critical systems
- **Recovery Point Objective (RPO)**: 15 minutes data loss tolerance

### DR Strategy

- **Multi-region deployment**: Active-passive configuration
- **Automated failover**: DNS-based routing for disaster scenarios
- **Regular DR testing**: Quarterly failover simulations

## Cost Optimization

### Resource Optimization

- **Auto-scaling**: Kubernetes HPA based on CPU/memory usage
- **Spot instances**: For non-critical workloads
- **Reserved instances**: For predictable baseline workloads

### Storage Optimization

- **S3 lifecycle policies**: Automatic transition to cheaper storage classes
- **RDS storage optimization**: Right-sizing storage allocations
- **Backup retention policies**: Balancing compliance with cost efficiency