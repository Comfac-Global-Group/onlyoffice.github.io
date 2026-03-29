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

## 3. The Folder Structure — What Lives Where

```
onlyoffice-nextcloud/
│
├── appinfo/          ← Tells Nextcloud this app exists and what it can do
├── lib/              ← The backend "brain" (PHP code, runs on the server)
├── src/              ← The frontend "face" (JavaScript, runs in the browser)
├── templates/        ← HTML page skeletons (the bare structure of each page)
├── css/              ← Styling (colors, sizes, layout of the UI)
├── img/              ← Icons and images used in the interface
├── assets/           ← Default blank document templates (.docx, .xlsx, etc.)
├── l10n/             ← Translations into 20+ languages
├── composer.json     ← List of PHP tools this plugin depends on
├── package.json      ← List of JavaScript tools this plugin depends on
└── webpack.js        ← Instructions for packaging the JavaScript files
```

### Think of it like a restaurant:

| Folder | Restaurant Analogy |
|--------|--------------------|
| `appinfo/` | The restaurant license and health permit |
| `lib/` | The kitchen — handles all the logic, invisible to diners |
| `src/` | The dining room — what the customer sees and interacts with |
| `templates/` | The plates — the basic shape that food is presented on |
| `css/` | Interior decoration — colors, layout, appearance |
| `img/` | Signage and branding |
| `l10n/` | Menus printed in different languages |

---

## 4. The Languages Used — Plain English

This plugin uses three main languages. Here's what each one does and what it looks like:

### PHP — The Server Language

**Runs on:** Your server (the computer hosting Nextcloud)
**Files:** Everything in `/lib/` and `/templates/`
**Think of it as:** The kitchen staff — the user never sees this directly

PHP handles things that happen *before* you see anything in your browser:
- Checking if you're logged in and have permission
- Looking up the file in Nextcloud's storage
- Creating security tokens
- Saving changes to the database

```php
// Lines starting with // are comments — they explain but don't do anything
// This function checks if a file can be edited
public function canEdit($fileId) {
    $file = $this->rootFolder->getById($fileId);
    return $file->isReadable();
}
```

### JavaScript — The Browser Language

**Runs on:** Your browser (Chrome, Firefox, etc.)
**Files:** Everything in `/src/`
**Think of it as:** The interactive part of the dining room

JavaScript handles things that happen *in your browser*:
- Adding "Edit in ONLYOFFICE" to the right-click menu
- Loading the ONLYOFFICE editor inside the page
- Reacting when you click buttons
- Sending updates to the server without refreshing the page

```javascript
// This adds a menu item when you right-click a file
registerFileAction({
    name: 'Edit in ONLYOFFICE',
    exec: (file) => openEditor(file.id)
});
```

### CSS — The Style Language

**Runs on:** Your browser
**Files:** Everything in `/css/`
**Think of it as:** Interior decoration — controls appearance only, nothing else

```css
/* This makes the editor fill the whole screen */
#iframeEditor {
    width: 100%;
    height: 100vh;
}
```

---

## 5. Walking Through a Real Scenario

### Scenario: Alice opens a Word document to edit it

**Step 1: Alice clicks "Edit in ONLYOFFICE"**

This menu item was added by `src/main.js`. When Alice clicks it, her browser navigates to a URL like:
```
https://yournextcloud.com/apps/onlyoffice/42
```
Where `42` is the file's ID number in Nextcloud's database.

**Step 2: Nextcloud's PHP code takes over**

The file `lib/Controller/EditorController.php` has a function called `index()` that handles this URL. It:
1. Asks Nextcloud: "Who is Alice? Is she logged in?"
2. Asks Nextcloud: "Does file #42 exist? Can Alice edit it?"
3. Figures out the file type (is it a `.docx`? a `.xlsx`?)
4. Creates a "document key" — a unique code for this editing session
5. Creates a JWT token (a signed permission slip)
6. Sends back the editor page

**Step 3: Alice's browser loads the editor page**

