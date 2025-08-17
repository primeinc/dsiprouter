# Operational Readiness

## Deployment Targets & Environment Assumptions

### Supported Deployment Platforms

Based on repository analysis, dSIPRouter supports multiple deployment strategies:

#### 1. **Containerized Deployment (Docker/Docker Compose)**
**Target Environment:** Development and small-scale production
**Location:** `docker-compose.yml`, `/docker/` directory

**Components:**
- **dSIPRouter Web Service** - Flask application container
- **MySQL Database** - MySQL 5.7 container with persistent storage
- **Shared Volumes** - Application code mounted for development

**Environment Requirements:**
```yaml
# From docker-compose.yml analysis:
Minimum Resources:
  CPU: 2 cores (recommended)
  Memory: 4GB RAM minimum, 8GB recommended
  Storage: 20GB+ for database and logs
  Network: Docker bridge network with exposed ports 5000, 3306

Environment Variables:
  ENV: PROD
  DSIP_DEBUG: False (production)
  KAM_DB_HOST: Database hostname
  KAM_DB_TYPE: mysql (or postgresql)
  KAM_DB_PORT: 3306
  KAM_DB_NAME: kamailio
  KAM_DB_USER: Database username  
  KAM_DB_PASS: Database password
```

#### 2. **Native Linux Installation**
**Target Platforms:** Production servers
**Supported Distributions:** 
- Ubuntu (LTS versions)
- Debian (stable/testing)
- CentOS/RHEL 7+
- Rocky Linux
- AlmaLinux
- Amazon Linux

**Installation Methods:**
- **Primary Script:** `dsiprouter.sh` - Main installation and management script
- **Platform-Specific Configs:** `/dsiprouter/{distro}/` directories
- **Service Integration:** SystemD service definitions in `/kamailio/systemd/`

#### 3. **Service Architecture Deployment**

```
Production Architecture:
┌─────────────────────────────────────────────────────────────┐
│                    Load Balancer (Nginx)                    │
│                  - SSL Termination                          │
│                  - Rate Limiting                            │
└─────────────────┬───────────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────────────┐
│                dSIPRouter Application                        │
│  ┌─────────────────┐    ┌─────────────────────────────────┐ │
│  │ Flask Web GUI   │    │      Kamailio SIP Router       │ │
│  │ Port: 5000      │    │      Port: 5060 (SIP)         │ │
│  │                 │    │      Port: 5061 (TLS SIP)     │ │
│  └─────────────────┘    └─────────────────────────────────┘ │
└─────────────────┬───────────────────┬─────────────────────────┘
                  │                   │
┌─────────────────▼───────────────────▼─────────────────────────┐
│                MySQL Database Cluster                        │
│  - Primary: Read/Write operations                           │  
│  - Replica: Read operations and backup                      │
└─────────────────────────────────────────────────────────────┘
```

### Environment Assumptions

#### Network Configuration
- **SIP Traffic Ports:** 5060 (UDP/TCP), 5061 (TLS)
- **Web Interface:** 5000 (HTTP), 443 (HTTPS with reverse proxy)  
- **Database:** 3306 (MySQL) - internal network only
- **RTP Media:** Dynamic port range (typically 10000-20000)

#### DNS and Domain Requirements
- **SIP Domain:** Configured domain for SIP services
- **Web Interface Domain:** FQDN for web management interface
- **Certificate Management:** ACME/Let's Encrypt integration available

#### Security Assumptions
- **Firewall:** External firewall for production deployments
- **TLS/SSL:** Required for production web interface
- **VPN/Private Network:** Recommended for management interfaces

## Zero-Downtime Upgrade Strategy

### Current Upgrade Limitations
**Analysis:** The current architecture has several challenges for zero-downtime upgrades:
- **Single Kamailio Instance:** No built-in clustering or failover
- **Database Schema Changes:** Require service restart for migration
- **Shared State:** Configuration changes affect all services simultaneously

### Recommended Upgrade Patterns

#### 1. **Rolling Update Strategy (Future Enhancement)**
```bash
# Proposed upgrade workflow:
1. Deploy new version alongside current (blue/green)
2. Update database schema with backward-compatible changes
3. Switch traffic gradually to new version
4. Verify functionality and rollback if needed
5. Complete old version shutdown
```

#### 2. **Current Upgrade Procedure**
```bash
# Existing upgrade process:
1. Backup database and configuration
2. Stop dSIPRouter services
   ./dsiprouter.sh stop
3. Update codebase
   git pull origin main
4. Run upgrade script
   ./dsiprouter.sh upgrade  
5. Start services
   ./dsiprouter.sh start
```

#### 3. **Maintenance Window Strategy**
**Recommended Approach for Current Architecture:**
- **Schedule maintenance windows** during low-traffic periods
- **Pre-upgrade validation** in staging environment
- **Rollback procedures** tested and documented
- **Communication plan** for service interruption

