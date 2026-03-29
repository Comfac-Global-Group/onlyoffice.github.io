# ONLYOFFICE Plugin Marketplace — Repository Analysis

> A comprehensive technical guide for Comfac-Global-Group staff and interns to understand the ONLYOFFICE plugin marketplace architecture, plugin development, and contribution processes.

---

## 1. What Is This Project?

This is the official **ONLYOFFICE Plugin Marketplace** repository (`onlyoffice.github.io`), which serves as:

- **Central plugin repository** – Contains source code for all official ONLYOFFICE plugins
- **Plugin Manager UI** – React-based interface for browsing, installing, and managing plugins within ONLYOFFICE editors
- **Plugin development toolkit** – Build tools, packaging scripts, and development resources
- **Documentation** – Guides and references for plugin developers

**Key facts:**
- **Repository:** `onlyoffice.github.io`
- **Upstream:** `https://github.com/ONLYOFFICE/onlyoffice.github.io`
- **Our Fork:** `https://github.com/Comfac-Global-Group/onlyoffice.github.io`
- **License:** Apache-2.0
- **Primary Language:** JavaScript (frontend plugins), Python (packaging tools)
- **Purpose:** Central repository for ONLYOFFICE Document Editor plugins

**Relationship to Other ONLYOFFICE Projects:**

1. **ONLYOFFICE Docs (Document Server)** – The core editor engine that loads plugins at runtime
2. **onlyoffice-nextcloud** – Nextcloud integration (separate repository)
3. **ONLYOFFICE Desktop Editors** – Desktop applications that also use the same plugin ecosystem
4. **ONLYOFFICE Plugin SDK** – API documentation and examples at `https://api.onlyoffice.com/plugin/`

**Plugin Flow:**
Plugins developed in this repository → Packaged and deployed to Plugin Marketplace → Downloaded by ONLYOFFICE Docs/Desktop Editors → Loaded into editor UI → Users interact via toolbar buttons, sidebars, or context menus

---

## 2. Top-Level Directory Structure

```
onlyoffice.github.io/
│
├── sdkjs-plugins/           # All plugin source code (core directory)
│   ├── content/             # Plugin categories (ai/, diagrams/, icons/, etc.)
│   ├── themes/              # Theme files
│   ├── macros/              # Macro plugins  
│   └── samples/             # Example plugins
│
├── store/                   # Plugin Manager UI (React application)
│   ├── src/                 # React components
│   ├── public/              # Static assets
│   ├── scripts/             # Build and deployment scripts
│   ├── config/              # Configuration files
│   ├── plugin-dev/          # Development tools for testing plugins
│   └── vendor/              # Third-party dependencies
│
├── embed/                   # Embedding resources (likely for embedding plugin manager)
├── discussions-icons/       # Icons for discussion forums
├── packer/                  # Plugin packaging utilities (Python scripts)
├── storybook/               # UI component documentation (likely for store components)
├── .github/                 # CI/CD workflows
├── .gitattributes           # Git configuration (marks internal docs as export-ignore)
├── LICENSE                  # Apache 2.0 license
└── README.md                # Project overview
```

### 2.1 sdkjs-plugins/ – Plugin Source Code

