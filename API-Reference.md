# API Reference

Complete reference for all API endpoints provided by R2-Manager-Worker.

## Base URL

All API endpoints are relative to your Worker's base URL:

```
https://YOUR_DOMAIN/api
```

For local development: `http://localhost:8787/api`

## Authentication

All API endpoints (except signed file downloads) require a valid Cloudflare Access JWT token. This is automatically handled by Cloudflare Access when users authenticate via the web interface.

The JWT token is passed in the `cf-access-jwt-assertion` cookie or header.

## Response Format

All responses are JSON with the following general structure:

**Success Response:**
```json
{
  "success": true,
  "result": { ... }
}
```

**Error Response:**
```json
{
  "error": "Error message description",
  "details": "Additional error details (optional)"
}
```

---

## Bucket Management

### List Buckets

List all R2 buckets in your account.

```http
GET /api/buckets
```

**Response:**
```json
{
  "result": {
    "buckets": [
      {
        "name": "my-bucket",
        "creation_date": "2024-01-01T00:00:00.000Z",
        "size": 1048576
      }
    ]
  }
}
```

**Notes:**
- System buckets (e.g., `r2-bucket`, `sqlite-mcp-server-wiki`) are automatically filtered out
- Bucket size is calculated by iterating through all objects (may be slow for large buckets)

---

### Create Bucket

Create a new R2 bucket.

```http
POST /api/buckets
```

**Request Body:**
```json
{
  "name": "new-bucket-name"
}
```

**Bucket Naming Requirements:**
- Only lowercase letters (a-z), numbers (0-9), and hyphens (-)
- Cannot begin or end with a hyphen
- Must be 3-63 characters in length

**Response:**
```json
{
  "result": {
    "bucket": {
      "name": "new-bucket-name",
      "creation_date": "2024-01-01T00:00:00.000Z"
    }
  }
}
```

---

### Delete Bucket

Delete an R2 bucket.

```http
DELETE /api/buckets/:name
```

**URL Parameters:**
- `:name` - The bucket name to delete

**Query Parameters:**
- `force` (optional) - Set to `true` to delete all objects in the bucket first
  - Example: `/api/buckets/my-bucket?force=true`

**Response:**
```json
{
  "success": true
}
```

**Important Notes:**
- Without `force=true`, the bucket must be empty
- Force delete will iterate through all objects and delete them in batches
- Large buckets may take time to delete with force enabled
- Rate limiting delays are built-in to avoid API throttling

---

### Rename Bucket

Rename an R2 bucket by creating a new bucket, copying all objects, and deleting the old bucket.

```http
PATCH /api/buckets/:name
```

**URL Parameters:**
- `:name` - The current bucket name

**Request Body:**
```json
{
  "newName": "new-bucket-name"
}
```

**Response:**
```json
{
  "success": true,
  "newName": "new-bucket-name"
}
```

**Important Notes:**
- This is not a native R2 operation - it performs copy + delete
- All objects are copied to the new bucket, then the old bucket is deleted
- Metadata is preserved during the copy operation
- Large buckets may take significant time to rename
- Ensure adequate rate limits during this operation

---

## File Management

### List Files

List objects in a bucket with pagination support.

```http
GET /api/files/:bucket
```

**URL Parameters:**
- `:bucket` - The bucket name

**Query Parameters:**
- `limit` (optional, default: 20) - Number of objects to return per page
- `cursor` (optional) - Pagination cursor from previous response
- `skipCache` (optional, default: false) - Set to `true` to bypass cache

**Response:**
```json
{
  "objects": [
    {
      "key": "file.jpg",
      "size": 1048576,
      "uploaded": "2024-01-01T00:00:00.000Z",
      "url": "https://your-domain.com/api/files/bucket/download/file.jpg?ts=123456&sig=abc123"
    }
  ],
  "pagination": {
    "cursor": "next-page-cursor",
    "hasMore": true
  }
}
```

**Notes:**
- Files are sorted by last modified date (newest first)
- The `url` field contains a signed URL for downloading the file
- Files in the `assets/` folder are automatically filtered out
- Set `skipCache=true` when you need fresh data after uploads/deletions

---

### Upload File

Upload a file to a bucket with support for chunked uploads.

```http
POST /api/files/:bucket/upload
```

**URL Parameters:**
- `:bucket` - The destination bucket name

**Headers:**
- `X-File-Name` (required) - The file name (URL-encoded if needed)
- `X-Chunk-Index` (optional, default: 0) - Zero-based chunk index for multi-part uploads
- `X-Total-Chunks` (optional, default: 1) - Total number of chunks

**Request Body:**
- `multipart/form-data` with a `file` field containing the file data

