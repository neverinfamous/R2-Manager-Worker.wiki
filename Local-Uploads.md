# Local Uploads `BETA`

R2 Local Uploads is a per-bucket setting that improves upload performance by writing data to storage infrastructure geographically closer to the client, with asynchronous replication to the primary storage location.

## Overview

When enabled, Local Uploads can provide:

- **Up to 75% reduction in upload TTFB** (Time to First Byte)
- **No additional cost** — standard Class A operation pricing applies
- **Transparent replication** — data is asynchronously replicated after the initial write
- **Per-bucket control** — enable or disable independently for each bucket

## Enabling Local Uploads

### Via Web UI

1. Navigate to the bucket list
2. Locate the **Local Uploads** toggle on the bucket card:
   - **Grid view** — toggle appears in its own row above the action buttons
   - **List view** — toggle appears inline in the actions column
3. Click the toggle to enable or disable

The toggle shows the current status and updates optimistically. If the API call fails, the toggle reverts automatically.

### Via API

```bash
# Check current status
curl https://YOUR_DOMAIN/api/local-uploads/my-bucket

# Enable local uploads
curl -X PUT https://YOUR_DOMAIN/api/local-uploads/my-bucket \
  -H "Content-Type: application/json" \
  -d '{"enabled": true}'

# Disable local uploads
curl -X PUT https://YOUR_DOMAIN/api/local-uploads/my-bucket \
  -H "Content-Type: application/json" \
  -d '{"enabled": false}'
```

## How It Works

```
Normal Upload:
Client ──────────────────────────────────► R2 Primary Storage
                                           (may be far away)

Local Upload:
Client ──► Nearby Edge Storage ──async──► R2 Primary Storage
           (fast write)                   (background replication)
```

1. **Client uploads** to the nearest Cloudflare edge location
2. **Edge storage accepts** the write immediately (low latency)
3. **Asynchronous replication** copies the object to the primary R2 storage location
4. **Reads are consistent** — objects are available from primary storage after replication completes

## Limitations

- **Not available for jurisdictional buckets** — buckets with jurisdictional restrictions cannot use local uploads
- **Beta feature** — behavior and availability may change
- **Eventual consistency** — there is a brief window between the local write and primary replication where the object may not be available from primary storage

## Best Practices

1. **Enable for upload-heavy buckets** — greatest benefit for buckets receiving frequent writes
2. **Test with non-critical data first** — verify behavior before enabling on production buckets
3. **Monitor your metrics** — use the [Metrics Dashboard](Metrics-Dashboard) to track upload performance changes
4. **Combine with chunked uploads** — local uploads work with the existing chunked upload system for large files

## API Reference

### GET `/api/local-uploads/:bucketName`

Retrieve the local uploads status for a bucket.

**Response:**

```json
{
  "success": true,
  "result": {
    "enabled": true
  }
}
```

### PUT `/api/local-uploads/:bucketName`

Enable or disable local uploads for a bucket.

**Request Body:**

```json
{
  "enabled": true
}
```

**Response:**

```json
{
  "success": true,
  "result": {
    "enabled": true
  }
}
```

**Error Responses:**

- `400 Bad Request` — missing or invalid `enabled` boolean field
- `500 Internal Server Error` — Cloudflare API error

## Troubleshooting

### Toggle Shows Error

**Problem:** The toggle shows a warning icon (⚠) after clicking.

**Solutions:**

1. Check your network connection
2. Verify the bucket still exists
3. Confirm your API token has R2 write permissions
4. Check if the bucket has jurisdictional restrictions (not supported)

### Setting Doesn't Persist

**Problem:** The toggle reverts after enabling.

**Solutions:**

1. Check the browser console for API errors
2. Verify the worker is deployed with the local uploads route
3. Ensure the Cloudflare API token has the required permissions

## Related

- **[Bucket Management](Bucket-Management)** — Create and manage buckets
- **[File Operations](File-Operations)** — Upload, download, and manage files
- **[Metrics Dashboard](Metrics-Dashboard)** — Monitor performance and usage
- **[Object Lifecycles](Object-Lifecycles)** — Automate expiration and storage transitions
