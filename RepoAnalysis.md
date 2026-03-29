# ONLYOFFICE Plugin Marketplace — Repository Analysis

> A comprehensive guide for Comfac-Global-Group staff and interns to understand the ONLYOFFICE plugin ecosystem, its architecture, and how to develop and contribute plugins.

---

## 1. What Is This Project?

This is the official **ONLYOFFICE Plugin Marketplace** repository that contains:

- **Plugin code** for all official ONLYOFFICE plugins (sdkjs-plugins/)
- **Plugin Manager** interface for managing plugins within ONLYOFFICE Docs (store/)
- **Documentation and resources** for plugin development and deployment

**Key facts:**
- **Repository:** `onlyoffice.github.io`
- **Upstream:** https://github.com/ONLYOFFICE/onlyoffice.github.io
- **Our Fork:** https://github.com/Comfac-Global-Group/onlyoffice.github.io
- **License:** Apache-2.0
- **Primary Language:** JavaScript (frontend plugins)
- **Purpose:** Central repository for ONLYOFFICE Document Editor plugins

---

## 2. Relationship to Other ONLYOFFICE Projects

This repository is part of the broader ONLYOFFICE ecosystem:

1. **ONLYOFFICE Docs (Document Server)** — The core editor engine that loads plugins
2. **onlyoffice-nextcloud** — Nextcloud integration (separate repository we analyzed earlier)
3. **onlyoffice.github.io** — Plugin Marketplace (this repository)
4. **ONLYOFFICE Desktop Editors** — Desktop applications that can also use plugins

**Plugin Flow:** Plugins developed here → Distributed via Plugin Marketplace → Loaded by ONLYOFFICE Docs → Accessed by users via Nextcloud/other integrations

---

## 2. Top-Level Directory Structure

```
onlyoffice.github.io/
├── sdkjs-plugins/           # All ONLYOFFICE plugins (core directory)
│   ├── content/             # Plugin categories
│   │   ├── ai/              # AI plugins (ChatGPT, translation, etc.)
│   │   ├── diagrams/        # Diagram tools
│   │   ├── icons/           # Icon libraries
│   │   ├── macros/          # Macro plugins
│   │   ├── themes/          # Theme plugins
│   │   ├── wordpress/       # WordPress integration
│   │   ├── youtube/         # YouTube embedding
│   │   └── zotero/          # Reference manager
│   ├── themes/              # Theme files
│   ├── macros/              # Macro files
│   └── samples/             # Example plugins
├── store/                   # Plugin Manager interface
│   ├── src/                 # React components for plugin management UI
│   ├── public/              # Static assets
│   ├── scripts/             # Build and deployment scripts
│   └── config/              # Configuration files
├── embed/                   # Embedding resources
├── discussions-icons/       # Icons for discussions
├── packer/                  # Plugin packaging utilities
├── storybook/               # UI component documentation
├── .github/                 # CI/CD workflows
├── .gitignore
├── LICENSE                  # Apache 2.0
└── README.md                # Project overview
```

### Key Directories Explained:

