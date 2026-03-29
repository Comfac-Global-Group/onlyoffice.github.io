# How This Works — ONLYOFFICE Plugin Development

> **Who this is for:** Complete beginners and non-developers at Comfac-Global-Group.
> No coding experience needed to read this. If you want to learn to create plugins for ONLYOFFICE and share them with the community, start here.
>
> **If you're a developer** looking for architecture diagrams, API references, plugin structure, and technical contribution guides, see [RepoAnalysis.md](./RepoAnalysis.md) instead.
> 
> **Cross-reference:** Every section in this beginner's guide maps to specific technical sections in RepoAnalysis.md — see the [Detailed section references](#want-to-go-deeper) table at the end.

**Internal Use Only:** This documentation is for Comfac-Global-Group staff and interns. Never include these files in PRs to ONLYOFFICE.

---

## Table of Contents

1. [What Are ONLYOFFICE Plugins?](#1-what-are-onlyoffice-plugins)
2. [The Big Picture — How Plugins Work](#2-the-big-picture--how-plugins-work)
3. [The Folder Structure — What Lives Where](#3-the-folder-structure--what-lives-where)
4. [The Languages Used — Plain English](#4-the-languages-used--plain-english)
5. [Walking Through Creating a Simple Plugin](#5-walking-through-creating-a-simple-plugin)
6. [Spreadsheet Plugins — A Closer Look](#6-spreadsheet-plugins--a-closer-look)
7. [Key Files — What Each One Does](#7-key-files--what-each-one-does)
8. [How Plugin Security Works](#8-how-plugin-security-works)
9. [How to Make Your First Plugin Change](#9-how-to-make-your-first-plugin-change)
10. [Glossary — Words You'll See Everywhere](#10-glossary--words-youll-see-everywhere)
11. [Want to Go Deeper?](#want-to-go-deeper)

---

## 1. What Are ONLYOFFICE Plugins?

Imagine you're using Microsoft Word or Google Docs and you want to add extra features—like a grammar checker, translation tool, or chart generator. That's what ONLYOFFICE plugins do.

**Without plugins:**
- You have a basic document editor with standard features
- You can't extend functionality without coding
- You're limited to what the editor provides out-of-the-box

**With plugins:**
- You add new buttons and tools to the editor toolbar
- You get specialized features for specific tasks (AI assistance, diagrams, etc.)
- The editor becomes customizable for different workflows
- You can install/uninstall plugins without modifying the core editor

Plugins are like **apps for your document editor**. They run inside ONLYOFFICE Docs (the editor engine) and add new capabilities.

**Examples of existing plugins:**
- **AI Assistants** — ChatGPT integration for writing help
- **YouTube** — Embed YouTube videos in documents
- **Zotero** — Reference management for academic papers
- **Diagrams** — Create flowcharts and diagrams
- **Themes** — Change editor appearance
- **Translate** — Real-time document translation

---

## 2. The Big Picture — How Plugins Work

Here's how plugins integrate with the ONLYOFFICE ecosystem:

```
YOU (in your browser)
  │
  │  1. You open a document in ONLYOFFICE (via Nextcloud, Direct link, etc.)
  ▼
ONLYOFFICE DOCS SERVER  ←── The editor engine
  │   (runs on your server or cloud)
  │
  │  2. ONLYOFFICE checks which plugins are enabled
  │  3. Downloads plugin code from the Plugin Marketplace
  │  4. Loads plugins into the editor interface
  ▼
YOUR BROWSER displays editor with plugin buttons/tools
  │
  │  5. You click a plugin button (e.g., "AI Assistant")
  │  6. Plugin shows its interface (sidebar, dialog, etc.)
  │  7. You interact with the plugin (type prompts, select options)
  │  8. Plugin communicates with external services if needed
  │  9. Plugin modifies document or provides assistance
  ▼
DOCUMENT is updated with plugin changes
```

Three layers where plugins operate:
- **UI Layer** — Toolbar buttons, sidebars, dialog boxes
- **Logic Layer** — JavaScript code that processes user input
- **Service Layer** — External APIs (AI services, databases, etc.)

**Plugin Marketplace** — The "app store" where plugins are listed, downloaded, and updated. This repository (`onlyoffice.github.io`) contains both the marketplace code and all plugin code.

---

## 3. The Folder Structure — What Lives Where

```
onlyoffice.github.io/
│
├── sdkjs-plugins/          ← ALL plugin code lives here
│   ├── content/            ← Plugin categories
│   │   ├── ai/             ← AI plugins
│   │   ├── diagrams/       ← Diagram tools
│   │   ├── icons/          ← Icon sets
│   │   ├── themes/         ← Theme plugins
│   │   └── ...             ← 20+ categories
│   │
│   ├── themes/             ← Theme files
│   ├── macros/             ← Macro plugins
│   └── samples/            ← Example plugins
│
├── store/                  ← Plugin Marketplace UI
│   ├── src/                ← React components
│   ├── public/             ← Static assets
│   ├── scripts/            ← Build scripts
│   └── config/             ← Configuration
│
├── embed/                  ← Embedding resources
├── discussions-icons/      ← Icons for discussions
├── packer/                 ← Plugin packaging tools
└── storybook/              ← UI component documentation
```

### Inside a Typical Plugin Folder:

```
sdkjs-plugins/content/ai/chatgpt/
├── config.json         ← Plugin identity card (name, version, GUID)
├── plugin.js           ← Main plugin logic (the brain)
├── index.html          ← User interface (optional)
├── styles.css          ← Styling (colors, layout)
├── images/             ← Icons and graphics
└── translations/       ← Text in different languages
```

---

## 4. The Languages Used — Plain English

### JavaScript — The Plugin Language
**Runs on:** Your browser (inside ONLYOFFICE editor)
**Files:** `plugin.js` and other `.js` files
**Think of it as:** The plugin's brain — handles all the logic

JavaScript in plugins:
- Adds buttons to the editor toolbar
- Reacts when users click those buttons
- Modifies document content (insert text, format cells, create charts)
- Communicates with external APIs (AI services, databases)
- Shows dialog boxes and sidebars

```javascript
// Example: Adding a toolbar button
Asc.plugin.button = function() {
  return {
    primary: true,
    icon: "ai-icon",
    onClick: function() {
      // Show AI sidebar when clicked
      this.showAISidebar();
    }
  };
};
```

### HTML & CSS — The Appearance Languages
**HTML** (`index.html`) — The skeleton of plugin UI (buttons, inputs, text areas)
**CSS** (`styles.css`) — The skin (colors, sizes, layout)

```html
<!-- Example plugin dialog -->
<div class="ai-sidebar">
  <textarea placeholder="Ask AI..."></textarea>
  <button class="send-btn">Send</button>
</div>
```

```css
/* Style the sidebar */
.ai-sidebar {
  width: 300px;
  background: white;
  border-left: 1px solid #ccc;
}
```

### JSON — The Configuration Language
**JSON** (`config.json`) — Plugin metadata in a simple key-value format

```json
{
  "name": "AI Spreadsheet Assistant",
  "version": "1.0.0",
  "guid": "asc.{AI-PLUGIN-GUID}",
  "description": "AI-powered spreadsheet help"
}
```

---

## 5. Walking Through Creating a Simple Plugin

### Scenario: Create a "Word Counter" plugin

**Step 1: Create plugin folder**
```
mkdir sdkjs-plugins/content/tools/word-counter
cd sdkjs-plugins/content/tools/word-counter
```

**Step 2: Create config.json**
```json
{
  "name": "Word Counter",
  "guid": "asc.{12345678-1234-1234-1234-123456789012}",
  "version": "1.0.0",
  "description": "Count words in document"
}
```

**Step 3: Create plugin.js**
```javascript
class WordCounterPlugin extends Asc.plugin {
  constructor() {
    super();
  }
  
  // Called when plugin loads
  init() {
    // Add button to toolbar
    this.addButton({
      icon: "word-count-icon",
      hint: "Count words",
      onClick: this.countWords.bind(this)
    });
  }
  
  countWords() {
    // Get document text
    const text = this.getDocumentText();
    const wordCount = text.split(/\s+/).length;
    
    // Show result
    this.showMessage(`Word count: ${wordCount}`);
  }
}
```

**Step 4: Create icon and style files**
- Add `word-count-icon.svg` for button icon
- Add `styles.css` for any styling

**Step 5: Test the plugin**
1. Build plugin (if needed)
2. Load in ONLYOFFICE test environment
3. Verify button appears and works

**Step 6: Submit to Plugin Marketplace**
1. Create PR to ONLYOFFICE repository
2. Include plugin code only (no internal docs)
3. Wait for review and inclusion

---

## 6. Spreadsheet Plugins — A Closer Look

Spreadsheet plugins work with `.xlsx`, `.ods`, and `.csv` files. They can:

### Common Spreadsheet Plugin Features:
- **Formula generators** — Create formulas from natural language
- **Chart assistants** — Suggest and create charts based on data
- **Data cleaners** — Remove duplicates, fix formatting
- **AI analysis** — Analyze trends, predict values
- **Import/export tools** — Convert between formats

### How Spreadsheet Plugins Access Data:
```javascript
// Get selected cell range
const selection = this.getSelection();
// selection = { sheet: "Sheet1", range: "A1:B10" }

// Get cell values
const values = this.getCellValues(selection.range);
// values = [[1, 2], [3, 4], [5, 6]]

// Set cell values
this.setCellValues("C1", [[7], [8], [9]]);

// Insert formula
this.insertFormula("D1", "=SUM(A1:A10)");
```

### AI Spreadsheet Plugin (Our Goal):
Based on our [AI Prompt Function FRD](../onlyoffice-nextcloud/AI-prompt-function-for-spreadsheet-plugin-FRD.md), we want to create a plugin that:
1. Adds "AI Assistant" button to spreadsheet toolbar
2. Shows sidebar for natural language prompts
3. Converts prompts to formulas ("sum column A" → `=SUM(A:A)`)
4. Creates charts from descriptions
5. Analyzes data patterns

---

## 7. Key Files — What Each One Does

### Plugin Core Files:
| File | Purpose | When to Edit |
|------|---------|--------------|
| **config.json** | Plugin identity — name, version, GUID, dependencies | Changing plugin name, version, or adding new features |
| **plugin.js** | Main plugin logic — buttons, event handlers, document interaction | Adding new functionality or fixing bugs |
| **index.html** | User interface — dialog boxes, sidebars, forms | Changing how the plugin looks |
| **styles.css** | Styling — colors, layout, animations | Changing appearance |

### Repository Management Files:
| File | Purpose |
|------|---------|
| **store/package.json** | JavaScript dependencies for Plugin Marketplace |
| **store/src/App.js** | Main React component for Plugin Manager |
| **.github/workflows/** | CI/CD pipelines for testing and deployment |
| **.gitattributes** | Marks internal docs as export-ignore |

### Internal Documentation (Our Team Only):
| File | Purpose |
|------|---------|
| **RepoAnalysis.md** | Technical architecture guide (this file) |
| **HowthisWorks.md** | Beginner-friendly guide (this file) |

---

## 8. How Plugin Security Works

### Sandbox Environment
Plugins run in a **sandbox** — a restricted environment that:
- Limits access to user's computer
- Controls what external websites plugins can contact
- Prevents plugins from stealing document data

### Permission System
Plugins declare what they need access to:
- **Document content** — Read/write document text
- **External APIs** — Contact external services (AI, databases)
- **User information** — Access user name, email (with consent)
- **File system** — Save/load files (limited)

### Code Review Process
Before plugins appear in the Marketplace:
1. ONLYOFFICE team reviews plugin code
2. Checks for security vulnerabilities
3. Tests plugin functionality
4. Verifies privacy compliance

### For Our AI Plugin:
We must ensure:
- **Data privacy** — Configurable levels (full, anonymized, metadata-only)
- **User consent** — Clear explanation of what data is sent to AI
- **Secure communication** — HTTPS encryption for all API calls
- **Audit logging** — Record prompts and responses for compliance

---

## 9. How to Make Your First Plugin Change

### Change 1: Rename a Plugin Button (Super Easy)
**Goal:** Change "AI Assistant" to "AI Helper"

**File:** `plugin.js`
Find the button definition and change the `hint` property:
```javascript
// Before:
hint: "AI Assistant"

// After:
hint: "AI Helper"
```

### Change 2: Add a New Plugin Setting (Intermediate)
**Goal:** Add "API Key" field to plugin settings

**File:** `config.json`
Add to the configuration:
```json
"settings": {
  "apiKey": {
    "type": "string",
    "label": "OpenAI API Key",
    "default": ""
  }
}
```

**File:** `plugin.js`
Read the setting:
```javascript
const apiKey = this.getSetting("apiKey");
```

### Change 3: Create a New Spreadsheet Function (Advanced)
**Goal:** Add `=AIPROMPT(cell, prompt)` formula

**File:** `plugin.js`
Register custom function:
```javascript
this.registerFunction("AIPROMPT", 2, async function(cell, prompt) {
  const result = await callAI(cell.value, prompt);
  return result;
});
```

### The Development Cycle
| Change Type | What to Do After |
|-------------|------------------|
| JavaScript (`.js`) | Refresh browser — changes load automatically |
| HTML/CSS (`.html`, `.css`) | Refresh browser |
| Configuration (`.json`) | May require plugin reinstall |
| Internal docs (`.md`) | No effect on plugin — for team only |

---

## 10. Glossary — Words You'll See Everywhere

**API** — Application Programming Interface. Rules for how software components talk to each other. Our plugin uses ONLYOFFICE's API to interact with documents.

**Asc.plugin** — The base class for ALL ONLYOFFICE plugins. Your plugin extends this class.

**config.json** — The plugin's identity card. Contains name, version, GUID, and settings.

**GUID** — Globally Unique Identifier. A unique code for each plugin (format: `asc.{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}`).

**Marketplace** — The "app store" for ONLYOFFICE plugins. Users browse, install, and update plugins here.

**Sandbox** — A secure, isolated environment where plugins run. Prevents plugins from harming your computer or stealing data.

**SDK** — Software Development Kit. Tools and libraries for building plugins.

**Store** — The `store/` directory in this repository — the code for the Plugin Marketplace UI.

**UI** — User Interface. What users see and interact with (buttons, dialogs, sidebars).

**Upstream** — The original ONLYOFFICE repository (`ONLYOFFICE/onlyoffice.github.io`). We sync with this to get updates.

**Our Fork** — Our copy of the repository (`Comfac-Global-Group/onlyoffice.github.io`) where we keep internal docs.

---

## Want to Go Deeper?

**Read these files in this order to understand the full flow:**
1. `sdkjs-plugins/content/ai/chatgpt/config.json` — Simple plugin configuration
2. `sdkjs-plugins/content/ai/chatgpt/plugin.js` — AI plugin implementation
3. `store/src/App.js` — How the Plugin Marketplace works
4. `sdkjs-plugins/content/zotero/plugin.js` — Complex plugin example

**For the complete technical reference** — plugin architecture, API details, contribution guides — see [RepoAnalysis.md](./RepoAnalysis.md).

**Detailed section references:**
If you want to dive deeper into specific topics covered in this guide, here are the corresponding sections in RepoAnalysis.md:

| This Guide Section | RepoAnalysis.md Section | What You'll Find There |
|-------------------|-------------------------|------------------------|
| 1. What Are ONLYOFFICE Plugins? | 1. What Is This Project? | Project overview and ecosystem |
| 2. The Big Picture — How Plugins Work | 3. Plugin Architecture | Technical plugin structure and integration |
| 3. The Folder Structure — What Lives Where | 2. Top-Level Directory Structure | Complete directory breakdown |
| 4. The Languages Used — Plain English | 3. Plugin Architecture | JavaScript/HTML/CSS in plugins |
| 5. Walking Through Creating a Simple Plugin | 4. Plugin Development Workflow | Step-by-step development guide |
| 6. Spreadsheet Plugins — A Closer Look | *Spreadsheet-specific plugin patterns* | Examples of spreadsheet plugin code |
| 7. Key Files — What Each One Does | 3. Plugin Architecture | Detailed file purposes |
| 8. How Plugin Security Works | *Security considerations in plugins* | Sandbox, permissions, review process |
| 9. How to Make Your First Plugin Change | 4. Plugin Development Workflow | Practical modification examples |
| *Contributing to ONLYOFFICE* | 5. Contributing to Upstream | PR process and branch strategy |
| *Our Internal Workflow* | 6. Internal Branch Strategy | Team collaboration guidelines |

**To contribute back to the community:**
1. Fork this repository on GitHub (we already have: `Comfac-Global-Group/onlyoffice.github.io`)
2. Make your plugin changes in a `feature/` branch
3. Test your plugin thoroughly
4. Submit a Pull Request to `ONLYOFFICE/onlyoffice.github.io` with plugin code only (no internal docs)
5. Wait for review and potential inclusion in the official Plugin Marketplace

**For Comfac-Global-Group team members:**
- Always work from `feature/` branches
- Never merge `internal-docs` branch to main
- Keep internal documentation updated as you learn
- Share plugin development knowledge with the team

*The best way to learn plugin development is to create a simple plugin, see what breaks, and figure out why. Every plugin developer learned exactly this way.*