**Response:**
```json
{
  "success": true,
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

**Upload Limits:**
- Application supports up to 500MB per file
- Cloudflare enforces plan-based limits:
  - Free/Pro: 100MB maximum
  - Business: 200MB maximum
  - Enterprise: 500MB maximum

**Chunked Upload Example:**
For a 50MB file split into 5 chunks:
1. Upload chunk 0: `X-Chunk-Index: 0`, `X-Total-Chunks: 5`
2. Upload chunk 1: `X-Chunk-Index: 1`, `X-Total-Chunks: 5`
3. Continue for all chunks...

---

### Generate Signed URL

Generate a signed URL for secure file sharing.

```http
GET /api/files/:bucket/signed-url/:file
```

**URL Parameters:**
- `:bucket` - The bucket name
- `:file` - The file key (URL-encoded if needed)

**Response:**
```json
{
  "success": true,
  "url": "https://your-domain.com/api/files/bucket/download/file.jpg?ts=123456&sig=abc123"
}
```

**Security Features:**
- URLs include HMAC-SHA256 signatures to prevent tampering
- Each URL includes a timestamp for uniqueness
- Signatures are validated on download
- Links remain valid indefinitely but can only download the specific file

---

### Download File

Download a file using a signed URL.

```http
GET /api/files/:bucket/download/:file?ts=TIMESTAMP&sig=SIGNATURE
```

**URL Parameters:**
- `:bucket` - The bucket name
- `:file` - The file key (URL-encoded if needed)

**Query Parameters:**
- `ts` (required) - Timestamp included in signature
- `sig` (required) - HMAC signature for validation

**Response:**
- Binary file data with appropriate `Content-Type` header
- `Content-Disposition: attachment` header to trigger download

**Error Responses:**
- `403 Forbidden` - Invalid signature
- `404 Not Found` - File not found
- `500 Internal Server Error` - Download failed

**Notes:**
- This endpoint does NOT require Cloudflare Access authentication
- Signature validation ensures only authorized URLs can download files
- URLs are generated by the "Generate Signed URL" endpoint

---

### Delete File

Delete a single file from a bucket.

```http
DELETE /api/files/:bucket/delete/:file
```

**URL Parameters:**
- `:bucket` - The bucket name
- `:file` - The file key (URL-encoded if needed)

**Response:**
```json
{
  "success": true
}
```

---

### Delete Multiple Files

Delete multiple files from a bucket in a single request.

```http
POST /api/files/:bucket/delete-multiple
```

**URL Parameters:**
- `:bucket` - The bucket name

**Request Body:**
```json
{
  "files": ["file1.jpg", "file2.pdf", "folder/file3.png"]
}
```

**Response:**
```json
{
  "success": true
}
```

**Notes:**
- Files are deleted sequentially
- If any file fails to delete, the operation continues for remaining files
- No partial success reporting - either all succeed or the operation reports failure

---

### Move File

Move a file from one bucket to another.

```http
POST /api/files/:bucket/:file/move
```

**URL Parameters:**
- `:bucket` - The source bucket name
- `:file` - The file key (URL-encoded if needed)

**Request Body:**
```json
{
  "destinationBucket": "target-bucket"
}
```

**Response:**
```json
{
  "success": true
}
```

**Process:**
1. Fetch file from source bucket
2. Preserve content type and metadata
3. Upload to destination bucket with same key
4. Delete from source bucket

**Error Handling:**
- `400 Bad Request` - Missing destination bucket or source = destination
- `404 Not Found` - Source file not found
- `500 Internal Server Error` - Copy or delete failed

---

### Copy File

Copy a file from one bucket to another.

```http
POST /api/files/:bucket/:file/copy
```

**URL Parameters:**
- `:bucket` - The source bucket name
- `:file` - The file key (URL-encoded if needed)

**Request Body:**
```json
{
  "destinationBucket": "target-bucket"
}
```

**Response:**
```json
{
  "success": true
}
```

**Process:**
1. Fetch file from source bucket
2. Preserve content type and metadata
3. Upload to destination bucket with same key
4. Source file remains unchanged

**Error Handling:**
- `400 Bad Request` - Missing destination bucket or source = destination
- `404 Not Found` - Source file not found
- `500 Internal Server Error` - Copy failed

---

### Download ZIP Archive

Download multiple files as a ZIP archive.

```http
POST /api/files/:bucket/download-zip
```

**URL Parameters:**
- `:bucket` - The bucket name

**Request Body:**
```json
{
  "files": ["file1.jpg", "file2.pdf", "folder/file3.png"]
}
```

**Response:**
- Binary ZIP file data
- `Content-Type: application/zip`
- `Content-Disposition: attachment; filename="{bucket-name}-files.zip"`

**Error Responses:**
- `500 Internal Server Error` - Failed to fetch files or create ZIP

**Notes:**
- All files are fetched and compressed in-memory
- File structure is preserved in the ZIP (folders maintained)
- Large file selections may take time to process

---

## Static Assets

### Site Manifest

Get the web app manifest for PWA support.

```http
GET /site.webmanifest
```

**Response:**
```json
{
  "name": "R2 Bucket Manager",
  "short_name": "R2 Manager",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#000000",
  "icons": []
}
```

**Notes:**
- This endpoint bypasses Cloudflare Access authentication
- Served directly by the Worker (not from R2)
- Required for PWA functionality

---

## Error Codes

| Status Code | Description |
|-------------|-------------|
| `200 OK` | Request succeeded |
| `204 No Content` | Request succeeded with no response body |
| `400 Bad Request` | Invalid request parameters or body |
| `401 Unauthorized` | Missing or invalid JWT token |
| `403 Forbidden` | Valid authentication but insufficient permissions |
| `404 Not Found` | Resource not found |
| `500 Internal Server Error` | Server-side error occurred |

---

## Rate Limiting

The Worker includes built-in rate limiting protection:

- Bucket rename operations: 500ms delay between object copies
- Bucket deletion with force: 500ms delay between object deletions
- Bucket size calculation: 100ms delay between pagination requests

These delays prevent hitting Cloudflare API rate limits.

---

## CORS Headers

All API responses include CORS headers for cross-origin requests:

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, DELETE, OPTIONS, PATCH
Access-Control-Allow-Headers: Content-Type, Authorization, X-File-Name, X-Chunk-Index, X-Total-Chunks
```

---

## Additional Resources

- [Cloudflare R2 API Documentation](https://developers.cloudflare.com/r2/api/)
- [Cloudflare Workers Documentation](https://developers.cloudflare.com/workers/)
- [Cloudflare D1 Documentation](https://developers.cloudflare.com/d1/)

