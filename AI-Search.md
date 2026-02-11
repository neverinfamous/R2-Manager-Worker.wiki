# AI Search Integration

Connect your R2 buckets to Cloudflare AI Search (formerly AutoRAG) for powerful semantic search and AI-powered question answering.

## Overview

AI Search enables you to:

- **Semantic Search**: Find documents based on meaning, not just keywords
- **AI-Powered Q&A**: Get AI-generated answers based on your data
- **RAG Integration**: Build retrieval-augmented generation workflows

## Getting Started

### Prerequisites

1. **Cloudflare Workers paid plan** - AI features require a paid plan
2. **R2 bucket with supported files** - Text, markdown, JSON, YAML, HTML, or code files
3. **AI binding in wrangler.toml** - Configure the Workers AI binding

### Configuration

Add the AI binding to your `wrangler.toml`:

```toml
[ai]
binding = "AI"
```

Deploy the updated worker:

```bash
npx wrangler deploy
```

### Creating an AI Search Instance

AI Search instances are created through the Cloudflare Dashboard:

1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/) → **AI** → **AI Search**
2. Click **Create** and select your R2 bucket as the data source
3. Configure embedding and generation models (defaults work well)
4. Wait for initial indexing to complete (may take several minutes)
5. Your instance will appear in R2 Manager's AI Search panel

## Using AI Search in R2 Manager

### Accessing AI Search

1. Open a bucket in R2 Manager
2. Click the **AI Search** button in the bucket header
3. The AI Search panel opens with three tabs:
   - **Compatibility** - Analyze which files can be indexed
   - **Instances** - Manage AI Search instances
   - **Query** - Search your data

### Compatibility Tab

The Compatibility tab analyzes your bucket to show:

- **Donut Chart** - Visual ratio of indexable vs non-indexable files
- **Statistics** - Total files, indexable count, non-indexable count, total size
- **File Lists** - Expandable lists showing specific files and reasons for non-indexability

**Supported File Types:**

> **Note:** Supported file types are now dynamically fetched from Cloudflare's API and may include additional formats like `.pdf`, `.docx`, `.odt`, and images. Use the `/api/ai-search/supported-types` endpoint to get the current list.

| Category  | Extensions                                          | Max Size |
| --------- | --------------------------------------------------- | -------- |
| Text      | `.txt`, `.rst`, `.log`                              | 4MB      |
| Config    | `.ini`, `.conf`, `.env`, `.toml`                    | 4MB      |
| Markdown  | `.md`, `.mdx`, `.markdown`                          | 4MB      |
| Data      | `.json`, `.yaml`, `.yml`                            | 4MB      |
| HTML      | `.html`, `.htm`                                     | 4MB      |
| Code      | `.js`, `.ts`, `.jsx`, `.tsx`, `.py`, `.css`, `.xml` | 4MB      |
| Scripts   | `.sh`, `.bat`, `.ps1`                               | 4MB      |
| LaTeX     | `.tex`, `.latex`                                    | 4MB      |
| Documents | `.pdf`, `.docx`, `.odt`                             | 4MB      |
| Images    | `.jpeg`, `.jpg`, `.png`, `.webp`                    | 4MB      |

**Files are non-indexable if:**

- File extension is not supported (e.g., images, videos, binaries)
- File size exceeds 4MB limit
- File has no extension

### Instances Tab

The Instances tab displays your AI Search instances:

- **Instance Cards** - Show name, status, bucket, and available actions
- **Status Badges** - Active (green), Indexing (blue), Paused (yellow), Error (red)
- **Last Sync** - Displays the timestamp of the most recent completed sync job
- **Files Indexed** - Shows the count of successfully indexed files
- **Sync Button** - Trigger a manual re-index of the instance
- **Query Button** - Jump to the Query tab with this instance selected

If no instances exist, a link to the Cloudflare Dashboard is provided.

### Query Tab

The Query tab provides a search interface:

**Search Modes:**