**content/** – Contains all plugins organized by category:
- `ai/` – AI assistants (ChatGPT, translation, grammar check, etc.)
- `diagrams/` – Diagram tools (Draw.io, etc.)
- `icons/` – Icon libraries
- `themes/` – Editor theme plugins
- `macros/` – Macro plugins
- `wordpress/` – WordPress integration
- `youtube/` – YouTube embedding
- `zotero/` – Reference manager
- ...and 30+ other categories

Each plugin directory contains:
- `config.json` – Plugin manifest (name, version, GUID, dependencies)
- `plugin.js` – Main plugin logic (or `pluginCode.js`)
- `index.html` – User interface (optional)
- `styles.css` – Styling
- `translations/` – Localization files
- `resources/` – Icons, images, screenshots
- `deploy/` – Packaged plugin files (`.plugin` archive)
- `.dev/` – Development files (helper scripts, test data)

**themes/**, **macros/**, **samples/** – Legacy or specialized plugin types.

### 2.2 store/ – Plugin Manager UI

A React application that provides the marketplace interface within ONLYOFFICE editors:

- **src/** – React components for plugin listing, search, installation, configuration
- **public/** – Static HTML, CSS, and assets
- **scripts/** – Build scripts using Google Closure Compiler
- **config/** – Configuration files including `config.json` listing all available plugins
- **plugin-dev/extension/** – Chrome extension for testing plugins during development

The Plugin Manager communicates with ONLYOFFICE editors via postMessage API and loads plugin metadata from `sdkjs-plugins/content/`.

### 2.3 packer/ – Plugin Packaging Tools

**pack.py** – Python script for packaging plugins into `.plugin` archives. Key features:
- Excludes development files (`node_modules/`, `.dev/`, `deploy/`)
- Replaces HTML path references for local testing
- Supports both old and new packaging modes
- Creates artifacts in `artifacts/` directory

### 2.4 embed/ – Embedding Resources

Likely contains resources for embedding the Plugin Manager into external websites or documentation.

### 2.5 discussions-icons/ – Forum Icons

Icons used in ONLYOFFICE discussion forums, possibly for plugin-related discussions.

### 2.6 storybook/ – Component Documentation

UI component documentation for the Plugin Manager React components.

---

## 3. Plugin Architecture

### 3.1 Plugin Components

A standard ONLYOFFICE plugin consists of these core files:

#### 3.1.1 config.json – Plugin Manifest
```json
{
  "name": "AI Assistant",
  "guid": "asc.{9DC93CDB-B576-4F0C-B55E-FCC9C48DD007}",
  "version": "1.0.0",
  "minVersion": "8.2.0",
  "variations": [
    {
      "description": "AI-powered assistance for documents",
      "url": "index.html",
      "icons": "resources/%theme-type%(light|dark)/icon%scale%(default).%extension%(png)",
      "EditorsSupport": ["word", "cell", "slide", "pdf"],
      "type": "background",
      "store": {
        "background": {"light": "linear-gradient(...)", "dark": "linear-gradient(...)"},
        "screenshots": ["resources/store/screenshots/screen_1.png"],
        "icons": {"light": "resources/store/icons", "dark": "resources/store/icons"},
        "categories": ["ai", "work", "recommended"]
      }
    }
  ]
}
```

**Key fields:**
- `guid` – Globally unique identifier (must start with `asc.`)
- `variations` – Different plugin modes (usually one)
- `EditorsSupport` – Which editors support the plugin (`word`, `cell`, `slide`, `pdf`)
- `type` – `background` (no UI), `panel` (sidebar), or `modal` (dialog)
- `store` – Marketplace presentation (background gradient, screenshots, icons, categories)

#### 3.1.2 plugin.js – Main Plugin Logic

Extends `Asc.plugin` class and implements lifecycle methods:

```javascript
class MyPlugin extends Asc.plugin {
  constructor() {
    super();
  }
  
  init() {
    // Register toolbar buttons, event handlers
    this.addButton({
      icon: "my-icon",
      hint: "My Plugin",
      onClick: this.showUI.bind(this)
    });
  }
  
  onAppReady() {
    // Editor is ready
  }
  
  showUI() {
    // Show plugin UI
    this.showDialog("index.html", { width: 400, height: 300 });
  }
}
```

#### 3.1.3 index.html – User Interface

HTML file that defines the plugin UI. Can include:
- Forms for user input
- Results display areas
- Interactive elements
- Embedded scripts and styles

#### 3.1.4 styles.css – Styling

CSS styles for the plugin UI. Supports theme-aware styling using CSS variables.

#### 3.1.5 translations/ – Localization

JSON files for multi-language support:
- `en.json`, `ru.json`, `de.json`, etc.
- Key-value pairs for all user-facing text

### 3.2 Plugin Types

1. **Background Plugins** (`type: "background"`) – No visible UI, run in background
2. **Panel Plugins** (`type: "panel"`) – Appear as sidebars (e.g., AI chat sidebar)
3. **Modal Plugins** (`type: "modal"`) – Show dialog windows
4. **Toolbar Plugins** – Add buttons to editor toolbar (via `buttons` configuration)

### 3.3 Integration with ONLYOFFICE Editors

Plugins interact with editors via the `Asc` API:

- **Asc.plugin** – Base class for all plugins
- **Asc.scope** – Access to editor content and selection
- **Asc.editor** – Editor instance methods
- **Asc.plugin.executeMethod()** – Execute editor commands

Common operations:
- Get selected text/cells/slides
- Insert content into document
- Modify formatting
- Create charts, tables, images
- Register custom spreadsheet functions

### 3.4 Plugin Loading Sequence

```
Editor starts → Checks enabled plugins → Downloads plugin bundles → 
Initializes plugin classes → Calls init() → Adds UI elements → Plugin ready
```

Plugins are loaded asynchronously. Each plugin runs in its own iframe for isolation.

---

## 4. Plugin Manager (store/) Architecture

### 4.1 Technology Stack

- **React** – UI components
- **Google Closure Compiler** – JavaScript minification and bundling
- **CSS3** – Styling with theme support (light/dark)
- **PostMessage API** – Communication with parent editor window

### 4.2 Key Components

1. **Plugin Listing** – Grid/list view of available plugins with search and filtering
2. **Plugin Details** – Detailed view with screenshots, description, version info
3. **Installation Manager** – Handles install/update/remove operations
4. **Category Navigation** – Browse plugins by category (ai, diagrams, themes, etc.)
5. **Settings** – Plugin configuration and preferences

### 4.3 Configuration

`store/config.json` – Maps plugin directory names to discussion forum IDs:
```json
[
  { "name": "ai", "discussion": "248" },
  { "name": "chess", "discussion": "246" },
  ...
]
```

### 4.4 Build Process

```bash
# Build the Plugin Manager
cd store/
# Uses scripts/build.js with Google Closure Compiler
```

The build process:
1. Compiles React components with Closure Compiler
2. Bundles CSS and assets
3. Generates production-ready files in `dist/` (or similar)

### 4.5 Development Tools

`store/plugin-dev/extension/` – Chrome extension for testing plugins:
- Injects local plugin code into Plugin Manager
- Allows testing without deploying to GitHub Pages
- Requires setting `DeveloperMarketplaceUrl` in localStorage

---

## 5. Plugin Packaging and Deployment

### 5.1 Packer Script (`packer/pack.py`)

**Purpose:** Create `.plugin` archives for distribution.

**Usage:**
```bash
python packer/pack.py [--old-mode]
```

**Process:**
1. Scans `sdkjs-plugins/content/` for plugin directories
2. Applies exclusion patterns (`.dev/`, `node_modules/`, `deploy/`)
3. Replaces HTML path references for local testing
4. Creates ZIP archive with `.plugin` extension
5. Optionally saves to `deploy/` directory within each plugin folder

### 5.2 Deployment Workflow

1. **Development** – Create plugin in `sdkjs-plugins/content/<category>/<plugin-name>/`
2. **Local Testing** – Use Chrome extension or desktop editor testing
3. **Packaging** – Run packer script to create `.plugin` file
4. **GitHub Pages** – Enable GitHub Pages on fork for web testing
5. **Submission** – Add plugin to `store/config.json` and create PR

### 5.3 Update Mechanism

Plugins are versioned via `config.json` → `version` field. The Plugin Manager checks versions and notifies users of updates.

---

## 6. Development Workflow

### 6.1 Setting Up Development Environment

```bash
# Clone our fork
git clone https://github.com/Comfac-Global-Group/onlyoffice.github.io
cd onlyoffice.github.io

# Switch to internal-docs branch for documentation
git checkout internal-docs

# Create feature branch for new plugin
git checkout main
git pull upstream master
git checkout -b feature/ai-spreadsheet-plugin
```

### 6.2 Creating a New Plugin

1. **Choose category** – `sdkjs-plugins/content/ai/` for AI plugins
2. **Create plugin structure:**
```bash
mkdir -p sdkjs-plugins/content/ai/spreadsheet-assistant
cd sdkjs-plugins/content/ai/spreadsheet-assistant
touch config.json plugin.js index.html styles.css
mkdir -p translations resources/{light,dark} resources/store/{screenshots,icons}
```

3. **Implement plugin logic** following existing plugin patterns
4. **Add localization** in `translations/`
5. **Create icons** for light/dark themes at multiple scales (1x, 1.25x, 1.5x, 1.75x, 2x)
6. **Add screenshots** for Plugin Manager

### 6.3 Testing Plugins

**Desktop Testing:**
1. Package plugin: `python packer/pack.py`
2. Install in ONLYOFFICE Desktop Editors (rename `.zip` to `.plugin`)
3. Use developer console (F1) for debugging

**Web Testing:**
1. Enable GitHub Pages on fork
2. Use Chrome extension from `store/plugin-dev/extension/`
3. Set `DeveloperMarketplaceUrl` in localStorage
4. Load Plugin Manager in Document Server

**Integration Testing:**
1. Deploy to test ONLYOFFICE Document Server
2. Test with Nextcloud/ownCloud integration
3. Validate security and performance

### 6.4 Code Quality Requirements

- Follow ONLYOFFICE plugin API conventions
- Support light/dark themes
- Provide complete translations for major languages
- Include CHANGELOG.md with version history
- Add comprehensive store configuration (background, screenshots, icons, categories)
- Ensure accessibility (WCAG 2.1 AA)

---

## 7. Contributing to Upstream (ONLYOFFICE)

### 7.1 Our Branch Strategy

```
main                    ──→ tracks upstream (ONLYOFFICE) - NO internal docs
├── internal-docs      ──→ contains RepoAnalysis.md, HowthisWorks.md (NEVER merged upstream)
├── feature/plugin-1   ──→ plugin development branches
└── feature/plugin-2   ──→ submit PRs from these branches
```

### 7.2 Submitting Plugin Pull Requests

**Process:**
1. Develop plugin in `feature/` branch
2. Ensure plugin follows ONLYOFFICE guidelines
3. Remove any internal documentation from commit
4. Push to our fork: `git push origin feature/ai-spreadsheet-plugin`
5. Create PR to ONLYOFFICE:
   - **Base repository:** `ONLYOFFICE/onlyoffice.github.io`
   - **Base branch:** `master`
   - **Head repository:** `Comfac-Global-Group/onlyoffice.github.io`
   - **Compare branch:** `feature/ai-spreadsheet-plugin`
6. Include plugin documentation and test results

### 7.3 Keeping Fork Updated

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

## 8. Internal Branch Strategy for Comfac-Global-Group

### 8.1 Branch Purposes

| Branch | Purpose | Merge To Upstream? |
|--------|---------|-------------------|
| **main** | Synced with ONLYOFFICE upstream | No (contains only upstream code) |
| **internal-docs** | Our internal documentation + upstream code | Never |
| **feature/*** | Plugin development | Yes (plugin code only) |
| **experimental/*** | Experimental plugins, not ready for upstream | No |

### 8.2 Workflow for Staff/Interns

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
2. Test locally using desktop editors or web testing
3. Commit changes: `git commit -m "Add AI spreadsheet assistant plugin"`
4. Push to fork: `git push -u origin feature/your-plugin`

### 8.3 Protecting Internal Documentation

- **.gitattributes** marks `RepoAnalysis.md` and `HowthisWorks.md` as `-export-ignore`
- These files never leave our `internal-docs` branch
- PRs are created from `feature/` branches that don't include internal docs

---

## 9. See Also

- **[HowthisWorks.md](./HowthisWorks.md)** – Beginner-friendly guide to ONLYOFFICE plugin development
- **[ONLYOFFICE Plugin API Documentation](https://api.onlyoffice.com/plugin/)** – Official plugin development reference
- **[ONLYOFFICE Plugin Development Guide](https://github.com/ONLYOFFICE/sdkjs-plugins)** – SDK and examples
- **[AI Prompt Function FRD](../onlyoffice-nextcloud/AI-prompt-function-for-spreadsheet-plugin-FRD.md)** – Requirements for AI spreadsheet plugin (to be updated for plugin architecture)

**Internal Note:** This documentation is for Comfac-Global-Group team use only. Never merge `internal-docs` branch upstream or include these files in PRs to ONLYOFFICE.

---

## Appendix A: Plugin Categories Reference

| Category | Description | Example Plugins |
|----------|-------------|-----------------|
| **ai** | Artificial Intelligence tools | ChatGPT, translation, grammar check |
| **diagrams** | Diagram and flowchart tools | Draw.io, diagrams.net |
| **icons** | Icon libraries | Material icons, custom icon sets |
| **themes** | Editor appearance themes | Dark theme, color schemes |
| **macros** | Automation and scripting | Custom macros, automation scripts |
| **wordpress** | WordPress integration | Publish to WordPress |
| **youtube** | Video embedding | YouTube video insertion |
| **zotero** | Reference management | Citation management |
| **chess** | Games and entertainment | Chess board |
| **speech** | Speech-related tools | Text-to-speech, speech recognition |

## Appendix B: Common Plugin Patterns

### B.1 Spreadsheet Plugin Pattern
```javascript
// Get selected range
const selection = Asc.scope.getSelection();
const range = selection.getRange();

// Read cell values
const values = range.getValues();

// Insert formula
Asc.editor.executeMethod("insertFormula", ["A1", "=SUM(B1:B10)"]);

// Create chart
Asc.editor.executeMethod("createChart", [{
  type: "bar",
  data: values,
  series: ["Sales"],
  categories: ["Q1", "Q2", "Q3", "Q4"]
}]);
```

### B.2 AI Integration Pattern
```javascript
// Call external AI API
async function callAI(prompt, context) {
  const response = await fetch("https://api.openai.com/v1/chat/completions", {
    method: "POST",
    headers: { "Authorization": `Bearer ${apiKey}`, "Content-Type": "application/json" },
    body: JSON.stringify({ model: "gpt-4", messages: [{ role: "user", content: prompt }] })
  });
  return response.json();
}
```

### B.3 Localization Pattern
```javascript
// Load translations
const translations = await fetch("translations/en.json").then(r => r.json());

// Use translated text
function t(key) {
  return translations[key] || key;
}

// In UI
document.getElementById("title").textContent = t("plugin_title");
```

---

*Last updated: March 29, 2026*
*Maintained by: Comfac-Global-Group Technical Documentation Team*