The file `templates/editor.php` is just an HTML skeleton — mostly an empty placeholder div. The real work is done by JavaScript that loads next.

**Step 4: editor.js runs in Alice's browser**

The file `src/editor.js` runs and:
1. Reads the file ID and security token from the page
2. Asks Nextcloud: "Give me the full editor configuration"
3. Nextcloud responds with a data package (called JSON) containing the editor server URL, the file download URL, the save callback URL, Alice's name and permissions, and editor settings
4. Loads the ONLYOFFICE JavaScript library from the document server
5. Creates the editor and it appears on screen

**Step 5: ONLYOFFICE downloads the file**

ONLYOFFICE's server requests the file from Nextcloud. The file `lib/Controller/CallbackController.php` verifies the security token and sends back the file content.

**Step 6: Alice edits**

Alice types, formats, inserts images — all inside ONLYOFFICE's editor. Nextcloud doesn't track individual keystrokes, only the final saved state.

**Step 7: Changes are saved**

Every ~10 seconds and when Alice closes the editor, ONLYOFFICE sends the updated file to Nextcloud's `CallbackController.track()`, which saves it, creates a version entry, and notifies any collaborators.

If Bob was also editing at the same time, both editors are connected to the same ONLYOFFICE server and they see each other's changes in real time.

---

## 6. Spreadsheets — A Closer Look

Spreadsheets (`.xlsx`, `.ods`, `.csv`) work exactly like documents above, with a few differences.

### Spreadsheet file types

| Format | Full name | Can edit? |
|--------|-----------|-----------|
| `.xlsx` | Excel Spreadsheet | Yes |
| `.xltx` | Excel Template | Yes |
| `.xlsm` / `.xlsb` | Excel with Macros | Yes |
| `.ods` | OpenDocument Spreadsheet | Yes |
| `.csv` | Comma-Separated Values | Yes (limited) |
| `.xls` | Old Excel format | View only |
| `.numbers` | Apple Numbers | View only |

### How spreadsheet type is detected

When you open a file, the plugin looks at its extension and assigns it a "document type" code:
- `cell` → spreadsheets (XLSX, ODS, CSV)
- `word` → text documents
- `slide` → presentations
- `pdf` → PDF files

This type code is sent to ONLYOFFICE, which then shows the right editor (formula bar, sheet tabs, chart tools, etc.).

The code that does this detection lives in `lib/Controller/EditorApiController.php`.

### Creating a new spreadsheet

When you click **+ New Spreadsheet** in Nextcloud Files:
1. `src/main.js` checks if any spreadsheet templates exist
2. If yes — a template picker appears (`src/template.js`)
3. If no — a blank `.xlsx` file is created from `assets/document-templates/{locale}/new.xlsx`
4. The new file is saved to your current folder
5. The editor opens automatically

### Spreadsheet-specific features in the editor

These features are provided by ONLYOFFICE Docs (not this plugin), but the plugin controls whether they're enabled:
- Formula bar
- Sheet tabs (add, rename, reorder sheets)
- Chart insertion
- Pivot tables
- Data validation
- Conditional formatting

The plugin passes a configuration object to ONLYOFFICE that says which features are switched on. That configuration is assembled in `lib/Controller/EditorApiController.php`.

---

## 7. Key Files — What Each One Does

### Backend (PHP — runs on the server)

#### `appinfo/info.xml`
The plugin's identity card. Tells Nextcloud its name, version, what permissions it needs, and that it works with Nextcloud 33.
**Edit this when:** Changing the plugin's name, version, or description.

#### `appinfo/routes.php`
The URL map — links every URL pattern to a PHP function.
```php
// When someone visits /apps/onlyoffice/42, call EditorController's index() function
['name' => 'editor#index', 'url' => '/{fileId}', 'verb' => 'GET']
```
**Edit this when:** Adding a new page or API endpoint.

#### `lib/AppConfig.php`
The master settings file. Stores and retrieves every configuration option — server URLs, security settings, which file formats are editable, watermark options, editor theme, and more. Everything the admin can set flows through here.
**Edit this when:** Adding a new admin setting.