1. **AI Search** - Returns AI-generated answer plus source documents
   - Best for questions: "How do I configure authentication?"
   - Includes synthesized response based on relevant documents

2. **Semantic Search** - Returns relevant documents only (no AI generation)
   - Best for retrieval: "Find documents about security"
   - Faster response, lower cost

**Options:**

- **Max Results** - Number of documents to return (5, 10, 20, 50)
- **Instance Selector** - Choose which AI Search instance to query

**Results Display:**

- **AI Response** (AI Search mode only) - Generated answer with sparkle icon
- **Source Documents** - Matching files with:
  - Filename and path
  - Relevance score (0-100%)
  - Content snippets
  - Folder information

## API Reference

### Check Compatibility

```http
GET /api/ai-search/compatibility/:bucketName
```

Analyzes bucket files for AI Search indexability.

### List Instances

```http
GET /api/ai-search/instances
```

Returns all AI Search instances in your account.

### Semantic Search

```http
POST /api/ai-search/:instanceName/search
```

Perform retrieval-only search.

### AI-Powered Search

```http
POST /api/ai-search/:instanceName/ai-search
```

Perform search with AI-generated response.

### Supported File Types

```http
GET /api/ai-search/supported-types
```

Get dynamically-fetched list of supported file types from Cloudflare. Cached for 5 minutes.

### Instance Status

```http
GET /api/ai-search/instances/:name/status
```

Get detailed instance status including last sync time, files indexed, and recent job history.

**See [API Reference](API-Reference#ai-search) for complete endpoint documentation.**

## Local Development

AI Search supports local development with mock data:

- Compatibility endpoint returns simulated bucket analysis
- Query endpoints return sample search results
- No AI binding or instances required for testing

To enable mock responses, run the worker in local mode:

```bash
npx wrangler dev --config wrangler.dev.toml --local
```

## Troubleshooting

### "AI Search integration not fully configured"

**Cause:** AI binding not present or AI Search API not available.

**Solution:**

1. Add `[ai]` binding to `wrangler.toml`
2. Redeploy the worker
3. Ensure you have a Workers paid plan

### "No instances found"

**Cause:** No AI Search instances created for your account.

**Solution:**

1. Click "Open Dashboard" link in the Instances tab
2. Create a new AI Search instance connected to your R2 bucket
3. Wait for indexing to complete
4. Refresh the Instances tab

### Files not being indexed

**Cause:** Files may not meet AI Search requirements.

**Solution:**

1. Check the Compatibility tab for specific file issues
2. Ensure files are under 4MB
3. Verify file extensions are supported
4. Re-sync the instance after adding new supported files

### Search returns no results

**Cause:** Query doesn't match indexed content, or indexing not complete.

**Solution:**

1. Check instance status is "active" (not "indexing")
2. Try broader search terms
3. Verify the bucket contains indexable content
4. Trigger a manual sync and wait for completion

## Best Practices

1. **Organize Files** - Keep indexable files in dedicated folders for easier management
2. **Use Descriptive Names** - File and folder names contribute to search relevance
3. **Keep Files Under 4MB** - Split large documents if needed
4. **Regular Syncs** - Trigger syncs after adding new content
5. **Appropriate Search Mode** - Use semantic search for browsing, AI search for questions

## Limitations

- **File Size**: Maximum 4MB per file
- **File Types**: Only text-based formats supported (no images, videos, or binaries)
- **Paid Plan Required**: AI features require Cloudflare Workers paid plan
- **Instance Creation**: Must be done through Cloudflare Dashboard (not via API in R2 Manager)
- **Indexing Time**: Initial indexing may take several minutes for large buckets

## Related Documentation

- [Cloudflare AI Search Documentation](https://developers.cloudflare.com/ai-gateway/providers/workersai/)
- [Workers AI Binding](https://developers.cloudflare.com/workers-ai/configuration/bindings/)
- [Configuration Reference](Configuration-Reference#ai-binding-configuration)
- [API Reference](API-Reference#ai-search)