### Upgrade Prerequisites & Validation

```bash
# Pre-upgrade checklist:
□ Database backup completed and verified
□ Configuration backup created
□ Staging environment tested with new version  
□ Rollback procedure documented and tested
□ Monitoring alerts configured for upgrade window
□ Communication sent to users about maintenance window

# Post-upgrade validation:
□ All services started successfully
□ Database connections functioning
□ SIP routing working for test calls
□ Web interface accessible and responsive
□ External integrations (Twilio, etc.) functioning
□ Monitoring systems showing normal metrics
```

## Backup & Restore Procedures

### Database Backup Strategy

#### 1. **Automated Daily Backups**
```bash
# Recommended backup script (to be implemented):
#!/bin/bash
# Location: /opt/dsiprouter/scripts/backup_database.sh

BACKUP_DIR="/var/backups/dsiprouter"
DATE=$(date +%Y%m%d_%H%M%S)
DB_HOST="${KAM_DB_HOST:-localhost}"
DB_NAME="${KAM_DB_NAME:-kamailio}"
DB_USER="${KAM_DB_USER:-kamailio}"

# Full database backup
mysqldump -h ${DB_HOST} -u ${DB_USER} -p${KAM_DB_PASS} \
  --single-transaction --routines --triggers \
  ${DB_NAME} > ${BACKUP_DIR}/kamailio_${DATE}.sql

# Compress backup
gzip ${BACKUP_DIR}/kamailio_${DATE}.sql

# Retain backups for 30 days
find ${BACKUP_DIR} -name "kamailio_*.sql.gz" -mtime +30 -delete
```

#### 2. **Configuration Backup**
```bash
# Configuration backup script:
#!/bin/bash
BACKUP_DIR="/var/backups/dsiprouter"
DATE=$(date +%Y%m%d_%H%M%S)

# Backup application configuration
tar -czf ${BACKUP_DIR}/config_${DATE}.tar.gz \
  /opt/dsiprouter/gui/settings.py \
  /etc/kamailio/ \
  /etc/nginx/sites-available/dsiprouter \
  /etc/systemd/system/dsiprouter.service

# Backup custom configurations
if [ -d "/opt/dsiprouter/custom_configs" ]; then
  tar -czf ${BACKUP_DIR}/custom_${DATE}.tar.gz /opt/dsiprouter/custom_configs
fi
```

### Restore Procedures

#### 1. **Database Restore**
```bash
# Database restore procedure:
#!/bin/bash
# Usage: ./restore_database.sh backup_file.sql.gz

BACKUP_FILE="$1"
DB_HOST="${KAM_DB_HOST:-localhost}"
DB_NAME="${KAM_DB_NAME:-kamailio}"
DB_USER="${KAM_DB_USER:-kamailio}"

# Stop services
./dsiprouter.sh stop

# Restore database
zcat ${BACKUP_FILE} | mysql -h ${DB_HOST} -u ${DB_USER} -p${KAM_DB_PASS} ${DB_NAME}

# Start services
./dsiprouter.sh start

# Validate restore
./dsiprouter.sh status
```

#### 2. **Full System Restore**
```bash
# Complete system restore procedure:
1. Restore OS and base system from infrastructure backup
2. Install dSIPRouter using installation script
3. Stop all services
4. Restore database from backup
5. Restore configuration files  
6. Update file permissions and ownership
7. Start services and validate functionality
```

### Backup Validation & Testing

```bash
# Backup validation script (recommended implementation):
#!/bin/bash
# Validate backup integrity and restorability

BACKUP_FILE="$1"
TEST_DB="kamailio_test_$(date +%s)"

# Create test database
mysql -e "CREATE DATABASE ${TEST_DB}"

# Restore backup to test database
zcat ${BACKUP_FILE} | mysql ${TEST_DB}

# Validate critical tables exist
CRITICAL_TABLES="dr_gateways dr_rules subscriber uacreg"
for table in ${CRITICAL_TABLES}; do
  COUNT=$(mysql -N -e "SELECT COUNT(*) FROM ${TEST_DB}.${table}")
  if [ "$COUNT" -ge 0 ]; then
    echo "✓ Table ${table}: ${COUNT} records"
  else
    echo "✗ Table ${table}: ERROR"
  fi
done

# Cleanup test database
mysql -e "DROP DATABASE ${TEST_DB}"
```

## Rollback Procedures

### Application Rollback Strategy