#### `lib/Controller/EditorController.php`
The main traffic director. Handles opening the editor, creating new files, and converting between formats.
**Edit this when:** Changing how the editor opens or adding new document-related features.

#### `lib/Controller/EditorApiController.php`
Generates the editor configuration object (the JSON package that tells ONLYOFFICE everything it needs to know). This is where document types are assigned (`cell`, `word`, `slide`, `pdf`) and where feature flags are applied.
**Edit this when:** Changing what configuration gets sent to ONLYOFFICE.

#### `lib/Controller/CallbackController.php`
The mailbox that receives messages *from* ONLYOFFICE. Handles incoming file saves (`track()`) and file download requests (`download()`).
**Edit this when:** Changing how files are saved back to Nextcloud.

#### `lib/Crypt.php`
Creates and verifies JWT security tokens. Short file, rarely needs changing.

#### `lib/TemplateManager.php`
Manages document templates — stores them in Nextcloud's appdata folder, handles listing, creating, and deleting them.
**Edit this when:** Changing how templates work.

---

### Frontend (JavaScript — runs in the browser)

#### `src/main.js`
The Files app integration. Makes "Edit in ONLYOFFICE" appear in the right-click menu, and adds "New Document", "New Spreadsheet", "New Presentation" to the + menu.
**Edit this when:** Adding or renaming menu items.

#### `src/editor.js`
The editor page brain. Fetches the configuration from the backend, creates the ONLYOFFICE editor, and handles events like saving and closing.
**Edit this when:** Changing how the editor loads or behaves.

#### `src/listener.js`
Listens to events *inside* the ONLYOFFICE editor and handles them on the Nextcloud side — for example, catching "Save As" and routing it through Nextcloud.

#### `src/settings.js`
Makes the admin settings page interactive.

#### `src/share.js`
Adds sharing controls to the editor sidebar.

#### `src/viewer.js`
Opens documents in view-only mode when the user doesn't have edit permission.

#### `src/template.js`
Shows the template picker dialog when creating a new document.

---

### Templates (HTML skeletons)

#### `templates/editor.php`
The editor page HTML. The key part is this single empty div:
```html
<div id="iframeEditor"></div>
```
`editor.js` fills this div with the entire ONLYOFFICE editor.

#### `templates/settings.php`
The admin settings form HTML.

---

### Styles (CSS)

| File | What it styles |
|------|----------------|
| `css/editor.css` | Editor page layout — makes the editor fill the screen |
| `css/main.css` | "Edit in ONLYOFFICE" menu items in the Files app |
| `css/settings.css` | Admin settings form |
| `css/share.css` | Sharing sidebar |
| `css/template.css` | Template picker dialog |
| `css/viewer.css` | Read-only viewer |
| `css/format.css` | File format icons next to file names |

---

## 8. How Security Works

Security is critical because files travel between Nextcloud and a separate ONLYOFFICE server. Here's how it's kept safe:

### JWT Tokens — Signed Permission Slips

JWT stands for "JSON Web Token". Think of it like this:

> Nextcloud hands ONLYOFFICE a sealed envelope saying:
> "This note authorizes file #42 to be downloaded. Signed: Nextcloud."
> The seal uses a secret key that only Nextcloud and ONLYOFFICE know.

ONLYOFFICE checks the seal and trusts the contents.

**Why this matters:** Without JWT, anyone who guessed the download URL could steal your files. The code that creates and checks these tokens is `lib/Crypt.php`.

### Content Security Policy (CSP)

Browsers block pages from loading content from unknown servers. The file `lib/Listeners/ContentSecurityPolicyListener.php` tells the browser: "The ONLYOFFICE server is approved — allow it." Without this, the editor iframe would be blocked.

### Permission Checks

Every file open, edit, or download request is checked by the PHP backend:
1. Is the user logged in?
2. Do they have permission to access this specific file?
3. Is the share link still valid (if using a shared link)?

These checks happen in `EditorController.php` and `FileUtility.php`.

### File Locking

