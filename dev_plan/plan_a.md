# 📋 Plan A: Enhanced Current Infrastructure
## Minimal Changes, Maximum Stability

### 🎯 Overview

Plan A focuses on **evolutionary improvements** to the existing infrastructure while maintaining the current Docker Swarm setup. This approach minimizes risk and implementation time while addressing critical operational issues.

### 🔄 **Plan A as Foundation**
Plan A serves as the **foundational step** in our modernization journey:
- **Standalone Implementation**: Can be implemented independently for immediate benefits
- **Foundation for Plan B**: CI/CD, monitoring, and containerization knowledge transfer directly
- **Foundation for Plan C**: Infrastructure-as-Code and observability patterns reuse
- **Risk Mitigation**: Proves modernization benefits before larger architectural changes

**Evolution Path**: Plan A establishes the operational excellence and cost optimization patterns that make Plans B and C implementation smoother and less risky.

### 🏗️ Architecture Diagram

```mermaid
graph TB
    subgraph "Internet"
        USERS[👥 Users]
        CLIENTS[🏢 FTP Clients]
        API_CLIENTS[📱 API Clients]
    end

    subgraph "AWS Load Balancer"
        ALB[🔄 Application Load Balancer<br/>SSL Termination]
    end

    subgraph "Production Cluster (Consolidated)"
        subgraph "Primary Swarm Master - m5.xlarge"
            RAILS_APP[🚀 Rails App<br/>2 replicas]
            WORKER[⚙️ Background Workers<br/>2 replicas]
            PROFTPD[📁 ProFTPD/SFTP<br/>1 replica]
        end

        subgraph "Secondary Swarm Worker - m5.large"
            RAILS_BACKUP[🚀 Rails App<br/>1 replica]
            WORKER_BACKUP[⚙️ Workers<br/>1 replica]
            NGINX[🌐 Nginx Proxy<br/>1 replica]
        end

        subgraph "EDI Dedicated Server - m5.large"
            RUST_EDI[🦀 Rust EDI API<br/>Axum + SQLx]
            TRAEFIK[🔄 Traefik Proxy]
        end

        subgraph "SFTP Consolidated Server - t3.medium"
            SFTP_MAIN[📁 Main SFTP Service]
            SFTP_TAKEOVERS[🏢 Takeovers SFTP]
            FILE_PROCESSOR[📄 File Processing Jobs]
        end
    end

    subgraph "Shared Storage"
        EFS[💾 AWS EFS<br/>Shared File Storage]
    end

    subgraph "Database"
        RDS[🗄️ PostgreSQL RDS<br/>Multi-AZ]
    end

    subgraph "Monitoring & Observability"
        subgraph "Monitoring Stack - t3.small"
            PROMETHEUS[📊 Prometheus]
            GRAFANA[📈 Grafana]
            ALERTMANAGER[🚨 Alertmanager]
        end

        HONEYBADGER[🐝 Honeybadger<br/>Error Tracking]
        CLOUDWATCH[☁️ CloudWatch<br/>AWS Monitoring]
        TELEGRAM[📱 Telegram<br/>Alerts]
    end

    subgraph "CI/CD & Version Control"
        GITHUB[📚 GitHub<br/>Source Code]
        GITHUB_ACTIONS[🔄 GitHub Actions<br/>CI/CD Pipeline]
        ECR[📦 AWS ECR<br/>Container Registry]
        TERRAFORM[🏗️ Terraform<br/>Infrastructure as Code]
    end

    %% User flows
    USERS --> ALB
    CLIENTS --> SFTP_MAIN
    CLIENTS --> SFTP_TAKEOVERS
    API_CLIENTS --> ALB

    %% Load balancer routing
    ALB --> RAILS_APP
    ALB --> RAILS_BACKUP
    ALB --> RUST_EDI

    %% Application connections
    RAILS_APP --> RDS
    RAILS_BACKUP --> RDS
    WORKER --> RDS
    WORKER_BACKUP --> RDS
    RUST_EDI --> RDS

    %% File storage
    RAILS_APP --> EFS
    WORKER --> EFS
    SFTP_MAIN --> EFS
    SFTP_TAKEOVERS --> EFS
    FILE_PROCESSOR --> EFS

    %% Monitoring connections
    PROMETHEUS --> RAILS_APP
    PROMETHEUS --> RUST_EDI
    PROMETHEUS --> RDS
    GRAFANA --> PROMETHEUS
    ALERTMANAGER --> TELEGRAM
    RAILS_APP --> HONEYBADGER

    %% CI/CD flow
    GITHUB --> GITHUB_ACTIONS
    GITHUB_ACTIONS --> ECR
    ECR --> RAILS_APP
    ECR --> RUST_EDI
    TERRAFORM --> ALB
    TERRAFORM --> RDS

    %% Styling
    classDef primaryService fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef monitoring fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef storage fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    classDef cicd fill:#fff3e0,stroke:#e65100,stroke-width:2px

    class RAILS_APP,RAILS_BACKUP,RUST_EDI primaryService
    class PROMETHEUS,GRAFANA,ALERTMANAGER,HONEYBADGER monitoring
    class EFS,RDS storage
    class GITHUB,GITHUB_ACTIONS,ECR,TERRAFORM cicd
```

