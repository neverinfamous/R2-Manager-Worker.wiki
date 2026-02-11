# Job History & Audit Logging

R2 Bucket Manager provides comprehensive tracking for all operations - both bulk jobs and individual user actions. Track downloads, uploads, deletions, file transfers, bucket operations, and folder management with a complete audit trail.

## Overview

The Job History feature provides:

- **Complete Audit Trail** - Every operation is logged with timestamps, user info, and status
- **Bulk Job Tracking** - Multi-item operations with progress tracking and event timeline
- **Individual Action Logging** - Single file uploads, downloads, deletes, renames tracked instantly
- **Folder & Bucket Auditing** - All folder and bucket operations are logged
- **Filterable Job List** - Filter by status, operation type, bucket, date range, and more
- **Event Timeline** - View detailed progress history for bulk jobs
- **Real-time Progress** - Monitor active bulk operations with live percentage updates
- **Error Tracking** - See which operations failed and why

## Accessing Job History

1. Navigate to your R2 Bucket Manager instance
2. Click the **"Job History"** tab in the navigation header (next to "Buckets")
3. View all tracked jobs in the filterable list

## Job Filters

### Status Filter

Filter jobs by their current state:

- **All** - Show all jobs
- **Queued** - Jobs waiting to start
- **Running** - Jobs currently in progress
- **Completed** - Successfully finished jobs
- **Failed** - Jobs that encountered errors
- **Cancelled** - User-cancelled jobs

### Operation Type Filter

Filter by the type of operation. Operations are organized into groups:

**Bulk Operations:**

- **bulk_upload** - Multiple file uploads
- **bulk_download** - ZIP downloads (single or multi-bucket)
- **bulk_delete** - Multiple file deletions

**File Operations:**

- **file_upload** - Single file upload
- **file_download** - Single file download (signed URL generation)
- **file_delete** - Single file deletion
- **file_rename** - File rename
- **file_move** - File move to another bucket/folder
- **file_copy** - File copy to another bucket/folder

**Folder Operations:**

- **folder_create** - Folder creation
- **folder_delete** - Folder deletion
- **folder_rename** - Folder rename
- **folder_move** - Folder move to another bucket/folder
- **folder_copy** - Folder copy to another bucket/folder

**Bucket Operations:**

- **bucket_create** - Bucket creation
- **bucket_delete** - Bucket deletion
- **bucket_rename** - Bucket rename

**AI Search:**

- **ai_search_sync** - AI Search sync operations

### Additional Filters

- **Bucket Name** - Filter by specific bucket
- **Date Range** - Filter by start and end dates
- **Job ID** - Search for a specific job by ID
- **Minimum Errors** - Show only jobs with a minimum number of errors

### Sorting

Sort the job list by:

- **Date** (default) - Most recent first
- **Total Items** - Jobs with most items first
- **Error Count** - Jobs with most errors first

## Job Cards

Each job is displayed as a card showing:

- **Operation Icon** - Visual indicator of operation type
- **Job ID** - Unique identifier (click to copy)
- **Bucket Name** - Target bucket(s)
- **Status Badge** - Current job status with color coding
- **Progress Bar** - Visual completion percentage
- **Statistics** - Total items, processed items, error count
- **Timestamps** - Start time and completion time

### Status Colors

- 🔵 **Queued** - Blue badge
- 🟡 **Running** - Yellow/amber badge
- 🟢 **Completed** - Green badge
- 🔴 **Failed** - Red badge
- ⚫ **Cancelled** - Gray badge

## Event Timeline

Click on any job card to open the Event Timeline modal, which shows:

1. **Job Started** - When the operation began
2. **Progress Updates** - Intermediate progress checkpoints
3. **Errors** - Any errors that occurred (with details)
4. **Job Completed/Failed** - Final status with summary

Each event includes:

- Event type icon
- Timestamp (relative and absolute)
- User who performed the action
- Event-specific details (items processed, error messages, etc.)

## Tracked Operations

All operations are automatically tracked across two tables:

### Bulk Operations (with Progress Tracking)

Stored in `bulk_jobs` table with detailed progress and event timeline:

- **Multi-Bucket ZIP Download** - Tracks all buckets being downloaded with per-bucket progress
- **Single-Bucket ZIP Download** - Tracks files being downloaded with progress as files are added to ZIP
- **Bulk Uploads** - Multiple file uploads with progress tracking
- **Bulk Deletions** - Multiple file deletions with progress tracking
- **Folder Move/Copy** - Folder operations involving multiple files

### Individual Actions (Instant Logging)

Stored in `audit_log` table for quick, single-item operations:

- **File Upload** - Each file upload logged with size and status
- **File Download** - Signed URL generations logged
- **File Delete** - Each file deletion tracked
- **File Rename** - File renames with old/new paths
- **File Move/Copy** - Single file transfers with source and destination
- **Folder Create** - New folder creation
- **Folder Delete** - Folder deletions
- **Folder Rename** - Folder renames with old/new paths
- **Bucket Create** - New bucket creation
- **Bucket Delete** - Bucket deletions
- **Bucket Rename** - Bucket renames with old/new names

## Configuration

### D1 Database Setup

Job history requires a Cloudflare D1 database for metadata storage.

1. **Create the database:**

   ```bash
   npx wrangler d1 create r2-manager-metadata
   ```

