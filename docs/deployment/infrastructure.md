# Lender Portal - Infrastructure and Deployment

## Overview

The Lender Portal is deployed on AWS using a hybrid compute strategy with EC2 instances for primary services and Lambda functions for serverless workloads. This architecture supports the initial small-scale deployment while providing scalability for future growth. The infrastructure is hosted in the same AWS account as the Kunstrux mobile application backend.

## Cloud Architecture

### AWS Services Used

```mermaid
graph TB
    subgraph "Compute Layer"
        EC2[EC2 Instances<br/>Windows/Linux<br/>C# .NET Apps]
        Lambda[Lambda Functions<br/>Serverless<br/>Event Processing]
        AutoScaling[Auto Scaling Groups<br/>EC2 Scaling]
    end

    subgraph "API Gateway"
        APIGateway[API Gateway<br/>REST API<br/>Rate Limiting]
    end

    subgraph "Data Layer"
        RDS[RDS PostgreSQL<br/>Primary Database]
        ElastiCache[ElastiCache Redis<br/>Session Cache<br/>Optional]
    end

    subgraph "Storage & Content"
        S3[S3 Buckets<br/>Static Assets<br/>Backups]
        CloudFront[CloudFront<br/>CDN for Assets]
    end

    subgraph "Security & Identity"
        KMS[KMS<br/>Key Management]
        SecretsManager[Secrets Manager<br/>Credentials]
        WAF[WAF<br/>Web Protection]
    end

    subgraph "Monitoring & Logging"
        CloudWatch[CloudWatch<br/>Metrics & Logs]
        XRay[X-Ray<br/>Tracing<br/>Optional]
    end

    subgraph "CI/CD Pipeline"
        CodePipeline[CodePipeline<br/>CI/CD]
        CodeBuild[CodeBuild<br/>Build Service]
    end

    %% Connections
    APIGateway --> EC2
    APIGateway --> Lambda
    EC2 --> RDS
    EC2 --> ElastiCache
    Lambda --> RDS
    EC2 --> S3
    Lambda --> S3
    CloudFront --> S3

    EC2 --> KMS
    Lambda --> KMS
    EC2 --> SecretsManager
    Lambda --> SecretsManager

    CodePipeline --> CodeBuild
    CodeBuild --> EC2
    CodeBuild --> Lambda

    EC2 --> CloudWatch
    Lambda --> CloudWatch
    APIGateway --> CloudWatch
    RDS --> CloudWatch
```

## Environment Architecture

### Production Environment
- **Region**: us-east-1 (Primary)
- **Availability Zones**: 2 AZs for high availability
- **Compute**: EC2 instances with Auto Scaling Groups
- **Serverless**: Lambda functions for background processing
- **Database**: Multi-AZ RDS PostgreSQL
- **CDN**: CloudFront for static asset delivery
- **Monitoring**: CloudWatch with custom dashboards and alerts

### Staging Environment
- **Region**: us-east-1
- **Availability Zones**: Single AZ (cost optimization)
- **Compute**: Smaller EC2 instances with basic auto-scaling
- **Database**: Single RDS instance (subset of production data)
- **Monitoring**: CloudWatch basic metrics and logs

### Development Environment
- **Region**: us-east-1
- **Compute**: On-demand EC2 instances or developer workstations
- **Database**: Shared RDS instance with schema isolation
- **Access**: VPN or Direct Connect for security

## Compute Strategy

### EC2 Instance Configuration

Primary application servers run on EC2 instances:

```yaml
# CloudFormation/EC2 Auto Scaling Group Configuration
Resources:
  LenderPortalASG:
    Type: AWS::AutoScaling::AutoScalingGroup
    Properties:
      LaunchTemplate:
        LaunchTemplateId: !Ref LaunchTemplate
        Version: '1'
      MinSize: '2'
      MaxSize: '10'
      DesiredCapacity: '2'
      AvailabilityZones:
        - us-east-1a
        - us-east-1b
      HealthCheckType: ELB
      HealthCheckGracePeriod: 300
      TargetGroupARNs:
        - !Ref TargetGroup

  LaunchTemplate:
    Type: AWS::EC2::LaunchTemplate
    Properties:
      ImageId: ami-12345678  # Windows Server with .NET
      InstanceType: t3.medium
      KeyName: lender-portal-key
      SecurityGroupIds:
        - !Ref InstanceSecurityGroup
      UserData:
        Fn::Base64: |
          <powershell>
          # Install and configure .NET application
          # Setup IIS or self-hosted service
          </powershell>
```

