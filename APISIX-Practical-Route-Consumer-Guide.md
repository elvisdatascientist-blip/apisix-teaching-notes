# APISIX Practical Guide: Understanding Routes & Consumers

## Real Production Example (Learning Purpose Only - READ ONLY)

> **IMPORTANT**: This is production data. We are only viewing, NOT modifying anything.

---

## Part 1: Anatomy of a Route

### Real Route Example from Production

```json
{
  "key": "/apisix/routes/00000000000000020419",
  "value": {
    "id": "00000000000000020419",
    "name": "Healthpro Logout",
    "uri": "/v1/healthpro-logout",
    "methods": ["GET"],
    "status": 1,
    "priority": 0,
    "upstream": {
      "type": "roundrobin",
      "scheme": "https",
      "pass_host": "pass",
      "hash_on": "vars",
      "nodes": [
        {
          "host": "erp.dha.go.ke",
          "port": 443,
          "weight": 1,
          "priority": 0
        }
      ]
    },
    "plugins": {
      "jwt-auth": {
        "header": "authorization",
        "query": "jwt",
        "cookie": "jwt",
        "hide_credentials": false
      },
      "proxy-rewrite": {
        "uri": "/api/method/healthpro_erp.api.user_authentication.logout",
        "host": "erp.dha.go.ke",
        "use_real_request_uri_unsafe": false,
        "headers": {
          "Authorization": "Basic [MASKED_FOR_SECURITY]"
        }
      }
    },
    "create_time": 1772447766,
    "update_time": 1772447766
  }
}
```

---

### Field-by-Field Breakdown

#### 1. **Basic Identification Fields**

```json
"id": "00000000000000020419"
```
- **What**: Unique identifier for this route
- **Why important**: Used to update or delete this specific route
- **Format**: Auto-generated number or custom string

```json
"name": "Healthpro Logout"
```
- **What**: Human-readable description
- **Why important**: Makes it easy to identify routes in dashboards/logs
- **Best practice**: Use clear, descriptive names

```json
"key": "/apisix/routes/00000000000000020419"
```
- **What**: etcd storage path
- **Why important**: Where this route config is stored in the database
- **Format**: `/apisix/routes/{id}`

---

#### 2. **Request Matching Fields**

```json
"uri": "/v1/healthpro-logout"
```
- **What**: The API endpoint path users will call
- **Example**: User calls `https://api.example.com/v1/healthpro-logout`
- **Matching**: Exact match (can also use wildcards like `/api/*`)
- **Why important**: This determines which requests hit this route

```json
"methods": ["GET"]
```
- **What**: HTTP methods allowed
- **Options**: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, etc.
- **Example**: This route ONLY accepts GET requests
- **Best practice**: Restrict to only needed methods for security