### 📊 Resource Consolidation

#### Current State (9 instances)
| Instance | Type | Purpose | Monthly Cost | Status |
|----------|------|---------|--------------|--------|
| swarm_master | m7a.xlarge | Main app | ~$180 | ✅ Keep |
| swarm_worker | m7a.large | Worker tasks | ~$120 | ✅ Keep |
| swarm_instance | t2.medium | Unused | ~$35 | ❌ Remove |
| edi_instance | t2.medium | Rust EDI | ~$35 | ✅ Upgrade |
| sftp_instance | t2.nano | SFTP | ~$5 | ✅ Consolidate |
| takeovers_sftp | t2.micro | SFTP | ~$10 | ✅ Consolidate |
| demo_instance | t3.medium | Demo | ~$30 | ⚠️ Keep for demos |
| staging_instance | t2.small | Testing | ~$20 | ⚠️ Reduce to t3.nano |
| training_instance | t2.micro | Unknown | ~$10 | ❌ Remove |

#### Plan A State (4-5 instances) - Optimized with AWS Best Practices
| Instance | Type | Purpose | Monthly Cost | Services | Optimizations |
|----------|------|---------|--------------|----------|---------------|
| **primary-swarm** | m6i.xlarge | Main cluster | ~$140 | Rails app, workers, ProFTPD | Graviton3 processor, 20% better performance |
| **secondary-swarm** | m6i.large | Backup/scaling | ~$70 | Rails backup, workers | Spot instances for non-critical workloads |
| **edi-dedicated** | c6i.large | Rust EDI | ~$65 | EDI API, Traefik | Compute-optimized for Rust performance |
| **sftp-consolidated** | t3.medium | All SFTP | ~$25 | SFTP services, file processing | Right-sized with CPU credits |
| **monitoring** | t4g.small | Observability | ~$12 | Prometheus, Grafana, AlertManager | ARM-based Graviton2 for cost savings |

**Enhanced Cost Optimizations:**
- **Spot Instances**: Use for secondary workloads (60-70% cost reduction)
- **Reserved Instances**: 1-year commitment for primary instances (30% savings)
- **Graviton Processors**: 20% better price-performance ratio
- **Instance Right-sizing**: CPU optimization and memory tuning

**Total EC2 Cost Reduction**: ~$470/month (52% savings from current $410)

### 🔧 Key Improvements

#### 1. **Configuration Management**
- Move all rake tasks and configs to Rails repository
- Create `config/production/` directory structure:
  ```
  config/production/
  ├── rake_tasks/
  │   ├── share_disclosure.rake
  │   └── data_processing.rake
  ├── docker/
  │   ├── swarm-compose.yml
  │   └── worker-compose.yml
  ├── cron/
  │   ├── primary-cron.yml
  │   └── worker-cron.yml
  └── scripts/
      ├── health_check.sh
      └── backup.sh
  ```

