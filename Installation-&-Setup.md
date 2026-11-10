# Installation & Setup

This guide will walk you through deploying your own instance of R2-Manager-Worker to Cloudflare's edge network.

## Prerequisites

Before you begin, ensure you have:

- [Cloudflare account](https://dash.cloudflare.com/sign-up) (Free tier works!)
- [Node.js](https://nodejs.org/) 20+ and npm
- [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/) 4.36.0+ installed globally
- Domain managed by Cloudflare (optional - can use Workers.dev subdomain)

**Optional - Rate Limiting:**

- Cloudflare Workers paid plan (rate limiting not available on free tier)
- All other features work perfectly fine without it

### Upload Size Limits by Plan

This application supports uploads up to 500MB per file, but **Cloudflare enforces plan-based limits**:

- **Free/Pro Plans:** 100MB maximum per file
- **Business Plan:** 200MB maximum per file
- **Enterprise Plan:** 500MB maximum per file

If you attempt to upload files larger than your plan allows, Cloudflare will reject the upload.

## Step 1: Clone the Repository

```bash
git clone https://github.com/neverinfamous/R2-Manager-Worker.git
cd R2-Manager-Worker
```

## Step 2: Install Dependencies

```bash
npm install
```

## Step 3: Configure Environment

Copy the template and configure for local development:

```bash
cp .env.example .env
```

Edit `.env` and set:

```
VITE_WORKER_API=http://localhost:8787
```

For production, you can either:

- Omit `VITE_WORKER_API` to use the same domain as your frontend
- Set it to your deployed Worker URL

## Step 4: Configure Wrangler

Copy the Wrangler configuration template:

```bash
cp wrangler.toml.example wrangler.toml
```

Edit `wrangler.toml` and update these fields:

```toml
name = "r2-manager-worker"
main = "worker/index.ts"
compatibility_date = "2024-01-01"

# R2 Bucket binding
[[r2_buckets]]
binding = "BUCKET"
bucket_name = "your-bucket-name"  # Replace with your bucket name
```

**Optional - Rate Limiting Configuration:**

The `wrangler.toml.example` includes rate limiting bindings pre-configured. These are optional and require:

- Wrangler 4.36.0 or later
- Cloudflare Workers paid plan

If you have a paid plan, the rate limiting bindings are already included in the example file. If you don't have a paid plan, simply leave them in place - the application will detect they're not available and work without rate limiting.

## Step 5: Create Cloudflare Resources

### Login to Cloudflare

```bash
npx wrangler login
```

This will open a browser window for authentication.

### Create R2 Bucket

```bash
npx wrangler r2 bucket create your-bucket-name
```

**Bucket naming requirements:**

- Only lowercase letters (a-z), numbers (0-9), and hyphens (-)
- Cannot begin or end with a hyphen
- Must be 3-63 characters in length

## Step 6: Configure Cloudflare Access (Zero Trust)

Navigate to [Cloudflare Zero Trust](https://one.dash.cloudflare.com/):

### Add GitHub as Identity Provider

1. In GitHub, go to **Settings** → **Developer Settings** → **OAuth Apps** → **New OAuth App**
2. Enter an **Application name** (e.g., "R2 Manager")
3. Set **Homepage URL** to: `https://<your-team-name>.cloudflareaccess.com`
4. Set **Authorization callback URL** to: `https://<your-team-name>.cloudflareaccess.com/cdn-cgi/access/callback`
5. Click **Register application** and copy the **Client ID** and **Client Secret**
6. In Zero Trust dashboard, go to **Settings** → **Authentication** → **Login methods** → **Add new** → **GitHub**
7. Paste your GitHub **Client ID** and **Client Secret**, then click **Save**
8. Test the connection by clicking **Test** next to your GitHub login method

### Create Access Application

1. Go to **Access** → **Applications** → **Add an application** → **Self-hosted**
2. **Application name:** "R2 Manager" (or your preference)
3. **Session Duration:** 24 hours (or your preference)
4. Click **Add public hostname**
5. Select your domain and enter the subdomain (e.g., `r2.yourdomain.com` or use `workers.dev`)
6. Click **Next**

### Configure Access Policies

**Allow Policy:**

1. **Policy name:** "Allow authenticated users"
2. **Action:** Allow
3. **Include:** Select your GitHub identity provider (or specific emails/groups)
4. Click **Next**

**Bypass Policy (for static assets):**

1. Create a second policy
2. **Policy name:** "Bypass static assets"
3. **Action:** Bypass
4. **Include:** Everyone
5. **Path:** `/site.webmanifest`, `/favicon.ico`, `/logo.png`, and other public assets

### Save Configuration Values

After saving the application:

1. Go to **Applications** → select your app → **Overview**
2. Copy the **Application Audience (AUD) Tag** (you'll need this for `POLICY_AUD`)
3. Your **Team Domain** is shown in **Settings** → **Custom Pages** (e.g., `yourteam.cloudflareaccess.com`)

## Step 7: Set Worker Secrets

Set each secret individually using `npx wrangler secret put`. You'll be prompted to enter each value:

```bash
npx wrangler secret put ACCOUNT_ID
npx wrangler secret put CF_EMAIL
npx wrangler secret put API_KEY
npx wrangler secret put TEAM_DOMAIN
npx wrangler secret put POLICY_AUD
# Optional: comma-separated list of additional trusted CORS origins (same-origin is allowed by default)
# npx wrangler secret put ALLOWED_ORIGINS
```

### Where to Find These Values

**`ACCOUNT_ID`:**

- Go to [Cloudflare Dashboard](https://dash.cloudflare.com/) → Select your account
- Find your Account ID in the right sidebar or under **Account Home**

**`CF_EMAIL`:**

- Your Cloudflare account login email address

**`API_KEY`:**
Create an API token with proper permissions:

1. Go to [API Tokens page](https://dash.cloudflare.com/profile/api-tokens)
2. Click **Create Token** → Find **Edit Cloudflare Workers** → Click **Use template**
3. **Required permissions:**
   - Account → Workers Scripts → Edit
   - Account → Workers KV Storage → Edit
   - Account → Workers R2 Storage → Edit
   - Zone → Workers Routes → Edit (if using custom domain)
4. Set **Account Resources** to the account you want to deploy to
5. Set **Zone Resources** to your domain (if using custom domain)
6. Click **Continue to summary** → **Create Token**
7. **Copy the token immediately** (you won't be able to see it again)

**`TEAM_DOMAIN`:**

- In Zero Trust dashboard, go to **Settings** → **Custom Pages**
- Your team domain is shown at the top (format: `https://yourteam.cloudflareaccess.com`)
- Enter the **full URL** including `https://`

**`POLICY_AUD`:**

- Go to **Access** → **Applications** → Select your R2 Manager application
- On the **Overview** tab, copy the **Application Audience (AUD) Tag**

## Step 8: Deploy

### Build Frontend

```bash
npm run build
```

This creates an optimized production build in the `dist/` folder.

### Deploy to Cloudflare

```bash
npx wrangler deploy
```

The deployment will automatically:

- Upload your Worker script to Cloudflare's global network
- Bind your R2 bucket
- Configure routes based on your `wrangler.toml` settings
- Make your secrets available to the Worker

### Access Your Application

Your app is now live! Access it at:

- **Custom domain** (if configured in `wrangler.toml`): `https://your-subdomain.your-domain.com`
- **Workers.dev subdomain**: `https://r2-manager-worker.<your-subdomain>.workers.dev`

## Custom Domain Configuration

To use a custom domain, add this to your `wrangler.toml`:

**Option 1: Custom Domain (recommended)**

```toml
[[routes]]
pattern = "r2.yourdomain.com"
custom_domain = true
```

**Option 2: Route with existing DNS**

```toml
[[routes]]
pattern = "r2.yourdomain.com/*"
zone_name = "yourdomain.com"
```

**Note:** Your domain must be active on Cloudflare. Custom domains automatically create DNS records and SSL certificates.

## Next Steps

- Read the **[Configuration Reference](Configuration-Reference)** to understand all available options
- Check out the **[API Reference](API-Reference)** to learn about available endpoints
- Review **[Authentication & Security](Authentication-&-Security)** to understand how Zero Trust works
- Visit the **[Troubleshooting](Troubleshooting)** guide if you encounter any issues

---

**Need help?** Check the [Troubleshooting](Troubleshooting) page or [open an issue](https://github.com/neverinfamous/R2-Manager-Worker/issues) on GitHub.