**sdkjs-plugins/**: Contains all plugin code. Each plugin has:
- `config.json` — Plugin metadata (name, version, dependencies)
- `plugin.js` — Main plugin logic
- `index.html` — Optional UI
- `styles.css` — Plugin styling
- `translations/` — Localization files

**store/**: The Plugin Manager that users interact with within ONLYOFFICE Docs. Provides:
- Plugin listing and search
- Installation/removal interface
- Plugin configuration UI
- Update management

---

## 3. Plugin Architecture

### 3.1 Plugin Components

A typical ONLYOFFICE plugin consists of:

1. **Manifest** (`config.json`) — Defines plugin metadata:
   ```json
   {
     "name": "AI Assistant",
     "guid": "asc.{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}",
     "version": "1.0.0",
     "baseUrl": "https://plugins.onlyoffice.com/ai-assistant",
     "initDataType": "none",
     "initData": "",
     "store": {
       "background": "#FFFFFF",
       "screenshots": [],
       "icons": {},
       "categories": ["ai", "assistant"]
     }
   }
   ```

2. **Plugin Class** (`plugin.js`) — Main plugin logic:
   ```javascript
   class AIAssistantPlugin extends Asc.plugin {
     constructor() {
       super();
       this.init = this.init.bind(this);
     }
     
     init() {
       // Register toolbar buttons, event handlers
     }
     
     onAppReady() {
       // Plugin initialization when editor is ready
     }
   }
   ```

3. **UI Components** (`index.html`, `styles.css`) — User interface

### 3.2 Integration with ONLYOFFICE Docs

Plugins integrate via the `Asc.plugin` API:
- **Toolbar buttons** — Add buttons to editor toolbar
- **Context menus** — Add items to right-click menus
- **Event handlers** — Respond to editor events (document open, save, selection change)
- **API access** — Interact with document content via `Asc.scope` API

### 3.3 Plugin Loading Sequence

```
ONLYOFFICE Docs loads → Checks for enabled plugins → Downloads plugin bundles → 
Initializes plugin classes → Calls init() → Adds UI elements → Plugin ready
```

---

## 4. Plugin Development Workflow

### 4.1 Setting Up Development Environment

```bash
# Clone our fork
git clone https://github.com/Comfac-Global-Group/onlyoffice.github.io
cd onlyoffice.github.io

# Switch to internal-docs branch for documentation
git checkout internal-docs

# Create feature branch for new plugin
git checkout main
git checkout -b feature/ai-spreadsheet-plugin
```

### 4.2 Creating a New Plugin

1. **Choose plugin category** (e.g., `sdkjs-plugins/content/ai/`)
2. **Create plugin structure**:
   ```bash
   mkdir -p sdkjs-plugins/content/ai/spreadsheet-assistant
   cd sdkjs-plugins/content/ai/spreadsheet-assistant
   touch config.json plugin.js index.html styles.css
   mkdir translations
   ```

3. **Implement plugin logic** following existing plugin patterns

### 4.3 Testing Plugins

**Local testing:**
1. Build plugin bundle (if required)
2. Load in ONLYOFFICE Docs test environment
3. Use browser developer tools for debugging

**Integration testing:**
1. Deploy to test ONLYOFFICE Document Server
2. Test with Nextcloud integration
3. Validate security and performance

---

## 5. Contributing to Upstream (ONLYOFFICE)

### 5.1 Our Branch Strategy

```
main                    ──→ tracks upstream (ONLYOFFICE) - NO internal docs
├── internal-docs      ──→ contains RepoAnalysis.md, HowthisWorks.md (NEVER merged upstream)
├── feature/plugin-1   ──→ plugin development branches
└── feature/plugin-2   ──→ submit PRs from these branches
```

### 5.2 Submitting Plugin Pull Requests

**Process:**
1. Develop plugin in `feature/` branch
2. Ensure plugin follows ONLYOFFICE guidelines
3. Remove any internal documentation from commit
4. Push to our fork: `git push origin feature/ai-spreadsheet-plugin`
5. Create PR to ONLYOFFICE:
   - **Base repository:** ONLYOFFICE/onlyoffice.github.io
   - **Base branch:** master
   - **Head repository:** Comfac-Global-Group/onlyoffice.github.io
   - **Compare branch:** feature/ai-spreadsheet-plugin
6. Include plugin documentation and test results

### 5.3 Keeping Fork Updated

**Monthly sync with upstream:**
```bash
# Switch to main branch
git checkout main

# Pull latest from ONLYOFFICE
git pull upstream master

# Push updates to our fork
git push origin main

# Update internal-docs branch (if needed)
git checkout internal-docs
git merge main --no-ff
# Resolve conflicts with our internal documentation
```

---

## 6. Internal Branch Strategy for Comfac-Global-Group

### 6.1 Branch Purposes

| Branch | Purpose | Merge To Upstream? |
|--------|---------|-------------------|
| **main** | Synced with ONLYOFFICE upstream | No (contains only upstream code) |
| **internal-docs** | Our internal documentation + upstream code | Never |
| **feature/*** | Plugin development | Yes (plugin code only) |
| **experimental/*** | Experimental plugins, not ready for upstream | No |

### 6.2 Workflow for Staff/Interns

**Getting started:**
```bash
# Clone repository
git clone https://github.com/Comfac-Global-Group/onlyoffice.github.io

# Read internal documentation
git checkout internal-docs

# Start plugin development
git checkout main
git pull upstream master
git checkout -b feature/your-plugin
```

**Making changes:**
1. Edit plugin files in `sdkjs-plugins/`
2. Test locally
3. Commit changes: `git commit -m "Add AI spreadsheet assistant plugin"`
4. Push to fork: `git push -u origin feature/your-plugin`

### 6.3 Protecting Internal Documentation

- **.gitattributes** marks `RepoAnalysis.md` and `HowthisWorks.md` as `-export-ignore`
- These files never leave our `internal-docs` branch
- PRs are created from `feature/` branches that don't include internal docs

---

## 7. See Also

- **[HowthisWorks.md](./HowthisWorks.md)** — Beginner-friendly guide to ONLYOFFICE plugin development
- **[ONLYOFFICE Plugin API Documentation](https://api.onlyoffice.com/plugin/)** — Official plugin development reference
- **[ONLYOFFICE Plugin Development Guide](https://github.com/ONLYOFFICE/sdkjs-plugins)** — SDK and examples
- **[ONLYOFFICE Nextcloud Integration](../onlyoffice-nextcloud/RepoAnalysis.md)** — How plugins integrate with Nextcloud
- **[AI Prompt Function FRD](../onlyoffice-nextcloud/AI-prompt-function-for-spreadsheet-plugin-FRD.md)** — Requirements for AI spreadsheet plugin

**Internal Note:** This documentation is for Comfac-Global-Group team use only. Never merge `internal-docs` branch upstream or include these files in PRs to ONLYOFFICE.

## 3. How It Works — The Big Picture

```
┌─────────────────────────────────────────────────────────┐
│  User's Browser                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │  Nextcloud Files UI                             │    │
│  │  (main.js adds "Edit in ONLYOFFICE" actions)    │    │
│  └──────────────────┬──────────────────────────────┘    │
│                     │ click                              │
│  ┌──────────────────▼──────────────────────────────┐    │
│  │  Editor Page (editor.php + editor.js)           │    │
│  │  ┌──────────────────────────────────────┐       │    │
│  │  │  ONLYOFFICE Document Editor iframe   │       │    │
│  │  │  (loaded from Document Server)       │       │    │
│  │  └──────────────────┬───────────────────┘       │    │
│  └─────────────────────┼───────────────────────────┘    │
└────────────────────────┼────────────────────────────────┘
                         │
          ┌──────────────┼──────────────┐
          │              │              │
          ▼              ▼              ▼
┌─────────────┐  ┌─────────────┐  ┌──────────────┐
│  Nextcloud   │  │  Document   │  │  Nextcloud    │
│  Backend     │  │  Server     │  │  Backend      │
│ (PHP app)    │  │ (ONLYOFFICE)│  │  Callback     │
│              │  │             │  │              │
│ GET config   │  │ Serves      │  │ POST /track  │
│ GET file URL │  │ editor UI   │  │ (save changes│
│ JWT token    │  │ Converts    │  │  on close)   │
│ generation   │  │ files       │  │              │
└─────────────┘  └─────────────┘  └──────────────┘
```

### Document Editing Flow:

1. **User clicks "Edit in ONLYOFFICE"** → `main.js` triggers navigation
2. **EditorController** generates a JWT-signed config with document URL, permissions, user info
3. **Editor page loads** → iframe points to ONLYOFFICE Document Server with the config
4. **Document Server fetches the file** from Nextcloud via the download callback URL
5. **User edits** → changes are tracked in Document Server's memory
6. **On close/save** → Document Server POSTs the changed file back to `CallbackController.track()`
7. **Nextcloud stores** the updated file and creates a version entry

---

## 4. Backend Architecture (PHP)

### 4.1 Controllers (the API layer)

| Controller | Routes | Purpose |
|-----------|--------|---------|
| **EditorController** | `/onlyoffice/{fileId}`, `/ajax/*` | Main editor — open files, save, convert, history, mentions, download |
| **CallbackController** | `/onlyoffice/track`, `/onlyoffice/download` | Document Server callbacks — receive changes, serve files |
| **EditorApiController** | `/api/v1/config/{fileId}` | OCS API — generate editor configuration with JWT |
| **SettingsController** | `/ajax/settings/*` | Admin settings — server address, security, common settings |
| **TemplateController** | `/ajax/template`, `/preview` | Template CRUD and preview |
| **SharingApiController** | `/api/v1/shares/{fileId}` | OCS API — file share management |
| **FederationController** | `/api/v1/key`, `/api/v1/keylock`, `/api/v1/healthcheck` | Federation key exchange and health |
| **JobListController** | background job management | Background job scheduling |

### 4.2 Core Services

| Class | Purpose |
|-------|---------|
| **AppConfig.php** | Central config store (~1,200 lines). Document Server URL, JWT settings, supported formats, watermarks, security, feature flags. This is the largest and most important config file. |
| **DocumentService.php** | Connector to Document Server API. Generates revision IDs, calls conversion endpoints, manages document info requests. |
| **Crypt.php** | JWT token generation/verification using HS256 via `firebase/php-jwt`. Every request between Nextcloud and Document Server is JWT-signed. |
| **KeyManager.php** | Manages document keys in DB table `onlyoffice_filekey`. Tracks locks, force-save status. |
| **FileUtility.php** | File system operations — get file info, MIME types, share management, permissions. |
| **FileVersions.php** | Version history — stores edit records, tracks who edited when. |
| **TemplateManager.php** | Template storage in `appdata_{instanceid}/onlyoffice/template`. CRUD for document templates. |
| **ExtraPermissions.php** | Extended permission system — integrates with Nextcloud Talk for comments/chat during co-editing. |
| **RemoteInstance.php** | Federated instance management — DB table `onlyoffice_instance`, health checks with 12-hour TTL cache. |
| **Preview.php** | Generates file preview images for Nextcloud's preview system. |

### 4.3 Event Listeners

| Listener | Event | Purpose |
|----------|-------|---------|
| **FilesListener** | `LoadAdditionalScriptsEvent` | Injects `main.js` into the Files app, adds "New Document" menu items |
| **DirectEditorListener** | `RegisterDirectEditorEvent` | Registers ONLYOFFICE as a direct editor for supported formats |
| **ViewerListener** | `LoadViewer` | Loads editor in view-only mode |
| **FileSharingListener** | `BeforeTemplateRenderedEvent` | Adds sharing panel to editor |
| **CreateFromTemplateListener** | `FileCreatedFromTemplateEvent` | Handles new-file-from-template flow |
| **ContentSecurityPolicyListener** | `AddContentSecurityPolicyEvent` | Adds Document Server domain to CSP whitelist |
| **WidgetListener** | `HttpBeforeTemplateRenderedEvent` | Dashboard widget |
| **DocumentUnsavedListener** | custom event | Fires notifications for unsaved documents |

### 4.4 Database Tables

| Table | Columns | Purpose |
|-------|---------|---------|
| `onlyoffice_filekey` | `file_id` (PK), `key`, `lock`, `fs` | Document identifiers, edit locks, force-save flags |
| `onlyoffice_instance` | `remote`, `expire`, `status` | Federated instance health tracking |
| `onlyoffice_extraperm` | share-based | Extended co-editing permissions |

---

## 5. Frontend Architecture (JavaScript)

### 5.1 Webpack Entry Points

| Entry | File | Purpose |
|-------|------|---------|
| `main` | `src/main.js` | **Core integration** — registers file actions ("Edit in ONLYOFFICE"), new-document menu items (DOCX/XLSX/PPTX/PDF), context menus in the Files app |
| `editor` | `src/editor.js` | **Editor page** — fetches config via AJAX, initializes ONLYOFFICE Document API iframe, manages editor lifecycle |
| `settings` | `src/settings.js` | **Admin panel** — Document Server URL, JWT secret, format toggles, watermarks, security |
| `share` | `src/share.js` | **Sharing sidebar** — share links, permissions for co-editing |
| `viewer` | `src/viewer.js` | **Read-only viewer** — opens documents in view mode |
| `template` | `src/template.js` | **Template picker** — select/create from templates |
| `desktop` | `src/desktop.js` | **Desktop client** — integration with Nextcloud desktop app |
| `directeditor` | `src/directeditor.js` | **Direct editing** — token-based editing without standard Files UI |
| `listener` | `src/listener.js` | **Event bridge** — handles editor close, save-as, image insertion, mail merge |

### 5.2 Key Frontend Dependencies

| Package | Purpose |
|---------|---------|
| `@nextcloud/files` | File actions API, new-file menu registration |
| `@nextcloud/auth` | Authentication tokens |
| `@nextcloud/initial-state` | Server → client state transfer (settings, config) |
| `@nextcloud/l10n` | Localization/translation |
| `@nextcloud/router` | URL generation for Nextcloud routes |
| `@nextcloud/sharing` | Sharing UI integration |
| `@nextcloud/event-bus` | Cross-component events |
| `vue@^2.7` | UI framework |

---

## 6. Supported File Types

### Editable
| Category | Formats |
|----------|---------|
| Documents | DOCX, ODT, RTF, TXT, DOCXF (forms) |
| Spreadsheets | XLSX, ODS, CSV |
| Presentations | PPTX, ODP |
| PDFs | PDF (with form editing) |

### View-Only / Convertible
| Category | Formats |
|----------|---------|
| Documents | EPUB, FB2, HTML, HWP, HWPX, Pages, MD |
| Spreadsheets | Numbers |
| Presentations | Keynote |
| Drawings | VSDX, VSSX, VSTX, ODG |
| Images | TIFF, SVG |

---

## 7. Security Architecture

### JWT Authentication
- **Algorithm:** HS256 (HMAC SHA-256) via `firebase/php-jwt`
- Every request between Nextcloud ↔ Document Server carries a JWT token
- Configurable secret, expiry, and leeway (clock skew tolerance)

### Content Security Policy
- `ContentSecurityPolicyListener` dynamically adds the Document Server domain to Nextcloud's CSP
- Required because the editor runs in an iframe from a different origin

### File Locking
- Database-tracked locks prevent conflicting edits
- Automatic cleanup via `EditorsCheck` background job

### Watermarks
- Admin-configurable text, transparency, angle, color
- Can be applied per user/group/share type

---

## 8. Configuration Options (Admin Settings)

| Setting | Description |
|---------|-------------|
| Document Server address | External URL for the ONLYOFFICE Docs server |
| Internal Server address | URL used for server-to-server communication (if different) |
| Storage address | URL the Document Server uses to reach Nextcloud |
| JWT Secret | Shared secret for token signing |
| JWT Expiry | Token lifetime |
| Editable formats | Which formats open in edit mode (vs. view) |
| Supported conversions | Which format conversions are available |
| Watermark settings | Text, transparency, angle, color |
| Same-tab editing | Open editor in same tab or new tab |
| Advanced sidebar | Show document info sidebar |
| Live view for shares | Allow live viewing of shared documents |
| Demo server | Use ONLYOFFICE demo server (for testing) |

---

## 9. Build System

### Build Commands
```bash
npm install          # Install JS dependencies
npm run build        # Production webpack build
npm run dev          # Development build with watch
composer install     # Install PHP dependencies (firebase/php-jwt)
```

### CI/CD Workflows (`.github/workflows/`)
| Workflow | Purpose |
|----------|---------|
| `lint-eslint.yml` | JavaScript linting |
| `lint-phpcs.yml` | PHP CodeSniffer |
| `lint-php.yml` | PHP syntax validation |
| `artifact.yml` | Build release artifacts |
| `release.yml` | Automated releases |
| `create-tag.yml` | Git tag creation |

---

## 10. Common Contribution Areas

### Easy / Good First Issues

| Area | What To Do | Files |
|------|-----------|-------|
| **Translations** | Add/improve translations for your language | `l10n/*.json`, `l10n/*.js` |
| **CSS fixes** | Fix styling issues, dark mode support | `css/*.css` |
| **Format support** | Add new file format icons or MIME mappings | `img/`, `lib/AppConfig.php` |
| **Documentation** | Improve README, add setup guides | `README.md` |

### Medium Complexity

| Area | What To Do | Files |
|------|-----------|-------|
| **New file actions** | Add context menu items in Files app | `src/main.js` |
| **Settings UI** | Add new admin settings options | `src/settings.js`, `templates/settings.php`, `lib/Controller/SettingsController.php` |
| **Template improvements** | Better template picker, categories | `src/template.js`, `lib/TemplateManager.php` |
| **Sharing enhancements** | Improve co-editing permission UI | `src/share.js`, `lib/ExtraPermissions.php` |
| **Preview generation** | Improve thumbnail quality/formats | `lib/Preview.php` |

### Advanced

| Area | What To Do | Files |
|------|-----------|-------|
| **Editor configuration** | Add new Document Server config options to the editor setup | `lib/Controller/EditorController.php`, `lib/Controller/EditorApiController.php` |
| **Callback handling** | Handle new Document Server callback events | `lib/Controller/CallbackController.php` |
| **Federation** | Improve cross-instance editing | `lib/RemoteInstance.php`, `lib/Controller/FederationController.php` |
| **Performance** | Optimize file locking, key management | `lib/KeyManager.php`, `lib/Cron/EditorsCheck.php` |
| **Security** | JWT improvements, CSP hardening | `lib/Crypt.php`, `lib/Listeners/ContentSecurityPolicyListener.php` |
| **Version history** | Improve diff/restore functionality | `lib/FileVersions.php`, editor history endpoints |
| **Controller features** | Add new API endpoints | `lib/Controller/`, `appinfo/routes.php` |

### Architecture Changes

| Area | What To Do | Files |
|------|-----------|-------|
| **Vue 3 migration** | Upgrade from Vue 2.7 to Vue 3 | `src/`, `package.json`, `webpack.js` |
| **TypeScript** | Add type safety to frontend | `src/*.js` → `src/*.ts` |
| **Database schema** | New tables for features | `lib/Migration/` |
| **New Nextcloud APIs** | Adopt newer NC framework features | `lib/Listeners/`, `lib/AppInfo/Application.php` |

---

## 11. Development Setup

### Prerequisites
- Nextcloud 33 instance (dev environment)
- ONLYOFFICE Document Server (or use demo mode)
- PHP 8.1+, Node.js 18+, npm

### Quick Start
```bash
# Clone into Nextcloud apps directory
cd /path/to/nextcloud/apps
git clone https://github.com/xunema/onlyoffice-nextcloud.git onlyoffice

# Install dependencies
cd onlyoffice
composer install
npm install

# Build frontend
npm run build

# Enable app
cd /path/to/nextcloud
php occ app:enable onlyoffice

# Configure Document Server URL in Admin → ONLYOFFICE
```

### Development Workflow
```bash
npm run dev          # Watch mode — rebuilds on file changes
# Edit PHP files — changes are immediate (no build needed)
# Edit JS/Vue files — webpack rebuilds automatically
```

---

## 12. Key Files to Read First

If you're new to this codebase, read these in order:

1. **`appinfo/info.xml`** — What this app is, what it requires
2. **`appinfo/routes.php`** — All URL routes (the API surface)
3. **`lib/AppConfig.php`** — Configuration options (largest file, central to everything)
4. **`lib/Controller/EditorController.php`** — Main editor logic (~1,500 lines)
5. **`lib/Controller/CallbackController.php`** — How Document Server communicates back (~1,000 lines)
6. **`src/main.js`** — How the app integrates into Nextcloud Files
7. **`src/editor.js`** — How the editor page works
8. **`templates/editor.php`** — The editor HTML template
9. **`lib/Crypt.php`** — JWT security
10. **`webpack.js`** — Frontend build configuration

---

## See Also

- **[HowthisWorks.md](./HowthisWorks.md)** — Beginner-friendly overview of the ONLYOFFICE Nextcloud integration
- **[AI-prompt-function-for-spreadsheet-plugin-FRD.md](./AI-prompt-function-for-spreadsheet-plugin-FRD.md)** — Requirements and architecture for AI prompt function module
- **[ONLYOFFICE Plugin API](https://api.onlyoffice.com/plugin/)** — Documentation for extending the editor
- **[Nextcloud App Development](https://docs.nextcloud.com/server/latest/developer_manual/)** — Guide for Nextcloud app development

**Terminology Note:** In Nextcloud, what users often call "plugins" are officially called "apps". This repository is a Nextcloud app that integrates ONLYOFFICE Docs.