#### 1. **Code Rollback**
```bash
# Git-based rollback procedure:
#!/bin/bash
# Usage: ./rollback.sh <commit-hash>

TARGET_COMMIT="$1"
CURRENT_COMMIT=$(git rev-parse HEAD)

# Create rollback branch for safety
git checkout -b "rollback_from_${CURRENT_COMMIT}" ${TARGET_COMMIT}

# Stop services
./dsiprouter.sh stop

# Update to target commit
git checkout ${TARGET_COMMIT}

# Run any necessary migration rollbacks
if [ -f "migrations/rollback_${TARGET_COMMIT}.sh" ]; then
  ./migrations/rollback_${TARGET_COMMIT}.sh
fi

# Restart services
./dsiprouter.sh start

# Validate rollback
./dsiprouter.sh status
```

#### 2. **Database Schema Rollback**
```bash
# Database schema rollback procedure:
#!/bin/bash
# Rollback database schema changes

ROLLBACK_SQL="$1" # Schema rollback SQL file

# Stop services to prevent schema conflicts
./dsiprouter.sh stop

# Apply rollback SQL
mysql -h ${KAM_DB_HOST} -u ${KAM_DB_USER} -p${KAM_DB_PASS} ${KAM_DB_NAME} < ${ROLLBACK_SQL}

# Start services
./dsiprouter.sh start
```

### Rollback Decision Matrix

| Issue Type | Rollback Method | Time to Rollback | Risk Level |
|------------|----------------|------------------|------------|
| **Web GUI Bug** | Code rollback only | 5-10 minutes | Low |
| **Database Schema Issue** | Full system rollback | 15-30 minutes | Medium |
| **Kamailio Config Error** | Config file restore | 5 minutes | Low |
| **Major System Failure** | Complete restore from backup | 1-2 hours | High |

## Health & Readiness Checks

### Application Health Endpoints

#### 1. **Web GUI Health Check**
```python
# Recommended implementation in Flask app:
@app.route('/health')
def health_check():
    """Basic health check endpoint"""
    return {'status': 'healthy', 'timestamp': datetime.utcnow().isoformat()}

@app.route('/health/ready')  
def readiness_check():
    """Readiness check including dependencies"""
    checks = {
        'database': check_database_connection(),
        'kamailio': check_kamailio_status(),
        'disk_space': check_disk_space()
    }
    
    overall_status = 'ready' if all(checks.values()) else 'not_ready'
    return {'status': overall_status, 'checks': checks}
```

#### 2. **Service Health Monitoring**
```bash
# System health check script:
#!/bin/bash
# /opt/dsiprouter/scripts/health_check.sh

# Check dSIPRouter web service
if curl -f http://localhost:5000/health > /dev/null 2>&1; then
  echo "✓ Web GUI: Healthy"
else
  echo "✗ Web GUI: Unhealthy"
fi

# Check Kamailio service
if systemctl is-active --quiet kamailio; then
  echo "✓ Kamailio: Running"
else
  echo "✗ Kamailio: Stopped"
fi

# Check database connectivity  
if mysqladmin ping -h ${KAM_DB_HOST} -u ${KAM_DB_USER} -p${KAM_DB_PASS} > /dev/null 2>&1; then
  echo "✓ Database: Connected"
else
  echo "✗ Database: Connection failed"
fi

# Check disk space
DISK_USAGE=$(df / | awk 'NR==2 {print $5}' | sed 's/%//')
if [ "$DISK_USAGE" -lt 90 ]; then
  echo "✓ Disk Space: ${DISK_USAGE}% used"
else
  echo "✗ Disk Space: ${DISK_USAGE}% used (WARNING)"
fi
```

### Monitoring Integration Points

#### 1. **External Health Check Integration**
```yaml
# Nagios/Icinga check configuration:
define service {
  service_description   dSIPRouter Health
  host_name            dsiprouter-server
  check_command        check_http!-p 5000 -u /health
  check_interval       5
  retry_interval       1
  max_check_attempts   3
}

# Prometheus monitoring (future enhancement):
metrics_endpoints:
  - /metrics          # Application metrics
  - /health           # Health status
  - /health/ready     # Readiness status
```

#### 2. **Load Balancer Health Checks**
```nginx
# Nginx upstream health check configuration:
upstream dsiprouter_backend {
  server localhost:5000 max_fails=3 fail_timeout=30s;
  # Health check on /health endpoint
}

location /health {
  access_log off;
  return 200 "healthy\n";
}
```

## Configuration Migration Guidance

### Configuration Versioning Strategy

#### 1. **Database Schema Versioning**
```sql
-- Recommended schema versioning table:
CREATE TABLE schema_versions (
  version VARCHAR(20) PRIMARY KEY,
  applied_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  description TEXT,
  rollback_sql TEXT
);

-- Track current schema version
INSERT INTO schema_versions VALUES ('v0.60', NOW(), 'Initial schema version', NULL);
```