When you open a file, the plugin records it in a database table (`onlyoffice_filekey`). This prevents conflicting edits and is cleaned up automatically by a background task (`lib/Cron/EditorsCheck.php`).

---

## 9. How to Make Your First Change

Here are some beginner-friendly modifications to try. Each one teaches you something different about how the code works.

### Change 1: Rename a Menu Item (Super Easy — CSS/JS only)

**Goal:** Change "Edit in ONLYOFFICE" to "Open in ONLYOFFICE"

**File:** `src/main.js`

Find:
```javascript
t('onlyoffice', 'Edit in ONLYOFFICE')
```
Change the text inside the quotes. The `t()` function is the translation helper — for testing you can just put your English text directly.

After changing a `.js` file, run `npm run build` to rebuild, then hard-refresh your browser (Ctrl+Shift+R).

**What you learned:** How text labels in the UI are defined and how to rebuild JavaScript.

---

### Change 2: Add a New Supported File Format (Intermediate)

**Goal:** Allow `.md` (Markdown) files to open as plain text in ONLYOFFICE

**File:** `lib/AppConfig.php`

Search for where file formats are listed (look for `'txt'` or `'csv'`). Add `'md'` to the list of text-editable formats.

PHP files take effect immediately — no build step needed. Just refresh the page.

**What you learned:** How the plugin decides which files it can handle, and that PHP changes are instant.

---

### Change 3: Change the Default Editor Theme (Intermediate)

**Goal:** Make the editor always open in dark mode

**File:** `lib/AppConfig.php`

Search for `customizationTheme`. The possible values are:
`theme-system`, `theme-light`, `theme-classic-light`, `theme-dark`, `theme-contrast-dark`, `theme-white`, `theme-night`

Change the default to `theme-dark`.

**What you learned:** How settings in PHP flow through to the ONLYOFFICE editor configuration.

---

### Change 4: Add a New Blank Spreadsheet Template (Easy)

**Goal:** Add a pre-formatted blank spreadsheet that appears when creating a new file

**Steps:**
1. Create or find an `.xlsx` file formatted how you want
2. Copy it into `assets/document-templates/en/` (or the locale folder for your language)
3. Upload it as a template via the ONLYOFFICE admin settings page in Nextcloud

**What you learned:** Where default templates live and how the template system works.

---

### The Development Cycle

| File type changed | What to do after |
|-------------------|-----------------|
| `.php` | Refresh browser — changes are instant |
| `.js` or `.css` | Run `npm run build`, then Ctrl+Shift+R |
| `.json` in `assets/` | Refresh browser |

---

## 10. Glossary — Words You'll See Everywhere

**API** — Application Programming Interface. A set of rules for how two pieces of software talk to each other. When ONLYOFFICE asks Nextcloud for a file, it uses Nextcloud's API.

**Callback** — A request that goes in the "reverse" direction. Usually your browser calls the server. A "callback" is when the ONLYOFFICE server calls the Nextcloud server — how ONLYOFFICE notifies Nextcloud that a file was saved.

**Controller** — A PHP file that handles a specific group of web requests. Think of each controller as a department manager responsible for a specific set of tasks.

**CSS** — Cascading Style Sheets. Controls visual appearance (colors, sizes, layout). Cannot perform any logic.

**Database** — Where persistent data is stored. Nextcloud uses a database to remember user accounts, file metadata, plugin settings, and active editing sessions.

**Event / Listener** — An "event" is something that happens (like "the Files app loaded"). A "listener" is code that waits for that event and runs in response. This is how the plugin hooks into Nextcloud without Nextcloud needing to know about it in advance.

**Frontend** — The part that runs in the user's browser (JavaScript, CSS, HTML).

**Backend** — The part that runs on the server (PHP).

**iframe** — An "inline frame" — a window-within-a-window in a web page. The ONLYOFFICE editor loads inside an iframe on the Nextcloud page. This is how one website can embed content served by a completely different server.

**JSON** — JavaScript Object Notation. A simple, human-readable data format for passing information between systems. Example: `{"name": "Alice", "fileId": 42}`

