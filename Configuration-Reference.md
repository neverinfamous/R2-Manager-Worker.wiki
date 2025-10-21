# Configuration Reference

Complete reference for all configuration options in R2-Manager-Worker.

## Environment Variables (.env)

Environment variables for frontend development, stored in `.env` file.

### VITE_WORKER_API

**Type:** String (URL)  
**Required:** No  
**Default:** `window.location.origin` (same domain as frontend)

The base URL for Worker API endpoints.

**Development:**
```env
VITE_WORKER_API=http://localhost:8787
```

**Production:**
```env
# Option 1: Omit to use same domain
# (Frontend and Worker deployed together)

# Option 2: Specify deployed Worker URL
VITE_WORKER_API=https://your-worker.workers.dev

# Option 3: Use custom domain
VITE_WORKER_API=https://api.yourdomain.com
```

**Notes:**
- Vite automatically injects this as `import.meta.env.VITE_WORKER_API`
- Must start with `http://` or `https://`
- No trailing slash

---

## Worker Secrets

Secrets stored securely in Cloudflare Workers, set via `wrangler secret put`.

### ACCOUNT_ID

**Type:** String (UUID)  
**Required:** Yes

Your Cloudflare account ID.

**Where to find:**
- Go to [Cloudflare Dashboard](https://dash.cloudflare.com/)
- Select your account
- Find Account ID in right sidebar or under **Account Home**

**Set secret:**
```bash
npx wrangler secret put ACCOUNT_ID
```

**Example:**
```
abc123def456ghi789jkl012mno345pq
```

---

### CF_EMAIL

**Type:** String (Email)  
**Required:** Yes

Your Cloudflare account email address.

**Set secret:**
```bash
npx wrangler secret put CF_EMAIL
```

**Example:**
```
you@example.com
```

---

### API_KEY

**Type:** String (API Token)  
**Required:** Yes

Cloudflare API token with appropriate permissions for Workers, R2, and D1.

**How to create:**
1. Go to [API Tokens page](https://dash.cloudflare.com/profile/api-tokens)
2. Click **Create Token**
3. Find **Edit Cloudflare Workers** template
4. Click **Use template**
5. Add required permissions:
   - Account → Workers Scripts → Edit
   - Account → Workers KV Storage → Edit
   - Account → Workers R2 Storage → Edit
   - Account → D1 → Edit
   - Zone → Workers Routes → Edit (if using custom domain)
6. Set **Account Resources** to your account
7. Set **Zone Resources** to your domain (if applicable)
8. Click **Continue to summary** → **Create Token**
9. **Copy the token immediately** (won't be shown again)

**Set secret:**
```bash
npx wrangler secret put API_KEY
```

**Example format:**
```
abcdef123456789_EXAMPLE_TOKEN_xyz
```

---

### TEAM_DOMAIN

**Type:** String (URL)  
**Required:** Yes

Your Cloudflare Zero Trust team domain for JWT validation.

**Where to find:**
- Go to [Zero Trust Dashboard](https://one.dash.cloudflare.com/)
- Navigate to **Settings** → **Custom Pages**
- Team domain shown at top of page

**Set secret:**
```bash
npx wrangler secret put TEAM_DOMAIN
```

**Format:**
```
https://yourteam.cloudflareaccess.com
```

**Important:**
- Must include `https://`
- Must include full domain
- No trailing slash

---

### POLICY_AUD

**Type:** String  
**Required:** Yes

Application Audience (AUD) Tag from Cloudflare Access for JWT validation.

**Where to find:**
1. Go to Zero Trust → **Access** → **Applications**
2. Select your R2 Manager application
3. On **Overview** tab, find **Application Audience (AUD) Tag**
4. Copy the value

**Set secret:**
```bash
npx wrangler secret put POLICY_AUD
```

**Example format:**
```
a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0
```

---

### URL_SIGNING_KEY

**Type:** String  
**Required:** No (auto-generated if not set)  
**Default:** Random string

Secret key used to sign download URLs for secure file sharing.

**Set secret:**
```bash
npx wrangler secret put URL_SIGNING_KEY
```

**Recommendation:**
- Use a long, random string
- At least 32 characters
- Include letters, numbers, and symbols

**Example:**
```bash
# Generate a random key
openssl rand -base64 32
```

**Notes:**
- If you change this key, all existing signed URLs become invalid
- Keep this secret secure - anyone with this key can generate valid download URLs

---

## Wrangler Configuration (wrangler.toml)

Configuration file for Cloudflare Workers deployment.

### Basic Configuration

```toml
name = "r2-manager-worker"
main = "worker/index.ts"
compatibility_date = "2024-01-01"
node_compat = true
```

| Field | Description | Required |
|-------|-------------|----------|
| `name` | Worker name (also used in workers.dev URL) | Yes |
| `main` | Entry point file for Worker | Yes |
| `compatibility_date` | Cloudflare Workers compatibility date | Yes |
| `node_compat` | Enable Node.js compatibility (for jose library) | Yes |

---

### R2 Bucket Binding

Binds an R2 bucket to your Worker.

```toml
[[r2_buckets]]
binding = "BUCKET"
bucket_name = "your-bucket-name"
```

| Field | Description | Required |
|-------|-------------|----------|
| `binding` | Variable name in Worker code | Yes |
| `bucket_name` | Name of R2 bucket (must exist) | Yes |

**Important:**
- `bucket_name` must exactly match your created R2 bucket (case-sensitive)
- Create bucket first: `npx wrangler r2 bucket create your-bucket-name`
- Bucket naming requirements:
  - Only lowercase letters (a-z), numbers (0-9), and hyphens (-)
  - Cannot begin or end with a hyphen
  - Must be 3-63 characters

---

### D1 Database Binding

Binds a D1 database to your Worker.

```toml
[[d1_databases]]
binding = "DB"
database_name = "your-database-name"
database_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

| Field | Description | Required |
|-------|-------------|----------|
| `binding` | Variable name in Worker code | Yes |
| `database_name` | Friendly name for database | Yes |
| `database_id` | UUID of D1 database | Yes |

**How to get database_id:**
1. Create database: `npx wrangler d1 create your-database-name`
2. Copy `database_id` from output
3. Or list databases: `npx wrangler d1 list`

**Initialize schema:**
```bash
npx wrangler d1 execute your-database-name --remote --file=worker/schema.sql
```

---

### Custom Domain Routes

Configure custom domain routing for your Worker.

#### Option 1: Custom Domain (Recommended)

Automatically creates DNS records and SSL certificates.

```toml
[[routes]]
pattern = "r2.yourdomain.com"
custom_domain = true
```

**Requirements:**
- Domain must be managed by Cloudflare
- DNS will be automatically configured
- SSL certificate auto-provisioned

#### Option 2: Manual Route

Use existing DNS records with specific route patterns.

```toml
[[routes]]
pattern = "r2.yourdomain.com/*"
zone_name = "yourdomain.com"
```

**Requirements:**
- DNS records must be manually configured
- Zone must exist in your Cloudflare account

#### Workers.dev Subdomain

Enabled by default - no configuration needed.

Your Worker is automatically available at:
```
https://r2-manager-worker.<your-subdomain>.workers.dev
```

To disable workers.dev:
```toml
workers_dev = false
```

---

### Assets Configuration

For serving static frontend files (handled automatically by Wrangler).

```toml
[assets]
directory = "dist"
binding = "ASSETS"
```

| Field | Description | Default |
|-------|-------------|---------|
| `directory` | Folder containing built frontend | `"dist"` |
| `binding` | Variable name in Worker code | `"ASSETS"` |

**Notes:**
- Assets are served directly from Workers
- Cached at Cloudflare's edge
- Automatically configured by Wrangler

---

## Complete Example Configuration

### .env

```env
# Local development only
VITE_WORKER_API=http://localhost:8787
```

### wrangler.toml

```toml
# Basic configuration
name = "r2-manager-worker"
main = "worker/index.ts"
compatibility_date = "2024-01-01"
node_compat = true

# R2 bucket binding
[[r2_buckets]]
binding = "BUCKET"
bucket_name = "my-r2-bucket"

# D1 database binding
[[d1_databases]]
binding = "DB"
database_name = "my-r2-database"
database_id = "12345678-1234-1234-1234-123456789abc"

# Custom domain (production)
[[routes]]
pattern = "r2.example.com"
custom_domain = true

# Assets configuration (automatic)
[assets]
directory = "dist"
binding = "ASSETS"
```

### Secrets

```bash
# Set all required secrets
npx wrangler secret put ACCOUNT_ID
npx wrangler secret put CF_EMAIL
npx wrangler secret put API_KEY
npx wrangler secret put TEAM_DOMAIN
npx wrangler secret put POLICY_AUD
```

---

## Viewing Current Configuration

### List secrets

```bash
npx wrangler secret list
```

**Output:**
```
ACCOUNT_ID (set)
CF_EMAIL (set)
API_KEY (set)
TEAM_DOMAIN (set)
POLICY_AUD (set)
```

**Note:** Secret values are never displayed, only whether they're set.

### View wrangler.toml

```bash
cat wrangler.toml
```

### Check environment variables

**Frontend (.env):**
```bash
cat .env
```

**Note:** Never commit `.env` to version control.

---

## Updating Configuration

### Update secret

```bash
npx wrangler secret put SECRET_NAME
# Enter new value when prompted
```

### Delete secret

```bash
npx wrangler secret delete SECRET_NAME
```

### Update wrangler.toml

Edit `wrangler.toml` directly, then redeploy:
```bash
npx wrangler deploy
```

**Note:** Changes to `wrangler.toml` require redeployment to take effect.

---

## Configuration Best Practices

### ✅ DO

- Keep secrets in Wrangler (never in code)
- Use `.env` only for local development
- Add `.env` to `.gitignore`
- Document configuration changes
- Test configuration in production after changes
- Use descriptive names for buckets and databases
- Keep `compatibility_date` updated

### ❌ DON'T

- Commit secrets to version control
- Share API tokens publicly
- Use production secrets in development
- Hard-code configuration values
- Leave `TEAM_DOMAIN` without `https://`
- Use uppercase letters in bucket names
- Forget to initialize D1 schema

---

## Environment-Specific Configuration

### Local Development

```toml
# wrangler.toml - local bindings work automatically
```

```bash
# Start local dev (no secrets needed)
npx wrangler dev --local
```

### Production

```toml
# wrangler.toml - same configuration
```

```bash
# Deploy with remote bindings
npx wrangler deploy
```

**Key differences:**
- Local uses simulated R2 and D1
- Production uses actual Cloudflare resources
- Secrets only required for production

---

## TypeScript Environment Types

Secrets and bindings are typed in `worker/index.ts`:

```typescript
export interface Env {
  // Bindings
  R2: R2Bucket
  ASSETS: Fetcher
  DB: D1Database
  
  // Secrets
  CF_EMAIL: string
  API_KEY: string
  ACCOUNT_ID: string
  TEAM_DOMAIN: string
  POLICY_AUD: string
  URL_SIGNING_KEY: string
}
```

**Benefits:**
- Type-safe access to configuration
- Autocomplete in IDE
- Compile-time validation

---

## Troubleshooting Configuration

### Verify secrets are set

```bash
npx wrangler secret list
```

### Test Worker locally

```bash
npx wrangler dev --local
```

### Test Worker with production bindings

```bash
npx wrangler dev --remote
```

### View deployed configuration

```bash
npx wrangler deployments list
```

### Check logs

```bash
npx wrangler tail
```

---

## Additional Resources

- [Wrangler Configuration Docs](https://developers.cloudflare.com/workers/wrangler/configuration/)
- [Workers Secrets](https://developers.cloudflare.com/workers/configuration/secrets/)
- [R2 Bindings](https://developers.cloudflare.com/r2/api/workers/workers-api-usage/)
- [D1 Bindings](https://developers.cloudflare.com/d1/get-started/)
- [Custom Domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)

