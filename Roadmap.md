# Roadmap

Planned features and enhancements for R2-Manager-Worker.

## Recently Completed ✅

### v1.1.1 - File & Folder Filtering (October 23, 2025)

- ✅ **Smart Filtering** - Real-time client-side filtering by filename or folder name
- ✅ **Type Filters** - Filter by All/Files Only/Folders Only
- ✅ **Match Counter** - Shows filtered results count (e.g., "23 of 156")
- ✅ **Clear Button** - Quick clear filter with ✕ button
- ✅ **Responsive Design** - Mobile-friendly filter bar layout
- ✅ **Case-Insensitive Search** - Matches regardless of capitalization
- ✅ **Works with All Views** - Filter in both grid and list views

### v1.1.0 - Folder Management (October 23, 2025)

- ✅ **Create Folders** - Create virtual folders with `.keep` placeholder files
- ✅ **Rename Folders** - Batch rename operations preserving metadata
- ✅ **Copy Folders** - Copy entire folder structures between buckets
- ✅ **Move Folders** - Move folders with automatic cleanup
- ✅ **Delete Folders** - Safe deletion with force confirmation
- ✅ **Breadcrumb Navigation** - Navigate folder hierarchies with ease
- ✅ **Visual Folder Display** - Folders appear above files with distinct icons
- ✅ **Folder Validation** - Real-time name validation with helpful error messages

## High Priority

### 📖 Documentation Improvements

- ✅ **GitHub Wiki** - Comprehensive documentation with detailed guides
- ✅ **Folder Management Guide** - Complete documentation for folder operations
- ⏳ **Video Tutorials** - Step-by-step deployment and usage videos
- ⏳ **API Examples** - Code examples for common operations

## Future Enhancements

### 📁 Enhanced Folder Features

- **Folder Selection** - Select folders for bulk operations
- **Folder Properties** - View folder size, file count, and metadata
- **Folder Search** - Search within specific folders
- **Folder Permissions** - Per-folder access control

### 🔍 Audit Logging

Track all user actions in D1 database:
- File uploads, downloads, deletions
- Bucket creation, deletion, renaming
- File move/copy operations
- User authentication events

**Benefits:**
- Compliance and security auditing
- Activity monitoring
- Usage analytics

### 👥 Role-Based Access Control (RBAC)

Define user roles with fine-grained permissions:
- **Admin** - Full access to all operations
- **Editor** - Upload, edit, and delete files
- **Viewer** - Read-only access

**Implementation:**
- Extend D1 schema with roles table
- Per-bucket ownership tracking
- Policy enforcement in Worker

### 📦 File Versioning

Track and restore previous versions of files:
- Automatic version tracking on upload
- View version history
- Restore previous versions
- Compare versions

**Storage:**
- Versions stored in R2 with metadata
- D1 tracks version relationships
- Configurable retention policy

### 📴 Offline Upload Queue

Service worker support for resumable uploads:
- Queue uploads when offline
- Auto-resume when connection restored
- Progress persistence
- Retry failed uploads

### 🎨 Custom Branding

Configurable branding for enterprise deployments:
- `VITE_APP_BRAND` environment variable
- Custom logo and colors
- White-label option
- Custom domain branding

### 🏷️ Custom Metadata

Add and manage custom metadata on files:
- User-defined tags and labels
- Search by metadata
- Bulk metadata operations
- Metadata templates

### 🔎 Advanced Search & Filtering

Enhanced search and filtering capabilities:
- ⏳ **Regex Support** - Use regular expressions in filter text
- ⏳ **Extension Filters** - Filter by file extensions (.pdf, .jpg, etc.)
- ⏳ **Size Filters** - Filter by file size ranges
- ⏳ **Date Filters** - Filter by upload date ranges
- ⏳ **Fuzzy Search** - Match with typos and variations
- ⏳ **Saved Filters** - Save and reuse common filter patterns
- ⏳ **Search History** - Access recent searches
- ⏳ **Highlighted Matches** - Highlight matching text in results

### 📊 Analytics Dashboard

Usage statistics and insights:
- Storage usage by bucket
- Upload/download trends
- User activity metrics
- Cost estimation

### 🔄 Scheduled Operations

Automate routine tasks:
- Scheduled backups
- Automatic cleanup of old files
- Periodic reports
- Bucket synchronization

### 🌐 Multi-Region Support

Enhance global performance:
- Region-specific bucket routing
- Geo-replication
- Latency optimization
- Regional compliance

## Community Requests

Have a feature request? [Open a discussion](https://github.com/neverinfamous/R2-Manager-Worker/discussions) or [submit an issue](https://github.com/neverinfamous/R2-Manager-Worker/issues)!

## Contributing

Want to help implement these features? Check out the [Development Guide](Development-Guide) and [Contributing Guidelines](https://github.com/neverinfamous/R2-Manager-Worker/blob/main/CONTRIBUTING.md).

---

**Note:** This roadmap is subject to change based on community feedback and priorities.