### Lambda Function Configuration

Serverless functions for background processing and API endpoints:

```yaml
# Lambda function for background tasks
BackgroundProcessorFunction:
  Type: AWS::Lambda::Function
  Properties:
    Runtime: dotnet6
    Handler: LenderPortal.BackgroundProcessor::FunctionHandler
    Code:
      S3Bucket: lender-portal-deployments
      S3Key: background-processor.zip
    Environment:
      Variables:
        DATABASE_CONNECTION: !Ref DBConnectionString
        JWT_SECRET: !Ref JWTSecret
    MemorySize: 512
    Timeout: 300
    VpcConfig:
      SecurityGroupIds:
        - !Ref LambdaSecurityGroup
      SubnetIds:
        - !Ref PrivateSubnet1
        - !Ref PrivateSubnet2
```

## API Gateway Configuration

### REST API Setup

```yaml
# API Gateway configuration
LenderPortalAPI:
  Type: AWS::ApiGateway::RestApi
  Properties:
    Name: LenderPortalAPI
    Description: REST API for Lender Portal
    EndpointConfiguration:
      Types:
        - REGIONAL

# Example resource and method
LoansResource:
  Type: AWS::ApiGateway::Resource
  Properties:
    RestApiId: !Ref LenderPortalAPI
    ParentId: !GetAtt LenderPortalAPI.RootResourceId
    PathPart: loans

LoansGetMethod:
  Type: AWS::ApiGateway::Method
  Properties:
    RestApiId: !Ref LenderPortalAPI
    ResourceId: !Ref LoansResource
    HttpMethod: GET
    AuthorizationType: COGNITO_USER_POOLS
    AuthorizerId: !Ref CognitoAuthorizer
    Integration:
      Type: AWS_PROXY
      IntegrationHttpMethod: POST
      Uri: !Sub arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${LoanServiceFunction.Arn}/invocations
```

## CI/CD Pipeline

### GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy to AWS

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: windows-latest
    steps:
    - uses: actions/checkout@v3
    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: '6.0.x'
    - name: Restore dependencies
      run: dotnet restore
    - name: Build
      run: dotnet build --no-restore
    - name: Test
      run: dotnet test --no-build --verbosity normal

  build-and-deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v2
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-east-1

    - name: Build and package .NET application
      run: |
        dotnet publish -c Release -o ./publish
        zip -r lender-portal-app.zip ./publish/

    - name: Deploy to EC2
      run: |
        aws s3 cp lender-portal-app.zip s3://lender-portal-deployments/
        aws lambda update-function-code --function-name background-processor --s3-bucket lender-portal-deployments --s3-key background-processor.zip

    - name: Run database migrations
      run: |
        aws lambda invoke --function-name run-migrations output.json
```

## Database Architecture

### PostgreSQL Configuration

```sql
-- Core tables for Lender Portal
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    bank_id VARCHAR(100) NOT NULL,
    role VARCHAR(50) NOT NULL DEFAULT 'user',
    jwt_sub VARCHAR(255) UNIQUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    kunstrux_project_id VARCHAR(255) UNIQUE NOT NULL,
    bank_id VARCHAR(100) NOT NULL,
    project_name VARCHAR(500) NOT NULL,
    loan_amount DECIMAL(15,2),
    status VARCHAR(50) DEFAULT 'active',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    cached_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE draw_requests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id),
    kunstrux_draw_id VARCHAR(255) UNIQUE NOT NULL,
    amount DECIMAL(15,2) NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'pending',
    requested_by UUID NOT NULL REFERENCES users(id),
    processed_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    action VARCHAR(255) NOT NULL,
    resource_type VARCHAR(100) NOT NULL,
    resource_id VARCHAR(255),
    details JSONB,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Connection and Security