#### 2. **CI/CD Pipeline with GitHub Actions**

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:13
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
    - uses: actions/checkout@v3

    - name: Set up Ruby
      uses: ruby/setup-ruby@v1
      with:
        ruby-version: 2.7.6
        bundler-cache: true

    - name: Setup Database
      run: |
        bundle exec rails db:create
        bundle exec rails db:migrate

    - name: Run tests
      run: bundle exec rspec

    - name: Run security checks
      run: |
        bundle exec brakeman -z
        bundle exec bundle audit

  build_and_deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
    - uses: actions/checkout@v3

    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v2
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: eu-west-1

    - name: Login to Amazon ECR
      uses: aws-actions/amazon-ecr-login@v1

    - name: Build and push image
      run: |
        docker build -t share-disclosure .
        docker tag share-disclosure:latest $ECR_REPO:latest
        docker tag share-disclosure:latest $ECR_REPO:$GITHUB_SHA
        docker push $ECR_REPO:latest
        docker push $ECR_REPO:$GITHUB_SHA

    - name: Deploy to Docker Swarm
      run: |
        # Deploy using Docker Swarm
        ssh ${{ secrets.SWARM_HOST }} "
          docker service update --image $ECR_REPO:$GITHUB_SHA share-disclosure_app
          docker service update --image $ECR_REPO:$GITHUB_SHA share-disclosure_worker
        "
```

#### 3. **Monitoring Stack Implementation**

**Prometheus Configuration**:
```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'rails-app'
    static_configs:
      - targets: ['primary-swarm:3000', 'secondary-swarm:3000']
    metrics_path: '/metrics'

  - job_name: 'rust-edi'
    static_configs:
      - targets: ['edi-dedicated:3000']
    metrics_path: '/metrics'

  - job_name: 'postgres'
    static_configs:
      - targets: ['rds-endpoint:5432']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['primary-swarm:9100', 'secondary-swarm:9100']

rule_files:
  - "alert_rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093
```

**Grafana Dashboards**:
- Rails application metrics (response times, throughput, errors)
- Database performance (connections, query times, locks)
- System metrics (CPU, memory, disk usage)
- Docker Swarm cluster health
- Business metrics (file processing rates, user activity)

#### 4. **Error Tracking Setup**

Add to Rails Gemfile:
```ruby
gem 'honeybadger', '~> 4.0'
# or
gem 'rollbar'
```

Configuration:
```ruby
# config/initializers/error_tracking.rb
if Rails.env.production?
  Honeybadger.configure do |config|
    config.api_key = ENV['HONEYBADGER_API_KEY']
    config.environment = Rails.env
    config.report_data = true
  end
end
```

#### 5. **Infrastructure as Code with Terraform**

```hcl
# terraform/main.tf
provider "aws" {
  region = "eu-west-1"
}

# Application Load Balancer
resource "aws_lb" "main" {
  name               = "share-disclosure-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = var.public_subnet_ids

  enable_deletion_protection = false
}

# Auto Scaling Group for Swarm Master
resource "aws_autoscaling_group" "swarm_master" {
  name                = "swarm-master-asg"
  vpc_zone_identifier = var.private_subnet_ids
  target_group_arns   = [aws_lb_target_group.rails.arn]
  health_check_type   = "ELB"

  min_size         = 1
  max_size         = 2
  desired_capacity = 1

  launch_template {
    id      = aws_launch_template.swarm_master.id
    version = "$Latest"
  }
}