2. **Add the binding to `wrangler.toml`:**

   ```toml
   [[d1_databases]]
   binding = "METADATA"
   database_name = "r2-manager-metadata"
   database_id = "your-database-id-here"
   ```

3. **Run the schema migration:**

   ```bash
   npx wrangler d1 execute r2-manager-metadata --remote --file=worker/schema.sql
   ```

4. **Deploy:**
   ```bash
   npx wrangler deploy
   ```

### Database Schema

The job history uses three tables:

#### `bulk_jobs`

Stores bulk job metadata with progress tracking:

- `job_id` - Unique job identifier
- `bucket_name` - Target bucket name(s)
- `operation_type` - Type of operation
- `status` - Current job status (queued, running, completed, failed, cancelled)
- `total_items` - Total items to process
- `processed_items` - Items completed
- `error_count` - Number of errors
- `percentage` - Completion percentage
- `started_at` - Job start timestamp
- `completed_at` - Job completion timestamp
- `user_email` - User who initiated the job
- `metadata` - Additional JSON data

#### `job_audit_events`

Stores event timeline for bulk jobs:

- `id` - Event ID
- `job_id` - Associated job
- `event_type` - Type of event (started, progress, error, completed, failed)
- `user_email` - User associated with event
- `timestamp` - Event timestamp
- `details` - JSON event details

#### `audit_log`

Stores individual action logs (instant operations):

- `id` - Unique log entry ID
- `operation_type` - Type of operation (file_upload, file_delete, bucket_create, etc.)
- `bucket_name` - Target bucket (nullable for cross-bucket operations)
- `object_key` - File or folder path (nullable)
- `user_email` - User who performed the action
- `status` - Operation status (success, failed)
- `timestamp` - When the operation occurred
- `metadata` - JSON data with operation-specific details
- `size_bytes` - File size for upload/move/copy operations
- `destination_bucket` - Target bucket for move/copy/rename operations
- `destination_key` - Target path for move/copy/rename operations

## API Reference

### List Jobs (Combined View)

```
GET /api/jobs
```

Returns both bulk jobs and audit log entries in a unified format.

Query parameters:

- `status` - Filter by status (completed/success, failed, running, queued, cancelled)
- `operation_type` - Filter by operation type (file_upload, bulk_download, bucket_create, etc.)
- `bucket_name` - Filter by bucket
- `start_date` - Filter by start date (ISO format)
- `end_date` - Filter by end date (ISO format)
- `job_id` - Search by job ID
- `min_errors` - Minimum error count (bulk jobs only)
- `limit` - Results per page (default: 50)
- `offset` - Pagination offset
- `sort_by` - Sort field (started_at, total_items, error_count)
- `sort_order` - Sort direction (asc, desc)

**Note:** When filtering by operation type, the API automatically queries the appropriate table:

- Bulk operation types query `bulk_jobs`
- Individual action types query `audit_log`
- No filter queries both tables and merges results

### Get Job Details

```
GET /api/jobs/:jobId
```

Returns the full job record with all metadata.

### Get Job Events

```
GET /api/jobs/:jobId/events
```

Returns the event timeline for a specific bulk job.

### List Audit Log Entries

```
GET /api/audit
```

Query the audit log directly for individual action entries.

Query parameters:

- `operation_type` - Filter by operation type
- `bucket_name` - Filter by bucket
- `status` - Filter by status (success, failed)
- `start_date` - Filter by start date (ISO format)
- `end_date` - Filter by end date (ISO format)
- `user_email` - Filter by user email
- `limit` - Results per page (default: 50)
- `offset` - Pagination offset
- `sort_by` - Sort field (timestamp, operation_type, bucket_name, size_bytes)
- `sort_order` - Sort direction (asc, desc)

### Get Audit Summary

```
GET /api/audit/summary
```

Get operation counts grouped by type.

Query parameters:

- `start_date` - Filter by start date (ISO format)
- `end_date` - Filter by end date (ISO format)
- `bucket_name` - Filter by bucket

Response includes:

- `operation_type` - Type of operation
- `count` - Total operations
- `success_count` - Successful operations
- `failed_count` - Failed operations

## Troubleshooting

### Jobs Not Appearing

1. **Check D1 binding** - Ensure `METADATA` is configured in `wrangler.toml`
2. **Verify schema** - Run the schema migration if not done
3. **Check logs** - Look for errors in Cloudflare Workers logs

### Missing Events

Events are logged asynchronously. If events are missing:

1. Check for errors in the worker logs
2. Verify the database is accessible
3. Ensure the job completed (events are logged at completion)

### Database Errors

If you see D1 errors:

```bash
# Check database status
npx wrangler d1 info r2-manager-metadata

# Re-run schema if needed
npx wrangler d1 execute r2-manager-metadata --remote --file=worker/schema.sql
```

## Best Practices

1. **Regular Cleanup** - Consider periodically purging old job records
2. **Monitor Errors** - Use the error filter to identify recurring issues
3. **Track Long Operations** - Use job history to monitor large bulk operations

## Related Documentation

- [Bucket Management](Bucket-Management)
- [File Operations](File-Operations)
- [API Reference](API-Reference)
- [Configuration Reference](Configuration-Reference)
- [Troubleshooting](Troubleshooting)