- **Connection Pooling**: Application-level connection pooling
- **SSL/TLS**: Required for all database connections
- **Encryption**: Data at rest encrypted with KMS
- **Backup**: Automated daily backups with 30-day retention

## Monitoring and Observability

### CloudWatch Monitoring

```yaml
# CloudWatch dashboard configuration
Resources:
  ApplicationDashboard:
    Type: AWS::CloudWatch::Dashboard
    Properties:
      DashboardName: LenderPortal-Application
      DashboardBody: !Sub |
        {
          "widgets": [
            {
              "type": "metric",
              "properties": {
                "metrics": [
                  ["AWS/EC2", "CPUUtilization", "AutoScalingGroupName", "LenderPortalASG"]
                ],
                "view": "timeSeries",
                "stacked": false,
                "region": "${AWS::Region}",
                "title": "EC2 CPU Utilization"
              }
            },
            {
              "type": "metric",
              "properties": {
                "metrics": [
                  ["AWS/Lambda", "Duration", "FunctionName", "background-processor"]
                ],
                "view": "timeSeries",
                "region": "${AWS::Region}",
                "title": "Lambda Function Duration"
              }
            }
          ]
        }
```

### Logging Strategy

- **Application Logs**: Structured JSON logging to CloudWatch Logs
- **API Gateway Logs**: Access logs with detailed request/response information
- **Database Logs**: PostgreSQL logs monitored for performance and errors
- **Retention**: 1 year for application logs, 7 years for audit/compliance logs

### Alerting Configuration

```yaml
# Example CloudWatch alarms
Resources:
  HighCPUAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: High EC2 CPU Utilization
      ComparisonOperator: GreaterThanThreshold
      EvaluationPeriods: 2
      MetricName: CPUUtilization
      Namespace: AWS/EC2
      Period: 300
      Statistic: Average
      Threshold: 80.0
      AlarmActions:
        - !Ref NotificationTopic

  APIErrorAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: High API Error Rate
      ComparisonOperator: GreaterThanThreshold
      EvaluationPeriods: 1
      MetricName: 5XXError
      Namespace: AWS/ApiGateway
      Period: 300
      Statistic: Sum
      Threshold: 5
      AlarmActions:
        - !Ref NotificationTopic
```

## Security Measures

### Network Security

- **VPC**: Isolated network with public/private subnets
- **Security Groups**: Granular access rules for EC2, Lambda, and RDS
- **NACLs**: Network-level access control for subnets
- **WAF**: Protection against common web attacks on API Gateway

### Data Protection

- **Encryption at Rest**: RDS data encrypted with KMS, S3 objects encrypted
- **Encryption in Transit**: TLS 1.3 for all service communications
- **Secrets Management**: Sensitive credentials stored in AWS Secrets Manager
- **Key Management**: AWS KMS for encryption key management

### Access Control

- **IAM**: Least-privilege access for AWS resources and services
- **Application RBAC**: Role-based access control within the application
- **MFA**: Required for all administrative AWS console access
- **Audit Trail**: All access attempts and actions logged for compliance

## Cost Optimization

### Resource Optimization

- **Auto Scaling**: EC2 instances scale based on CPU/memory usage (2-10 instances)
- **Lambda**: Serverless functions for variable workloads, pay-per-execution
- **Reserved Instances**: Consider for baseline EC2 capacity as usage grows
- **Spot Instances**: Evaluate for non-critical background processing

### Storage Optimization

- **RDS Storage**: Right-size storage allocations, monitor usage trends
- **S3 Lifecycle**: Automatic transition to cheaper storage classes for old data
- **Backup Retention**: Balance compliance requirements with storage costs
- **CloudWatch Retention**: Configure appropriate log retention periods

## Scalability Considerations

### Horizontal Scaling

- **EC2 Auto Scaling**: Automatically add/remove instances based on load
- **Lambda Concurrency**: Configure reserved concurrency for critical functions
- **Database Scaling**: Read replicas for read-heavy workloads (future)

### Performance Optimization

- **Caching**: ElastiCache Redis for session data and frequent queries
- **CDN**: CloudFront for static asset delivery
- **Database Indexing**: Optimize queries with appropriate indexes
- **Connection Pooling**: Efficient database connection management