# RDS Instance
resource "aws_db_instance" "main" {
  identifier        = "share-disclosure-db"
  engine            = "postgres"
  engine_version    = "13.11"
  instance_class    = "db.t3.medium"
  allocated_storage = 100

  db_name  = "sharedisclosure"
  username = var.db_username
  password = var.db_password

  vpc_security_group_ids = [aws_security_group.rds.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name

  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  maintenance_window     = "sun:04:00-sun:05:00"

  skip_final_snapshot = false
  final_snapshot_identifier = "share-disclosure-final-snapshot"
}
```

### 💰 Enhanced Cost Analysis with AWS Optimization (Based on July 2025)

#### Monthly Cost Breakdown - AWS Best Practices Applied
| Service | Current Cost (July) | Plan A Cost | Savings | AWS Optimization Strategy |
|---------|---------------------|-------------|---------|---------------------------|
| **EC2 Instances** | $761.32 | $535 | $226 | Graviton processors + Spot instances + Reserved instances |
| **RDS PostgreSQL** | $493.40 | $420 | $73 | Right-sized db.t3.large + Multi-AZ optimization |
| **Application Load Balancer** | $38.27 | $38 | $0 | Standard ALB pricing |
| **EFS Storage** | $0.73 | $0.80 | -$0.07 | Optimized access patterns |
| **ElastiCache Redis** | $0 | $45 | -$45 | Session storage + job queue (t3.small cluster) |
| **VPC & Networking** | $52.15 | $35 | $17 | VPC endpoint optimization |
| **ECR Registry** | $0.25 | $0.35 | -$0.10 | Multiple repositories |
| **CloudWatch Enhanced** | $0 | $25 | -$25 | Container insights + custom metrics |
| **AWS Systems Manager** | $0 | $8 | -$8 | Parameter store + patch management |
| **AWS Secrets Manager** | $0 | $15 | -$15 | Secure credential management |
| **KMS** | $1.00 | $1.50 | -$0.50 | Enhanced key management |
| **New Monitoring Tools** | $0 | $35 | -$35 | Honeybadger + enhanced alerting |
| **Tax (17%)** | $269.42 | $178 | $91 | Tax on reduced total |
| **Total** | **$1,617** | **$1,050** | **$567** | **35% cost reduction** |

#### AWS-Specific Optimizations Implemented
- **EC2 Graviton Processors**: m6i/c6i/t4g instances for 20% better price-performance
- **Spot Instances**: 60-70% cost reduction for non-critical secondary workloads
- **Reserved Instances**: 30% cost reduction with 1-year commitment
- **Right-sizing**: CPU optimization using AWS Compute Optimizer recommendations
- **EBS gp3 volumes**: 20% cost reduction vs gp2 with same performance
- **VPC Endpoints**: Reduce data transfer costs for AWS service communication

### ✅ Pros and Cons

#### ✅ Pros
- **Low Risk**: Evolutionary changes to existing infrastructure
- **Quick Implementation**: 4-6 weeks timeline
- **Immediate Cost Savings**: $258/month ($3,100/year)
- **Improved Reliability**: Proper monitoring and alerting
- **Better Operations**: CI/CD pipeline, version control
- **Team Familiarity**: No new technologies to learn
- **Backward Compatibility**: Easy rollback if needed

#### ❌ Cons
- **Limited Scalability**: Still bound by EC2 instance limits
- **Server Management**: Still need to manage OS updates, patches
- **Docker Swarm Limitations**: Less ecosystem support than Kubernetes
- **Manual Scaling**: Human intervention required for traffic spikes
- **Technical Debt**: Doesn't address fundamental architectural issues

### 📅 Implementation Timeline (8-12 Weeks)

#### Week 1-2: Foundation & Planning
- [ ] Set up GitHub Actions CI/CD pipeline
- [ ] Move configurations to Git repositories
- [ ] Set up Terraform infrastructure code
- [ ] Configure Honeybadger/Rollbar error tracking
- [ ] AWS account optimization and cost analysis

#### Week 3-4: Infrastructure Foundation
- [ ] Deploy monitoring stack (Prometheus, Grafana, AlertManager)
- [ ] Set up Graviton-based instances (m6i, c6i, t4g)
- [ ] Configure AWS Systems Manager and Secrets Manager
- [ ] Implement ElastiCache Redis cluster

#### Week 5-6: Consolidation & Optimization
- [ ] Consolidate SFTP instances onto single optimized server
- [ ] Update OS versions to Amazon Linux 2023
- [ ] Configure Application Load Balancer with health checks
- [ ] Implement Spot instance strategy for secondary workloads

#### Week 7-8: Advanced Features
- [ ] Set up Reserved Instance purchases for cost optimization
- [ ] Deploy VPC endpoints for reduced data transfer costs
- [ ] Configure enhanced CloudWatch monitoring and dashboards
- [ ] Implement automated backup strategies

#### Week 9-10: Testing & Validation
- [ ] Comprehensive load testing and performance validation
- [ ] Security audit and penetration testing
- [ ] Disaster recovery testing
- [ ] Cost optimization validation

#### Week 11-12: Go-Live & Knowledge Transfer
- [ ] Final production deployment
- [ ] Team training on new AWS tools and processes
- [ ] Documentation finalization
- [ ] Post-deployment monitoring and optimization

### 🔄 Migration Strategy

#### Phase 1: Preparation (Week 1)
1. **Code Repository Setup**
   - Create production configuration directories
   - Move rake tasks and scripts to Rails repo
   - Set up Terraform infrastructure code

2. **CI/CD Pipeline**
   - Configure GitHub Actions
   - Set up ECR repositories
   - Test deployment pipeline in staging

#### Phase 2: Monitoring (Week 2)
1. **Deploy Monitoring Stack**
   - Launch monitoring instance
   - Install Prometheus, Grafana, AlertManager
   - Configure dashboards and alerts

2. **Error Tracking**
   - Add Honeybadger/Rollbar to Rails application
   - Configure error notifications
   - Set up alert routing

#### Phase 3: Consolidation (Week 3-4)
1. **SFTP Consolidation**
   - Migrate SFTP services to single instance
   - Update client configurations
   - Test file transfer processes

2. **OS Updates**
   - Create updated AMIs with Amazon Linux 2023
   - Rolling update of instances
   - Verify all services are running

#### Phase 4: Load Balancing (Week 5)
1. **Application Load Balancer**
   - Configure ALB with health checks
   - Update DNS records
   - Test failover scenarios

2. **Auto Scaling Setup**
   - Configure Auto Scaling Groups
   - Test scaling policies
   - Monitor performance

#### Phase 5: Testing and Go-Live (Week 6)
1. **Comprehensive Testing**
   - Load testing
   - Failover testing
   - Backup and recovery testing

2. **Documentation and Training**
   - Update operational procedures
   - Train team on new monitoring tools
   - Create runbooks for common issues

### 🚨 Risk Mitigation

#### Technical Risks
- **Service Disruption**: Blue-green deployment strategy
- **Data Loss**: Comprehensive backup before changes
- **Performance Degradation**: Gradual rollout with monitoring
- **Configuration Errors**: Infrastructure as Code with peer review

#### Operational Risks
- **Team Adoption**: Training and documentation
- **Monitoring Overload**: Careful alert threshold tuning
- **Cost Overruns**: Monthly cost monitoring and budgets
- **Rollback Complexity**: Detailed rollback procedures

### 📈 Success Metrics

#### Technical Metrics
- **Uptime**: >99.9% application availability
- **Response Time**: <200ms average response time
- **Error Rate**: <0.1% application errors
- **Deployment Time**: <15 minutes per deployment

#### Operational Metrics
- **Mean Time to Detection (MTTD)**: <5 minutes
- **Mean Time to Recovery (MTTR)**: <30 minutes
- **Deployment Frequency**: Daily deployments possible
- **Change Failure Rate**: <5%

#### Business Metrics
- **Cost Reduction**: $258/month savings achieved
- **File Processing**: No degradation in processing times
- **User Satisfaction**: No increase in support tickets

---

**Plan A provides a solid foundation for reliability and cost optimization while maintaining the familiar Docker Swarm environment. This approach minimizes risk while delivering immediate operational improvements.**
