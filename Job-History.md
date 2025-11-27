# Job History

R2 Bucket Manager v2.0.0 introduces comprehensive job history tracking for all bulk operations. Track downloads, uploads, deletions, and file transfers with a complete audit trail and event timeline.

## Overview

The Job History feature provides:

- **Complete Audit Trail** - Every bulk operation is logged with timestamps, user info, and progress data
- **Filterable Job List** - Filter by status, operation type, bucket, date range, and more
- **Event Timeline** - View detailed progress history for each job
- **Real-time Progress** - Monitor active operations with live percentage updates
- **Error Tracking** - See which items failed and why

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
Filter by the type of operation:
- **All** - Show all operation types
- **bulk_upload** - Multiple file uploads
- **bulk_download** - ZIP downloads (single or multi-bucket)
- **bulk_delete** - File or folder deletions
- **bucket_delete** - Bucket deletions
- **file_move** - File move operations
- **file_copy** - File copy operations
- **folder_move** - Folder move operations
- **folder_copy** - Folder copy operations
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

The following operations are automatically tracked:

### Multi-Bucket ZIP Download
- Tracks all buckets being downloaded
- Records progress per bucket
- Logs file fetch errors

### Single-Bucket ZIP Download
- Tracks files being downloaded
- Records progress as files are added to ZIP
- Logs any fetch failures

### Future Operations (Coming Soon)
- Bulk file uploads
- Bulk deletions
- File/folder move operations
- File/folder copy operations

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

The job history uses two tables:

#### `bulk_jobs`
Stores job metadata:
- `job_id` - Unique job identifier
- `bucket_name` - Target bucket name(s)
- `operation_type` - Type of operation
- `status` - Current job status
- `total_items` - Total items to process
- `processed_items` - Items completed
- `error_count` - Number of errors
- `percentage` - Completion percentage
- `started_at` - Job start timestamp
- `completed_at` - Job completion timestamp
- `user_email` - User who initiated the job
- `metadata` - Additional JSON data

#### `job_audit_events`
Stores event timeline:
- `id` - Event ID
- `job_id` - Associated job
- `event_type` - Type of event (started, progress, error, completed, failed)
- `user_email` - User associated with event
- `timestamp` - Event timestamp
- `details` - JSON event details

## API Reference

### List Jobs
```
GET /api/jobs
```

Query parameters:
- `status` - Filter by status (queued, running, completed, failed, cancelled)
- `operation_type` - Filter by operation type
- `bucket_name` - Filter by bucket
- `start_date` - Filter by start date (ISO format)
- `end_date` - Filter by end date (ISO format)
- `job_id` - Search by job ID
- `min_errors` - Minimum error count
- `limit` - Results per page (default: 50)
- `offset` - Pagination offset
- `sort_by` - Sort field (started_at, total_items, error_count)
- `sort_order` - Sort direction (asc, desc)

### Get Job Details
```
GET /api/jobs/:jobId
```

Returns the full job record with all metadata.

### Get Job Events
```
GET /api/jobs/:jobId/events
```

Returns the event timeline for a specific job.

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