#### 2. **Application Configuration Migration**
```python
# Configuration migration framework (recommended):
class ConfigMigration:
    def __init__(self, from_version, to_version):
        self.from_version = from_version
        self.to_version = to_version
    
    def migrate_database_config(self):
        """Migrate database configuration settings"""
        pass
    
    def migrate_kamailio_config(self):
        """Update Kamailio configuration files"""
        pass
    
    def validate_migration(self):
        """Validate configuration after migration"""
        pass
```

### Environment-Specific Configuration

#### 1. **Development → Staging → Production Pipeline**
```bash
# Configuration promotion workflow:
environments/
├── development.yml     # Development overrides
├── staging.yml        # Staging configuration  
├── production.yml     # Production configuration
└── base.yml          # Common configuration

# Migration script:
./promote_config.sh development staging
./promote_config.sh staging production
```

#### 2. **Configuration Validation Pipeline**
```bash
# Pre-deployment configuration validation:
#!/bin/bash
validate_config() {
  local env="$1"
  
  # Validate YAML syntax
  python -c "import yaml; yaml.safe_load(open('environments/${env}.yml'))"
  
  # Validate required parameters
  required_params="DSIP_USER DSIP_PASS KAM_DB_HOST"
  for param in ${required_params}; do
    if ! grep -q "${param}:" environments/${env}.yml; then
      echo "ERROR: Missing required parameter: ${param}"
      exit 1
    fi
  done
  
  # Validate database connectivity with new config
  # ... connectivity tests
}
```

## Operational Runbooks

### 1. **Service Restart Procedure**
```bash
# Safe service restart sequence:
1. Check current service status
   ./dsiprouter.sh status
   
2. Gracefully stop services (allows current calls to complete)
   ./dsiprouter.sh stop
   
3. Wait for clean shutdown (check process list)
   ps aux | grep -E "(kamailio|dsiprouter)"
   
4. Start services in correct order
   ./dsiprouter.sh start
   
5. Validate all services are healthy
   ./scripts/health_check.sh
   
6. Test basic functionality (SIP registration, web GUI access)
```

### 2. **Database Maintenance Procedure**  
```bash
# Database optimization and maintenance:
1. Create maintenance backup
   ./scripts/backup_database.sh
   
2. Analyze table statistics
   mysql> ANALYZE TABLE dr_gateways, dr_rules, subscriber;
   
3. Optimize tables if needed
   mysql> OPTIMIZE TABLE dr_gateways, dr_rules, subscriber;
   
4. Update database statistics
   mysql> FLUSH TABLES;
   
5. Validate performance after maintenance
   ./scripts/performance_test.sh
```

### 3. **Security Incident Response**
```bash
# Security incident response workflow:
1. Immediately isolate affected systems
   # Block suspicious IPs in firewall
   iptables -A INPUT -s <suspicious_ip> -j DROP
   
2. Preserve evidence
   # Capture current logs
   cp /var/log/kamailio.log /var/backups/incident_$(date +%s)/
   
3. Assess scope of compromise
   # Check for unauthorized configuration changes
   git diff HEAD~1 HEAD
   
4. Implement containment measures
   # Reset compromised passwords
   # Update firewall rules
   # Apply security patches
   
5. Recovery and post-incident analysis
   # Restore from clean backup if needed
   # Update security measures
   # Document lessons learned
```

## Performance Tuning Guidelines

### System-Level Optimization

#### 1. **Kamailio Performance Tuning**
```bash
# /etc/kamailio/kamailio.cfg optimizations:
# Increase shared memory
shm_mem=128MB
pkg_mem=16MB

# Optimize database connections
db_max_async_connections=10
db_pool_size=25

# TCP/UDP optimizations  
tcp_children=8
udp_workers=4
```

#### 2. **MySQL Performance Tuning**
```sql
-- /etc/mysql/conf.d/dsiprouter.cnf
[mysqld]
# Connection settings
max_connections = 200
connect_timeout = 10

# Buffer sizes
innodb_buffer_pool_size = 1G
key_buffer_size = 256M

# Query optimization
query_cache_size = 128M
tmp_table_size = 64M
```

### Capacity Planning Metrics

| Component | Metric | Baseline Target | Scaling Threshold |
|-----------|--------|----------------|-------------------|
| **Kamailio** | Calls/sec | 100 CPS | >80 CPS sustained |
| **Web GUI** | Requests/sec | 50 RPS | >40 RPS sustained |
| **Database** | Queries/sec | 500 QPS | >400 QPS sustained |
| **System** | CPU utilization | <70% | >80% for 5 minutes |
| **System** | Memory usage | <80% | >90% |
| **Storage** | Disk usage | <80% | >90% |

This operational readiness guide provides the foundation for reliable production deployment and maintenance of dSIPRouter, with specific procedures for common operational tasks and incident response.