# APISIX v7 - Teaching Walkthrough Notes

## 1. What is APISIX?

**Simple Definition**: APISIX is an API Gateway - think of it as a smart traffic controller that sits between your users and your backend services.

**What it does**:
- Routes incoming requests to the right services
- Handles authentication (checks if users have permission)
- Rate limiting (prevents abuse)
- SSL/TLS termination (HTTPS handling)
- Load balancing across multiple servers

**Real-world analogy**: Like a receptionist in a building who:
- Directs visitors to the right office (routing)
- Checks ID badges (authentication)
- Limits how many people can enter at once (rate limiting)

---

## 2. Key APISIX Concepts

### Routes
- **What**: Rules that match incoming requests and define where they go
- **Example**: `GET /api/users` → sends to `users-service`

### Consumers
- **What**: Authenticated users/applications that can use your APIs
- **Count in our system**: 5,886 consumers
- **Example**: A mobile app is a "consumer" with its own API key

### Consumer Groups
- **What**: Categories for organizing consumers (like user roles)
- **Example**: "Standard", "Premium", "Admin"
- **Why**: Apply same rules to multiple consumers at once

### Upstreams
- **What**: Backend services that APISIX forwards requests to
- **Example**: `http://user-service:8080`

### Plugins
- **What**: Add-on features for routes (authentication, logging, etc.)
- **Examples**: `key-auth`, `rate-limit`, `jwt-auth`

---

## 3. Our APISIX v7 Architecture

```
┌──────────────────────────────────────────────┐
│  Users (Web/Mobile Apps)                     │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│  AWS Network Load Balancer (NLB)             │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│  APISIX Gateway (Kubernetes)                 │
│  - Version: 3.10.0                           │
│  - Namespace: apisix-v7                      │
│  - 845 routes configured                     │
│  - SSL enabled                               │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│  Backend Services                            │
│  (Your actual applications)                  │
└──────────────────────────────────────────────┘

Supporting Components:
┌──────────────────────────────────────────────┐
│  etcd Database                               │
│  - Stores APISIX configuration               │
│  - 5GB persistent storage                    │
└──────────────────────────────────────────────┘
```

---

## 4. Key Components Explained

### etcd (the brain)
- **What**: Database that stores all APISIX configuration
- **Why important**: Without etcd, APISIX loses all its settings
- **Storage**: 5GB on AWS EFS (Elastic File System)

### Admin API
- **What**: REST API to configure APISIX
- **Port**: 9180
- **Security**: Requires API key for access
- **What you can do**: Create/update/delete routes, consumers, plugins

### Dashboard
- **What**: Web UI to manage APISIX visually
- **Status**: Enabled in our setup
- **Use**: Easier than CLI for beginners

---

## 5. Common Operations

### View Routes
```bash
# Get all routes
curl -H "X-API-KEY: your-key" \
  http://localhost:9180/apisix/admin/routes

# Count routes
curl -H "X-API-KEY: your-key" \
  http://localhost:9180/apisix/admin/routes | jq '.list | length'
```

### View Consumers
```bash
# Get all consumers
curl -H "X-API-KEY: your-key" \
  http://localhost:9180/apisix/admin/consumers

# Get specific consumer
curl -H "X-API-KEY: your-key" \
  http://localhost:9180/apisix/admin/consumers/USERNAME
```

### Create a Simple Route
```bash
curl -X PUT http://localhost:9180/apisix/admin/routes/1 \
  -H "X-API-KEY: your-key" \
  -d '{
    "uri": "/api/hello",
    "upstream": {
      "type": "roundrobin",
      "nodes": {
        "backend-service:8080": 1
      }
    }
  }'
```

---

## 6. Backup & Disaster Recovery

### Why We Backup
- APISIX config is critical (845 routes, 5886 consumers)
- If lost, all API access stops
- DR cluster ready in different region

### Backup System
- **Frequency**: Daily at 23:00 UTC
- **Storage**: AWS S3 bucket
- **Retention**:
  - 0-30 days: Instant access
  - 30-90 days: Infrequent access
  - 90-365 days: Glacier (archive)
  - 365+ days: Deleted

### What Gets Backed Up
```json
{
  "routes": 845,
  "consumers": 5886,
  "ssl": "certificates",
  "plugins": "configurations",
  "timestamp": "when backup was taken"
}
```

### Restore Process (3 Steps)
1. **Download backup** from S3
2. **Create consumer groups** first (foundation)
3. **Restore consumers** then routes (in order)

**Why this order?** Routes may reference consumers, so consumers must exist first.

---

## 7. Kubernetes Integration

### Our Setup
- **Cluster**: tiberbu-health (Production)
- **Region**: eu-west-2 (London)
- **Namespace**: apisix-v7
- **Type**: LoadBalancer (AWS NLB)

