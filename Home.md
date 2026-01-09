# R2-Manager-Worker Documentation

Welcome to the comprehensive documentation for **R2-Manager-Worker**, a modern web application for managing Cloudflare R2 buckets with enterprise-grade authentication.

## 📖 Documentation Pages

### Getting Started
- **[Installation & Setup](Installation-&-Setup)** - Complete guide to deploying your own instance
- **[Quick Start Guide](Quick-Start-Guide)** - Get up and running in minutes
- **[Configuration Reference](Configuration-Reference)** - Environment variables, secrets, Wrangler configuration, and hiding buckets

### Core Features
- **[Bucket Management](Bucket-Management)** - Create, rename, delete R2 buckets, and bulk delete multiple buckets
- **[Job History](Job-History)** - Track bulk operations with complete audit trail and event timeline ✨ NEW
- **[Webhooks](Webhooks)** - Configure HTTP notifications for events with HMAC security ✨ NEW
- **[AI Search](AI-Search)** - Connect buckets to Cloudflare AI Search for semantic search and RAG ✨ NEW
- **[Cross-Bucket Search](Cross-Bucket-Search)** - Search for files across all buckets with advanced filtering
- **[Folder Management](Folder-Management)** - Create, rename, copy, move, and delete folders
- **[File Operations](File-Operations)** - Upload, download, move, copy, and delete files
- **[Signed URLs & Sharing](Signed-URLs-&-Sharing)** - Generate secure shareable links
- **[Advanced Filtering](Advanced-Filtering)** - Filter by extension, size, and date with presets

### User Interface
- **Light/Dark Mode** - Auto-detects system preference with manual toggle (System → Light → Dark)

### Development
- **[Development Guide](Development-Guide)** - Local development setup and workflow
- **[API Reference](API-Reference)** - Complete API endpoint documentation
- **[Architecture Overview](Architecture-Overview)** - Technical stack and file organization

### Security & Authentication
- **[Authentication & Security](Authentication-&-Security)** - Cloudflare Access Zero Trust implementation
- **[JWT Validation](JWT-Validation)** - How JWT authentication works

### Support
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions
- **[Changelog](Changelog)** - Release history and version updates ⭐ NEW
- **[Roadmap](Roadmap)** - Planned features and enhancements

## 🎯 Why R2-Manager-Worker?

Cloudflare's dashboard lacks full-featured R2 file management capabilities. This tool provides:

- **Complete Control** - Self-hosted alternative with advanced file and folder operations
- **Job History Tracking** - Complete audit trail for all bulk operations with event timeline
- **AI Search Integration** - Connect to Cloudflare AI Search for natural language queries, semantic search, and RAG with support for PDF, DOCX, and 20+ file formats
- **Upload Verification** - MD5 checksum verification ensures data integrity
- **API Rate Limiting** - Tiered protection (100/30/10 requests per minute by operation type)
- **Cross-Bucket Search** - Find files across all buckets with advanced filtering
- **Bulk Operations** - Download/delete multiple buckets at once with progress tracking
- **Advanced Filtering** - Filter by extension, size, and date with quick presets and custom ranges
- **Folder Management** - Hierarchical navigation with breadcrumbs
- **Enterprise SSO** - GitHub authentication via Cloudflare Access Zero Trust
- **Edge Performance** - Deployed on Cloudflare's global network
- **Modern Interface** - Beautiful, responsive UI built with React 19
- **Theme Support** - Light/Dark mode with automatic system preference detection

## ⚡ Quick Links

- **[🎯 Live Demo](https://r2.adamic.workers.dev/)** - Try R2 Bucket Manager in action
- **[📰 v3.2.0 Release Article](https://adamic.tech/articles/r2-manager)** - Metrics Storage Tab, Health Dashboard, and Expanded Webhooks
- **[GitHub Repository](https://github.com/neverinfamous/R2-Manager-Worker)**
- **[Docker Hub](https://hub.docker.com/r/writenotenow/r2-bucket-manager)**
- **[Report an Issue](https://github.com/neverinfamous/R2-Manager-Worker/issues)**
- **[Request a Feature](https://github.com/neverinfamous/R2-Manager-Worker/discussions)**
- **[Cloudflare Workers Documentation](https://developers.cloudflare.com/workers/)**
- **[Cloudflare R2 Documentation](https://developers.cloudflare.com/r2/)**

## 🚀 Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Frontend | React | 19.2.3 |
| Build Tool | Vite | 7.3.1 |
| Language | TypeScript | 5.9.3 |
| Backend | Cloudflare Workers | Runtime API |
| Storage | Cloudflare R2 | S3-compatible |
| Auth | Cloudflare Access | Zero Trust |

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/neverinfamous/R2-Manager-Worker/blob/main/LICENSE) file for details.

---

**Made with ❤️ for the Cloudflare community**
