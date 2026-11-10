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

Cloudflare API token with appropriate permissions for Workers and R2.

**How to create:**

1. Go to [API Tokens page](https://dash.cloudflare.com/profile/api-tokens)
2. Click **Create Token**
3. Find **Edit Cloudflare Workers** template
4. Click **Use template**
5. Add required permissions:
   - Account → Workers Scripts → Edit
   - Account → Workers KV Storage → Edit
   - Account → Workers R2 Storage → Edit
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

### ALLOWED_ORIGINS

**Type:** String (Comma-separated URLs)  
**Required:** No  
**Default:** Same-origin (`url.origin`)

Comma-separated list of additional trusted origins allowed to make credentialed cross-origin requests (`Access-Control-Allow-Origin` + `Access-Control-Allow-Credentials: true`) and state-changing API requests (`POST`, `PUT`, `PATCH`, `DELETE`).

**Set secret:**

```bash
npx wrangler secret put ALLOWED_ORIGINS
```

**Example format:**

```
https://r2.yourdomain.com,https://admin.yourdomain.com
```

**Notes:**

- Same-origin requests (`origin === url.origin`) are always permitted by default in production
- In local mock development (`localhost` / `127.0.0.1` without production credentials), `http://localhost:*` and `http://127.0.0.1:*` origins are automatically allowed
- Only origins in this allowlist (or same-origin) receive credentialed CORS headers; untrusted cross-origin state-changing requests are rejected with `403 Forbidden`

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

| Field                | Description                                     | Required |
| -------------------- | ----------------------------------------------- | -------- |
| `name`               | Worker name (also used in workers.dev URL)      | Yes      |
| `main`               | Entry point file for Worker                     | Yes      |
| `compatibility_date` | Cloudflare Workers compatibility date           | Yes      |
| `node_compat`        | Enable Node.js compatibility (for jose library) | Yes      |

---

### R2 Bucket Binding

Binds an R2 bucket to your Worker.

```toml
[[r2_buckets]]
binding = "BUCKET"
bucket_name = "your-bucket-name"
```

| Field         | Description                    | Required |
| ------------- | ------------------------------ | -------- |
| `binding`     | Variable name in Worker code   | Yes      |
| `bucket_name` | Name of R2 bucket (must exist) | Yes      |

**Important:**

- `bucket_name` must exactly match your created R2 bucket (case-sensitive)
- Create bucket first: `npx wrangler r2 bucket create your-bucket-name`
- Bucket naming requirements:
  - Only lowercase letters (a-z), numbers (0-9), and hyphens (-)
  - Cannot begin or end with a hyphen
  - Must be 3-63 characters

---

### Rate Limiting Configuration

Configure rate limiting bindings to protect API endpoints from abuse.

```toml
[[ratelimits]]
name = "RATE_LIMITER_READ"
namespace_id = "1001"
simple = { limit = 100, period = 60 }

[[ratelimits]]
name = "RATE_LIMITER_WRITE"
namespace_id = "1002"
simple = { limit = 30, period = 60 }

[[ratelimits]]
name = "RATE_LIMITER_DELETE"
namespace_id = "1003"
simple = { limit = 10, period = 60 }
```

| Field           | Description                                                 | Required |
| --------------- | ----------------------------------------------------------- | -------- |
| `name`          | Binding name used in Worker code                            | Yes      |
| `namespace_id`  | Unique identifier for this rate limiter (can be any number) | Yes      |
| `simple.limit`  | Maximum number of requests allowed                          | Yes      |
| `simple.period` | Time period in seconds                                      | Yes      |

**Rate Limit Tiers:**

| Binding               | Tier   | Default Limit | Period     | Operations                                         |
| --------------------- | ------ | ------------- | ---------- | -------------------------------------------------- |
| `RATE_LIMITER_READ`   | READ   | 300 requests  | 60 seconds | GET operations (list buckets, files, search)       |
| `RATE_LIMITER_WRITE`  | WRITE  | 100 requests  | 60 seconds | POST/PATCH operations (uploads, renames, moves)    |
| `RATE_LIMITER_DELETE` | DELETE | 30 requests   | 60 seconds | DELETE operations (delete buckets, files, folders) |

**Key Features:**

- **Per-User Enforcement**: Rate limits apply independently to each authenticated user (by email)
- **Per-Location**: Limits are enforced at each Cloudflare location separately
- **Eventually Consistent**: Counters are eventually consistent across the network
- **Automatic Bypass**: Rate limiting is automatically disabled for localhost development

**Requirements:**

- Wrangler CLI version 4.36.0 or later (check with `npx wrangler --version`)
- Cloudflare Workers paid plan (rate limiting not available on free tier)

**How to Enable:**

1. Ensure you have Wrangler 4.36.0+: `npm install -D wrangler@latest`
2. Upgrade to Workers paid plan at [Cloudflare Dashboard](https://dash.cloudflare.com/)
3. Add the rate limiting bindings shown above to your `wrangler.toml`
4. Deploy: `npx wrangler deploy`

**If you don't have a paid plan:**

- The application will work perfectly fine without rate limiting
- Rate limiting is optional and automatically disabled if bindings aren't configured
- All other features remain fully functional

**Modifying Rate Limits:**

To change rate limits, edit the `limit` or `period` values and redeploy:

```toml
# Example: Increase read limit to 200 requests per 60 seconds
[[ratelimits]]
name = "RATE_LIMITER_READ"
namespace_id = "1001"
simple = { limit = 200, period = 60 }
```

**Important Notes:**

- `namespace_id` values must be unique within your Worker but can be any number
- Changes require redeployment: `npx wrangler deploy`
- Rate limit counters reset immediately after the period expires
- There is no cumulative or rolling window - limits are per fixed time period

---

### AI Binding Configuration

Enable Cloudflare AI services for AI Search integration.

```toml
[ai]
binding = "AI"
```

| Field     | Description                                | Required            |
| --------- | ------------------------------------------ | ------------------- |
| `binding` | Variable name in Worker code for AI access | Yes (for AI Search) |

**What this enables:**

- AI Search (AutoRAG) queries via Workers AI binding
- Semantic search across R2 bucket contents
- AI-powered question answering

**Requirements:**

- Cloudflare Workers paid plan (AI features not available on free tier)
- AI Search instance created in Cloudflare Dashboard

**If you don't have AI Search configured:**

- The AI Search feature will show a link to the Cloudflare Dashboard for setup
- All other R2 Manager features work without this binding
- The application gracefully falls back when AI binding is not present

**Creating an AI Search Instance:**

1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/) → AI → AI Search
2. Click "Create" and select your R2 bucket as the data source
3. Configure embedding and generation models
4. Wait for initial indexing to complete
5. The instance will appear in R2 Manager's AI Search panel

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

#### Workers.dev Subdomain & Preview URLs

Disabled by default in `wrangler.toml.example` (`workers_dev = false` and `preview_urls = false`) for security when using a custom domain.

If you deploy without a custom domain and enable `workers_dev = true`, your Worker will be available at:

```
https://r2-manager-worker.<your-subdomain>.workers.dev
```

> **Security Warning:** If you enable `workers_dev = true` or `preview_urls = true`, ensure your Cloudflare Access application policy explicitly covers those `*.workers.dev` and preview hostnames in addition to any custom domain.

```toml
workers_dev = false
preview_urls = false
```

---

### Assets Configuration

For serving static frontend files (handled automatically by Wrangler).

```toml
[assets]
directory = "dist"
binding = "ASSETS"
```

| Field       | Description                      | Default    |
| ----------- | -------------------------------- | ---------- |
| `directory` | Folder containing built frontend | `"dist"`   |
| `binding`   | Variable name in Worker code     | `"ASSETS"` |

**Notes:**

- Assets are served directly from Workers
- Cached at Cloudflare's edge
- Automatically configured by Wrangler

---

## Hiding Buckets

You can configure R2 Bucket Manager to hide specific buckets from the UI. This is useful for:

- System or internal buckets that shouldn't be modified
- Buckets managed by other applications
- Sensitive buckets that require different access controls
- Backup or archive buckets that don't need regular access

### Configuration

Hidden buckets are defined in the `systemBuckets` array in `worker/index.ts`.

**Location:** `worker/index.ts` (around line 373)

**Default configuration:**

```typescript
const systemBuckets = ["r2-bucket", "sqlite-mcp-server-wiki"];
```

### How to Hide Buckets

1. **Edit `worker/index.ts`:**

   ```typescript
   // Locate this section in the file
   const systemBuckets = [
     "r2-bucket",
     "sqlite-mcp-server-wiki",
     "your-bucket-name",
   ];
   ```

2. **Add your bucket name(s) to the array:**

   ```typescript
   const systemBuckets = [
     "r2-bucket",
     "sqlite-mcp-server-wiki",
     "blog-wiki", // Add your bucket name
     "internal-data", // Add multiple buckets
     "system-backups", // as needed
   ];
   ```

3. **Deploy the changes:**
   ```bash
   npx wrangler deploy
   ```

### Example Use Cases

#### Hide a single bucket

```typescript
const systemBuckets = ["r2-bucket", "sqlite-mcp-server-wiki", "blog-wiki"];
```

#### Hide multiple buckets

```typescript
const systemBuckets = [
  "r2-bucket",
  "sqlite-mcp-server-wiki",
  "wiki-content",
  "cdn-assets",
  "backup-2024",
  "internal-logs",
];
```

#### Hide all system buckets with a naming pattern

If your system buckets follow a naming pattern, you could modify the filter logic:

```typescript
// Example: Hide all buckets starting with 'system-' or 'internal-'
const filteredBuckets = (data.result.buckets || []).filter(
  (b: { name: string }) => {
    const isSystemBucket = systemBuckets.includes(b.name);
    const hasSystemPrefix =
      b.name.startsWith("system-") || b.name.startsWith("internal-");
    return !isSystemBucket && !hasSystemPrefix;
  },
);
```

### Important Notes

- **Hidden buckets are completely filtered** - They won't appear in the UI or be accessible through the R2 Manager
- **Bucket names are case-sensitive** - Ensure exact matches including capitalization
- **Changes require deployment** - Edit and redeploy to apply changes
- **No runtime configuration** - This setting must be configured in code (not via environment variables)
- **Hidden ≠ Deleted** - Buckets still exist in your account and can be accessed via Cloudflare Dashboard or API

### Security Considerations

Hiding buckets provides **UI-level filtering only**. It does not:

- Restrict API access to the buckets
- Provide additional security controls
- Prevent access via Cloudflare Dashboard or API

For true access restrictions, use:

- Cloudflare Access policies
- R2 bucket policies
- API token permissions

### Verifying Configuration

After deployment, verify the buckets are hidden:

1. **Access your R2 Manager UI**
2. **Check the bucket list** - Hidden buckets should not appear
3. **Check browser console** - No errors should appear related to bucket filtering

### Troubleshooting

**Bucket still appears after deployment:**

- Verify bucket name matches exactly (case-sensitive)
- Clear browser cache and reload
- Check deployment succeeded: `npx wrangler deployments list`

**Added bucket but deployment failed:**

- Check TypeScript syntax is correct
- Ensure array syntax is valid (commas between items)
- Run `npm run build` locally to catch errors before deployment

**Want to temporarily show hidden buckets:**

- Comment out the bucket name in the array:
  ```typescript
  const systemBuckets = [
    "r2-bucket",
    // 'blog-wiki',  // Temporarily shown
    "sqlite-mcp-server-wiki",
  ];
  ```
- Redeploy to apply changes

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

- Local uses simulated R2
- Production uses actual Cloudflare resources
- Secrets only required for production

---

## TypeScript Environment Types

Secrets and bindings are typed in `worker/index.ts`:

```typescript
export interface Env {
  // Bindings
  R2: R2Bucket;
  ASSETS: Fetcher;

  // Secrets
  CF_EMAIL: string;
  API_KEY: string;
  ACCOUNT_ID: string;
  TEAM_DOMAIN: string;
  POLICY_AUD: string;
  ALLOWED_ORIGINS?: string;
  URL_SIGNING_KEY?: string;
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
- [Custom Domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)