### Key Resources
```bash
# View APISIX pods
kubectl get pods -n apisix-v7

# View services
kubectl get svc -n apisix-v7

# View backup cronjob
kubectl get cronjob -n apisix-v7

# Check etcd (config database)
kubectl get pvc -n apisix-v7
```

---

## 8. Security Features

### API Key Authentication
- Each consumer has unique API key
- Keys stored securely in etcd
- Required in request header: `X-API-KEY: key-here`

### SSL/TLS
- **Status**: Enabled
- **What**: Encrypts traffic (HTTPS)
- **Certificates**: Managed in APISIX

### Admin API Protection
- **Admin Key**: Required for all config changes
- **Key**: `058906772d58ea280f8d2e5b8cd45c8f1` (example)
- **Access**: Only authorized users

### AWS IAM Integration (IRSA)
- Backup system uses AWS IAM roles
- No hardcoded credentials
- Automatic S3 access for backups

---

## 9. Monitoring & Troubleshooting

### Check APISIX Health
```bash
# View pod status
kubectl get pods -n apisix-v7

# Check logs
kubectl logs -n apisix-v7 <pod-name>

# Port forward to access locally
kubectl port-forward -n apisix-v7 svc/apisix-admin 9180:9180
```

### Common Issues

**Issue**: Route not working
- Check if route exists in APISIX
- Verify upstream service is running
- Check plugin configuration

**Issue**: Authentication failing
- Verify consumer exists
- Check API key is correct
- Ensure key-auth plugin is enabled

**Issue**: Backup failed
- Check cronjob logs
- Verify S3 access (IAM role)
- Ensure etcd is healthy

---

## 10. DR (Disaster Recovery) Cluster

### When to Use
- Production cluster fails
- Region outage (eu-west-2)
- Practice DR drills

### DR Setup
- **Cluster**: client-registry-dr
- **Region**: eu-central-1 (Frankfurt)
- **Namespace**: apisix
- **State**: Standby (ready but not active)

### Failover Process
1. Download latest backup from S3
2. Switch to DR cluster context
3. Run restore script
4. Verify restoration (check counts)
5. Update DNS/load balancer to DR cluster

**Recovery Time**: ~15-30 minutes for full restore

---

## 11. Best Practices

### Do's
- Test routes before enabling in production
- Use consumer groups for organizing users
- Monitor backup job success daily
- Keep API keys rotated regularly
- Document route changes

### Don'ts
- Don't expose Admin API publicly
- Don't hardcode API keys in code
- Don't skip testing after config changes
- Don't delete routes without checking dependencies
- Don't restore to production without testing first

---

## 12. Quick Reference Commands

### Daily Operations
```bash
# Check system health
kubectl get all -n apisix-v7

# View recent backups
aws s3 ls s3://apisix-backups-813389018368/daily/ --recursive

# Get route count
curl -s -H "X-API-KEY: key" http://localhost:9180/apisix/admin/routes | jq '.list | length'

# Get consumer count
curl -s -H "X-API-KEY: key" http://localhost:9180/apisix/admin/consumers | jq '.list | length'
```

### Emergency Actions
```bash
# Manual backup trigger
kubectl create job -n apisix-v7 apisix-backup-manual-$(date +%Y%m%d) \
  --from=cronjob/apisix-daily-backup

# Switch to DR cluster
aws eks update-kubeconfig --region eu-central-1 --name client-registry-dr

# Download latest backup
aws s3 cp s3://apisix-backups-813389018368/daily/latest.json backup.json
```

---

## 13. Key Numbers to Remember

| Metric | Value | What It Means |
|--------|-------|---------------|
| 845 | Routes | API endpoints configured |
| 5,886 | Consumers | Authenticated API users |
| 3.10.0 | Version | APISIX version running |
| 5GB | Storage | etcd database size |
| 23:00 UTC | Backup Time | Daily backup schedule |
| 5.2 MiB | Backup Size | Typical backup file size |

---

## Teaching Tips

1. **Start with the analogy**: Gateway = Building receptionist
2. **Show the architecture diagram** first for context
3. **Live demo**: Port-forward and show real API calls
4. **Hands-on**: Let them create a simple route
5. **Explain the backup** importance with real numbers
6. **Walk through DR scenario** to show preparedness

## Questions They Might Ask

**Q**: What happens if APISIX goes down?
**A**: All API traffic stops. That's why we have backups and DR cluster.

**Q**: How fast can we recover?
**A**: 15-30 minutes for full restore from backup.

**Q**: Can we change routes without downtime?
**A**: Yes! APISIX reloads config instantly without restarts.

**Q**: Why 5,886 consumers?
**A**: Each mobile app, web app, or integration service needs its own consumer.

**Q**: What if we need more routes?
**A**: APISIX scales easily - we can add thousands more routes if needed.