**JWT** — JSON Web Token. A signed security token that proves a request is legitimate — like a tamper-proof permission slip. Both Nextcloud and ONLYOFFICE share a secret key used to sign and verify these tokens.

**MIME type** — A code that identifies a file's format. For example, `.xlsx` files have the MIME type `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`. Nextcloud uses MIME types internally to decide which app should handle a file.

**Nextcloud** — An open-source file hosting platform (like a self-hosted Google Drive). This plugin runs *inside* Nextcloud.

**npm** — Node Package Manager. A tool for installing JavaScript tools and libraries. `npm run build` packages all the source JavaScript into the final files the browser loads.

**ONLYOFFICE Docs** — The separate server that runs the actual document editor. This plugin connects Nextcloud to it.

**PHP** — A programming language that runs on web servers. Nextcloud itself is written in PHP. All files in `/lib/` are PHP.

**Plugin / App** — In Nextcloud, a plugin is called an "app". This whole repository is one Nextcloud app.

**Route** — A mapping from a URL to a piece of code. "When someone visits `/apps/onlyoffice/42`, run this function."

**Webpack** — A tool that takes all the JavaScript files in `/src/` and bundles them into optimized files the browser loads. Run with `npm run build`.

---

## Want to Go Deeper?

**Read these files in this order to understand the full flow:**
1. `appinfo/routes.php` — all URLs the plugin handles
2. `lib/Controller/EditorController.php` — what happens when you open a file
3. `lib/Controller/CallbackController.php` — how ONLYOFFICE saves back to Nextcloud
4. `src/main.js` — how the plugin hooks into Nextcloud's Files UI
5. `src/editor.js` — how the editor is created in the browser

**For the complete technical reference** — architecture diagrams, all API endpoints, database schema, security details, and developer contribution guides by difficulty level — see [RepoAnalysis.md](./RepoAnalysis.md).

**Detailed section references:**
If you want to dive deeper into specific topics covered in this guide, here are the corresponding sections in RepoAnalysis.md:

| This Guide Section | RepoAnalysis.md Section | What You'll Find There |
|-------------------|-------------------------|------------------------|
| 1. What Does This Plugin Do? | 1. What Is This Project? | Project overview, key facts, and capabilities |
| 2. The Big Picture — How It All Connects | 3. How It Works — The Big Picture | Detailed architecture diagrams and workflow |
| 3. The Folder Structure — What Lives Where | 2. Top-Level Directory Structure | Complete directory breakdown with file purposes |
| 4. The Languages Used — Plain English | 4. Backend Architecture (PHP) & 5. Frontend Architecture (JavaScript) | Technical deep dives into PHP and JavaScript code |
| 5. Walking Through a Real Scenario | 3. How It Works — The Big Picture | Step-by-step technical flow of document editing |
| 6. Spreadsheets — A Closer Look | 6. Supported File Types | Full list of all supported formats (not just spreadsheets) |
| *AI Prompt Function for Spreadsheets* | [AI-prompt-function-for-spreadsheet-plugin-FRD.md](./AI-prompt-function-for-spreadsheet-plugin-FRD.md) | Modular AI function requirements and implementation guide |
| 7. Key Files — What Each One Does | 12. Key Files to Read First | Priority reading order for understanding the codebase |
| 8. How Security Works | 7. Security Architecture | JWT tokens, CSP, permission checks, and file locking |
| 9. How to Make Your First Change | 10. Common Contribution Areas | Easy, medium, and advanced contribution opportunities |
| *Configuration & Admin Settings* | 8. Configuration Options (Admin Settings) | All available admin settings and their purposes |
| *Build & Development Tools* | 9. Build System & 11. Development Setup | Build commands, CI/CD workflows, and setup instructions |

**To contribute back to the community:**
1. Fork this repository on GitHub
2. Make your change on your own copy
3. Test it on your own Nextcloud instance
4. Submit a Pull Request describing what you changed and why

*The best way to learn code is to change something small, see what breaks, and figure out why. Every developer learned exactly this way.*