```json
"status": 1
```
- **What**: Route enabled/disabled flag
- **Values**:
  - `1` = Active (route is working)
  - `0` = Disabled (route exists but won't match requests)
- **Use case**: Temporarily disable a route without deleting it

```json
"priority": 0
```
- **What**: Route priority when multiple routes could match
- **Values**: Higher number = higher priority
- **Example**: If two routes match `/api/users`, priority determines winner
- **Default**: 0

---

#### 3. **Upstream Configuration** (The Backend Target)

```json
"upstream": {
  "type": "roundrobin",
  "scheme": "https",
  "pass_host": "pass",
  "hash_on": "vars",
  "nodes": [...]
}
```

Let's break down each upstream field:

##### **`type: "roundrobin"`**
- **What**: Load balancing algorithm
- **Options**:
  - `roundrobin` - Distribute requests evenly across nodes (most common)
  - `chash` - Consistent hashing (same client → same server)
  - `ewma` - Least loaded server first
  - `least_conn` - Server with fewest connections
- **Our case**: Round robin - fair distribution

##### **`scheme: "https"`**
- **What**: Protocol to use when connecting to backend
- **Options**: `http` or `https`
- **Our case**: HTTPS (secure connection to backend)

##### **`pass_host: "pass"`**
- **What**: How to handle the `Host` header
- **Options**:
  - `pass` - Keep original Host header from client
  - `node` - Use upstream node's hostname
  - `rewrite` - Set custom Host header
- **Our case**: Pass original host through

##### **`hash_on: "vars"`**
- **What**: What to hash on (only relevant for `chash` type)
- **Options**: `vars`, `header`, `cookie`, `consumer`
- **Our case**: Not really used since we're using roundrobin

##### **`nodes: [...]`** - The Actual Backend Servers

```json
"nodes": [
  {
    "host": "erp.dha.go.ke",
    "port": 443,
    "weight": 1,
    "priority": 0
  }
]
```

**Node Fields Explained**:

- **`host: "erp.dha.go.ke"`**
  - The backend server hostname or IP
  - This is where requests actually go
  - Can have multiple nodes for load balancing

- **`port: 443`**
  - Backend server port
  - `443` for HTTPS, `80` for HTTP, or custom ports

- **`weight: 1`**
  - Traffic distribution weight
  - Higher weight = more traffic
  - Example: node1 (weight: 2), node2 (weight: 1) → node1 gets 2x traffic

- **`priority: 0`**
  - Node priority for failover
  - Higher priority nodes are tried first
  - Lower priority = backup servers

**Example with Multiple Nodes**:
```json
"nodes": [
  {
    "host": "backend1.example.com",
    "port": 8080,
    "weight": 2,
    "priority": 1
  },
  {
    "host": "backend2.example.com",
    "port": 8080,
    "weight": 1,
    "priority": 1
  },
  {
    "host": "backup.example.com",
    "port": 8080,
    "weight": 1,
    "priority": 0
  }
]
```
This means:
- backend1 gets 2x traffic vs backend2 (weight)
- Backup is only used if backend1 & backend2 fail (priority)

---

#### 4. **Plugins Configuration**

Plugins add functionality to routes. Our example has 2 plugins:

##### **Plugin 1: JWT Authentication**

```json
"jwt-auth": {
  "header": "authorization",
  "query": "jwt",
  "cookie": "jwt",
  "hide_credentials": false
}
```

**Field Explanation**:

- **`header: "authorization"`**
  - Look for JWT token in the `Authorization` header
  - Example: `Authorization: Bearer eyJhbGc...`

- **`query: "jwt"`**
  - Also check URL query parameter
  - Example: `?jwt=eyJhbGc...`

- **`cookie: "jwt"`**
  - Also check cookie named "jwt"
  - Example: `Cookie: jwt=eyJhbGc...`

- **`hide_credentials: false`**
  - Whether to remove JWT from request before sending to backend
  - `false` = keep it (backend sees the token)
  - `true` = strip it (backend doesn't see it)

**What this does**:
1. Checks if request has valid JWT token (in header, query, or cookie)
2. If invalid/missing → 401 Unauthorized
3. If valid → allow request through

---

##### **Plugin 2: Proxy Rewrite**

```json
"proxy-rewrite": {
  "uri": "/api/method/healthpro_erp.api.user_authentication.logout",
  "host": "erp.dha.go.ke",
  "use_real_request_uri_unsafe": false,
  "headers": {
    "Authorization": "Basic [MASKED]"
  }
}
```

**Field Explanation**:

- **`uri: "/api/method/..."`**
  - Rewrite the URI before sending to backend
  - Client calls: `/v1/healthpro-logout`
  - Backend receives: `/api/method/healthpro_erp.api.user_authentication.logout`
  - **Why**: Backend has different path structure

- **`host: "erp.dha.go.ke"`**
  - Rewrite the Host header
  - Overrides `pass_host` setting
  - Backend sees this as the Host

- **`use_real_request_uri_unsafe: false`**
  - Safety feature to prevent path traversal attacks
  - `false` = safe (recommended)
  - `true` = allow raw URI (dangerous)

- **`headers: { "Authorization": "..." }`**
  - Add/modify headers before sending to backend
  - This adds Basic Auth header for backend authentication
  - **Important**: Different from JWT auth (that's for client)

**Request Flow with Proxy Rewrite**:
```
1. Client Request:
   GET https://api.example.com/v1/healthpro-logout
   Authorization: Bearer <JWT_TOKEN>

2. APISIX Processing:
   - JWT plugin validates the JWT token ✓
   - Proxy-rewrite changes the request:

3. Backend Request:
   GET https://erp.dha.go.ke/api/method/healthpro_erp.api.user_authentication.logout
   Authorization: Basic [BACKEND_CREDENTIALS]
   Host: erp.dha.go.ke
```

---

#### 5. **Timestamps**

```json
"create_time": 1772447766,
"update_time": 1772447766
```

- **What**: Unix timestamps (seconds since 1970)
- **create_time**: When route was first created
- **update_time**: Last modification time
- **Same value**: Route hasn't been modified since creation
- **Use**: Audit trail, debugging

Convert timestamp to human-readable:
```bash
date -d @1772447766
# Output: Wed May 21 23:16:06 UTC 2026
```

---

### Complete Request Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│ CLIENT                                                          │
│ GET https://api.example.com/v1/healthpro-logout                │
│ Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...   │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│ APISIX ROUTE MATCHING                                           │
│ • Matches uri: /v1/healthpro-logout ✓                          │
│ • Matches method: GET ✓                                         │
│ • Route status: 1 (active) ✓                                    │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│ PLUGIN PROCESSING (ORDER MATTERS)                               │
│                                                                  │
│ 1. JWT-AUTH PLUGIN                                              │
│    • Checks Authorization header for valid JWT                  │
│    • Validates signature and expiration                         │
│    • Result: ✓ Valid → Continue                                │
│              ✗ Invalid → Return 401 (stop here)                │
│                                                                  │
│ 2. PROXY-REWRITE PLUGIN                                         │
│    • Changes URI path                                           │
│      FROM: /v1/healthpro-logout                                │
│      TO:   /api/method/healthpro_erp.api.user_authentication   │
│    • Replaces Authorization header                              │
│      FROM: Bearer <JWT>                                         │
│      TO:   Basic <BACKEND_CREDS>                               │
│    • Sets Host header: erp.dha.go.ke                           │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│ UPSTREAM (LOAD BALANCING)                                       │
│ • Type: roundrobin                                              │
│ • Nodes: [erp.dha.go.ke:443]                                   │
│ • Weight: 1 (only one node, so 100% traffic)                   │
│ • Scheme: HTTPS                                                 │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│ BACKEND SERVER                                                  │
│ Receives:                                                       │
│ GET https://erp.dha.go.ke/api/method/healthpro_erp.api.user... │
│ Authorization: Basic [BACKEND_CREDENTIALS]                      │
│ Host: erp.dha.go.ke                                            │
│                                                                  │
│ → Processes logout request                                      │
│ → Returns 200 OK                                                │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│ APISIX → CLIENT                                                 │
│ Returns backend response to client                              │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part 2: Anatomy of a Consumer

### Real Consumer Example from Production

```json
{
  "key": "/apisix/consumers/DHABP00138",
  "value": {
    "username": "DHABP00138",
    "plugins": {
      "jwt-auth": {
        "key": "HU3-DHABP00138",
        "secret": "[MASKED_FOR_SECURITY]",
        "algorithm": "HS256",
        "exp": 20,
        "base64_secret": false,
        "lifetime_grace_period": 0
      },
      "basic-auth": {
        "username": "[MASKED_FOR_SECURITY]",
        "password": "[MASKED_FOR_SECURITY]"
      }
    },
    "create_time": 1772448334,
    "update_time": 1772448334
  }
}
```

---

### Consumer Field-by-Field Breakdown

#### 1. **Consumer Identity**

```json
"username": "DHABP00138"
```
- **What**: Unique identifier for this consumer
- **Example**: Could be user ID, application name, API client ID
- **Format**: Often follows organizational naming convention
- **Our case**: `DHABP00138` - likely a user or business partner ID

```json
"key": "/apisix/consumers/DHABP00138"
```
- **What**: etcd storage path for this consumer
- **Format**: `/apisix/consumers/{username}`

---

#### 2. **Authentication Plugins**

Our consumer has 2 authentication methods configured:

##### **JWT Authentication Plugin**

```json
"jwt-auth": {
  "key": "HU3-DHABP00138",
  "secret": "[MASKED]",
  "algorithm": "HS256",
  "exp": 20,
  "base64_secret": false,
  "lifetime_grace_period": 0
}
```

**Field Explanations**:

- **`key: "HU3-DHABP00138"`**
  - Public identifier in the JWT token
  - This goes in the `iss` (issuer) or custom claim
  - Used to look up which consumer made the request

- **`secret: "[MASKED]"`**
  - Shared secret for signing/verifying JWT tokens
  - **CRITICAL**: Keep this secure!
  - Used to verify token authenticity

- **`algorithm: "HS256"`**
  - JWT signing algorithm
  - HS256 = HMAC with SHA-256 (symmetric encryption)
  - Other options: HS512, RS256 (asymmetric)

- **`exp: 20`**
  - Token expiration time in **SECONDS**
  - This consumer's tokens expire 20 seconds after creation
  - **Note**: Very short expiry! Likely for security in healthcare context

- **`base64_secret: false`**
  - Whether the secret is base64 encoded
  - `false` = use secret as-is
  - `true` = decode from base64 first

- **`lifetime_grace_period: 0`**
  - Extra time (seconds) to accept expired tokens
  - `0` = no grace period (strict expiration)
  - Useful during clock skew scenarios

**How JWT Works with this Consumer**:

```
1. Consumer gets JWT token (from auth endpoint)
   Token contains: key="HU3-DHABP00138"
   Signed with: secret (known to APISIX)

2. Consumer makes API request:
   Authorization: Bearer <TOKEN>

3. APISIX validates:
   • Extracts key from token → finds consumer "DHABP00138"
   • Verifies signature using consumer's secret
   • Checks expiration (20 seconds)
   • If valid → allow request
   • If invalid → 401 Unauthorized
```

---

##### **Basic Authentication Plugin**

```json
"basic-auth": {
  "username": "[MASKED]",
  "password": "[MASKED]"
}
```

**Field Explanations**:

- **`username: "[MASKED]"`**
  - Username for HTTP Basic Authentication
  - Different from consumer username (can be anything)

- **`password: "[MASKED]"`**
  - Password for Basic Auth
  - Stored as plain text in APISIX (secure your etcd!)

**How Basic Auth Works**:

```
1. Consumer makes request with Basic Auth:
   Authorization: Basic base64(username:password)

2. APISIX decodes and compares:
   • Decodes base64 string
   • Checks against stored username/password
   • If match → allow request
   • If no match → 401 Unauthorized
```

**Why Two Auth Methods?**
- **Flexibility**: Different clients can use different methods
- **Migration**: Transitioning from Basic to JWT
- **Fallback**: JWT for modern apps, Basic for legacy systems

---

#### 3. **Timestamps**

```json
"create_time": 1772448334,
"update_time": 1772448334
```

Same as routes - Unix timestamps for audit trail.

---

### Consumer vs Route Relationship

```
┌─────────────────────────────────────────────────────────────┐
│ CONSUMER: DHABP00138                                        │
│ • Has JWT credentials (key + secret)                        │
│ • Has Basic Auth credentials                                │
│ • Token expires in 20 seconds                               │
└────────────────┬────────────────────────────────────────────┘
                 │
                 │ Uses credentials to access ▼
                 │
┌─────────────────────────────────────────────────────────────┐
│ ROUTE: /v1/healthpro-logout                                 │
│ • Requires JWT authentication (jwt-auth plugin)             │
│ • If consumer's JWT is valid → access granted               │
│ • Route doesn't know/care which consumer (just valid JWT)   │
└─────────────────────────────────────────────────────────────┘
```

**Key Points**:
1. Consumer = Identity + Credentials
2. Route = Endpoint + Requirements
3. Consumer uses credentials to satisfy route requirements
4. One consumer can access many routes
5. One route can be accessed by many consumers

---

## Part 3: Common Patterns & Variations

### Pattern 1: Route with Multiple Upstream Nodes

```json
"upstream": {
  "type": "roundrobin",
  "nodes": [
    {"host": "backend1.example.com", "port": 8080, "weight": 2},
    {"host": "backend2.example.com", "port": 8080, "weight": 1}
  ]
}
```
**Use Case**: Load balancing across multiple servers (backend1 gets 2x traffic)

---

### Pattern 2: Route with Rate Limiting

```json
"plugins": {
  "jwt-auth": {},
  "limit-req": {
    "rate": 100,
    "burst": 50,
    "key": "consumer_name"
  }
}
```
**Use Case**: Limit to 100 requests/second per consumer, burst up to 50 extra

---

### Pattern 3: Route with Host Matching

```json
"uri": "/api/*",
"host": "api.example.com",
"methods": ["GET", "POST"]
```
**Use Case**: Match specific domain + path (for multi-tenant setups)

---

### Pattern 4: Consumer with Rate Limiting Override

```json
"plugins": {
  "jwt-auth": {...},
  "limit-req": {
    "rate": 1000,
    "burst": 100
  }
}
```
**Use Case**: Premium consumer gets higher rate limits

---

## Part 4: Field Importance Summary

### Most Critical Route Fields (Don't Skip These!)

| Field | Importance | Why |
|-------|------------|-----|
| `uri` | ⭐⭐⭐⭐⭐ | Determines which requests match this route |
| `upstream.nodes` | ⭐⭐⭐⭐⭐ | Where requests actually go (backend servers) |
| `methods` | ⭐⭐⭐⭐ | Security - restrict to needed methods only |
| `plugins` | ⭐⭐⭐⭐ | Authentication, rate limiting, transformations |
| `status` | ⭐⭐⭐⭐ | Is route active or disabled? |
| `name` | ⭐⭐⭐ | Human readability, troubleshooting |
| `priority` | ⭐⭐⭐ | Important when URIs overlap |
| `upstream.type` | ⭐⭐⭐ | How traffic is distributed |

### Most Critical Consumer Fields

| Field | Importance | Why |
|-------|------------|-----|
| `username` | ⭐⭐⭐⭐⭐ | Unique identifier, cannot be changed |
| `plugins.jwt-auth.secret` | ⭐⭐⭐⭐⭐ | Security - guard this carefully! |
| `plugins.jwt-auth.exp` | ⭐⭐⭐⭐ | Security - short = more secure |
| `plugins.jwt-auth.key` | ⭐⭐⭐⭐ | How consumer is identified in JWT |
| `plugins.jwt-auth.algorithm` | ⭐⭐⭐ | Must match JWT token algorithm |

---

## Part 5: How to Read API Responses

### Understanding the Response Structure

When you query APISIX Admin API, responses look like:

```json
{
  "list": [...],     // Array of routes/consumers
  "total": 857       // Total count
}
```

Or for single item:

```json
{
  "key": "...",          // etcd storage key
  "value": {...},        // The actual config
  "modifiedIndex": 16,   // etcd version tracking
  "createdIndex": 16     // etcd version when created
}
```

The important part is always in `value` - that's your actual route/consumer config.

---

## Commands Used (Read-Only, Safe to Practice)

```bash
# 1. Port-forward to access APISIX Admin API
kubectl port-forward -n apisix-v7 svc/apisix-admin 9180:9180 &

# 2. Get total route count
curl -s -H "X-API-KEY: <API_KEY>" \
  http://localhost:9180/apisix/admin/routes | jq '.total'

# 3. Get first route (for learning)
curl -s -H "X-API-KEY: <API_KEY>" \
  http://localhost:9180/apisix/admin/routes | jq '.list[0]'

# 4. Get specific route by ID
curl -s -H "X-API-KEY: <API_KEY>" \
  http://localhost:9180/apisix/admin/routes/00000000000000020419

# 5. Get first consumer
curl -s -H "X-API-KEY: <API_KEY>" \
  http://localhost:9180/apisix/admin/consumers | jq '.list[0]'

# 6. Get specific consumer by username
curl -s -H "X-API-KEY: <API_KEY>" \
  http://localhost:9180/apisix/admin/consumers/DHABP00138

# 7. Clean up - stop port-forward
kill <PORT_FORWARD_PID>
```

---

## Key Takeaways

1. **Routes** = Rules for matching requests and forwarding to backends
2. **Upstream** = Backend server configuration (where, how many, load balancing)
3. **Plugins** = Add authentication, transformation, rate limiting, etc.
4. **Consumers** = Authenticated users/apps with credentials
5. **Order matters**: Consumer plugins vs Route plugins have different scopes
6. **Upstream nodes** can be multiple servers with weights for load balancing
7. **Proxy-rewrite** lets you transform requests before sending to backend
8. **JWT exp: 20** means 20 SECONDS (very short for security)
9. **Always check status: 1** to ensure route is active

---

## Practice Questions to Test Understanding

1. What happens if a route has `status: 0`?
2. If upstream has 2 nodes with weights 3 and 1, how is traffic split?
3. What's the difference between jwt-auth in consumer vs route plugins?
4. Why does our route change `/v1/healthpro-logout` to `/api/method/...`?
5. What happens if JWT token is 25 seconds old (exp: 20)?
6. Can one consumer access multiple routes?
7. What's the purpose of `pass_host: "pass"`?
8. Why might a consumer have both JWT and Basic auth?

### Answers:
1. Route is disabled - won't match any requests
2. Node 1: 75%, Node 2: 25% (3/(3+1) and 1/(3+1))
3. Consumer = identity credentials, Route = authentication requirement
4. Backend uses different URL structure than client-facing API
5. Rejected - token expired (no grace period)
6. Yes - one consumer can call any route that accepts their auth method
7. Keeps original Host header from client request
8. Flexibility - different apps use different auth methods
