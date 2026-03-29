# AI Spreadsheet Assistant Plugin Requirements Document (FRD)

> **Cross-references:**
> - For technical architecture of the ONLYOFFICE Plugin Marketplace, see [RepoAnalysis.md](./RepoAnalysis.md)
> - For beginner-friendly overview of plugin development, see [HowthisWorks.md](./HowthisWorks.md)
> - For detailed spreadsheet plugin functionality, see [HowthisWorks.md#6-spreadsheet-plugins--a-closer-look](./HowthisWorks.md#6-spreadsheet-plugins--a-closer-look)
> - **Note:** This is a **ONLYOFFICE plugin** that runs inside the ONLYOFFICE Document Editor, not a Nextcloud app. The plugin is distributed via the ONLYOFFICE Plugin Marketplace.

## Document Overview
This Function Requirements Document (FRD) defines the specifications for an AI Spreadsheet Assistant plugin for ONLYOFFICE Document Editor. The plugin provides AI-powered assistance for spreadsheet operations via natural language prompts, formula generation, data analysis, and insight generation. The plugin is designed as a modular ONLYOFFICE plugin that can be installed/uninstalled without affecting core editor functionality.

**Modular FRDs:** This main FRD is supplemented by modular FRDs for each major capability. See the [FRD-modules](./FRD-modules/) directory for detailed specifications of individual features.

## 1. Product Overview

### 1.1 Purpose
Enable ONLYOFFICE users to interact with spreadsheets using natural language prompts powered by Ollama (or compatible AI backend). Users can ask questions about their data, generate formulas, create charts, and perform data transformations through a conversational interface directly within the ONLYOFFICE spreadsheet editor.

### 1.2 Scope
- In-editor AI sidebar integrated into ONLYOFFICE Document Editor
- Support for XLSX, ODS, and CSV spreadsheet formats
- Natural language to formula conversion
- Data summary and insight generation
- Chart creation from natural language descriptions
- Cell range analysis and predictions
- Plugin architecture with isolated activation/deactivation
- Client-side plugin with optional backend AI service integration

### 1.3 Out of Scope
- AI training on user data
- Real-time collaborative AI prompts
- Voice interface
- Integration with non-spreadsheet document types (initial release)
- Offline AI model execution (requires network connection to AI backend)

## 2. Functional Requirements

### 2.1 Core AI Prompt Interface
**FR-001:** AI Sidebar  
The plugin shall add an AI sidebar to the ONLYOFFICE spreadsheet editor, accessible via toolbar button or keyboard shortcut.

**FR-002:** Natural Language Input  
Users shall be able to type natural language prompts in the sidebar (e.g., "sum column A", "create a chart for sales data", "predict next quarter revenue").

**FR-003:** Prompt History  
The sidebar shall maintain a history of previous prompts and responses for the current session.

**FR-004:** Multi-language Support  
The AI shall support prompts in languages matching the editor's UI language or user-configured preference.

### 2.2 Formula Generation
**FR-005:** Formula Suggestion  
Given a natural language description of a calculation, the AI shall generate appropriate spreadsheet formulas (Excel/Google Sheets syntax).

**FR-006:** Formula Explanation  
Users can select an existing formula in the spreadsheet and ask the AI to explain it in plain language.

**FR-007:** Formula Optimization  
The AI shall suggest optimizations for complex formulas (e.g., replace nested IFs with SWITCH).

### 2.3 Data Analysis
**FR-008:** Data Summary  
Users can select a cell range and ask "summarize this data" to receive statistical summary (mean, median, min, max, trends).

**FR-009:** Pattern Detection  
The AI shall identify patterns, outliers, and anomalies in selected data ranges.

**FR-010:** Predictive Analysis  
Based on historical data, the AI shall generate simple forecasts (linear regression, moving averages).

### 2.4 Chart Generation
**FR-011:** Chart from Description  
Users can describe a desired chart ("show sales by month as a bar chart") and the AI shall insert an appropriate chart object.

**FR-012:** Chart Recommendation  
The AI shall recommend optimal chart types for selected data ranges.

### 2.5 Data Transformation
**FR-013:** Data Cleaning  
Users can request common data cleaning operations ("remove duplicates", "split column by delimiter", "convert text to numbers").

**FR-014:** Data Enrichment  
The AI shall suggest external data sources or formulas to enrich existing data (e.g., adding country codes, currency conversion).

### 2.6 Integration with ONLYOFFICE Editor
**FR-015:** Editor Integration  
The AI sidebar shall integrate with ONLYOFFICE Document Editor via the existing extension API.

**FR-016:** Context Awareness  
The AI shall have access to spreadsheet metadata (sheet names, column headers, selected ranges) to provide context-aware responses.

**FR-017:** Secure Communication  
All AI requests shall be transmitted securely to the Ollama backend with proper authentication.

### 2.7 Configuration and Administration
**FR-018:** Plugin Settings  
Users shall be able to configure Ollama endpoint URL, API keys, and feature toggles via plugin settings dialog.

**FR-019:** Privacy Controls  
Users shall be able to control data privacy levels (full, anonymized, metadata-only) and grant/revoke consent for data sharing.

**FR-020:** Usage History  
The plugin shall maintain a local history of prompts and responses for the current session, with option to clear history.

## 3. Non-Functional Requirements

### 3.1 Performance
**NFR-001:** Response Time  
AI responses shall be returned within 5 seconds for 90% of requests.

**NFR-002:** Editor Performance  
The AI sidebar shall not degrade editor performance (maintain 60fps scrolling).

### 3.2 Security
**NFR-003:** Data Privacy  
Spreadsheet data sent to AI backend shall be configurable (none, anonymized, full) with clear user consent.

**NFR-004:** Authentication  
All AI API calls shall use secure authentication (API keys, tokens, or IP whitelisting) as configured by the user.

**NFR-005:** Audit Logging  
The plugin shall provide optional local logging of prompts and responses for user review, with privacy considerations.

### 3.3 Reliability
**NFR-006:** Availability  
AI features shall gracefully degrade when Ollama backend is unavailable (show friendly error, disable features).

**NFR-007:** Error Handling  
Network failures, malformed responses, and timeouts shall be handled gracefully with user-friendly messages.

### 3.4 Usability
**NFR-008:** Learnability  
New users shall be able to perform basic AI operations with minimal training.

**NFR-009:** Accessibility  
The AI sidebar shall meet WCAG 2.1 AA accessibility standards.

## 4. System Architecture

### 4.1 High-Level Architecture
```
┌─────────────────────┐    ┌─────────────────┐
│ ONLYOFFICE Editor   │    │   Ollama Backend│
│   (Client-side)     │◄──►│   (AI Engine)   │
│                     │    │                 │
│  • Editor UI        │    │  • LLM Models   │
│  • AI Sidebar Plugin│    │  • Formula Gen  │
│  • Plugin JavaScript│    │  • Analysis     │
│  • Local Settings   │    │                 │
└─────────────────────┘    └─────────────────┘
        │                           ▲
        └───── Browser HTTP ────────┘
              (CORS configured)
```

### 4.2 Modular Architecture & Activation/Deactivation

**Design Principle:** The AI function is implemented as a **modular ONLYOFFICE plugin** that can be installed or uninstalled without impacting core editor functionality. Each component is isolated with clean API boundaries.

**Activation Flow:**
1. User installs plugin via ONLYOFFICE Plugin Marketplace or manual installation
2. Plugin registers with ONLYOFFICE editor via `window.Asc.plugin.init()`
3. AI sidebar button appears in editor toolbar
4. Configuration loaded from plugin settings (localStorage or plugin config)

**Deactivation Flow:**
1. User uninstalls or disables plugin
2. Plugin cleanup removes all UI elements
3. No residual impact on spreadsheets or editor performance
4. User settings preserved for future reinstallation

**Component Isolation:**
- **AI Sidebar UI**: Only loads when plugin active (conditional rendering)
- **Prompt Engine**: Can be disabled via user settings
- **Ollama Client**: Falls back to local formula library if AI service unavailable
- **Data Sanitizer**: Configurable privacy levels (full, anonymized, metadata-only)

**Integration Points:** The plugin uses ONLYOFFICE's public Document Editor API:
- `docEditor.getSelectedRange()` (read-only)
- `docEditor.insertFormula(cell, formula)`
- `docEditor.insertChart(chartConfig)`
- `docEditor.setCellValues(range, values)`

### 4.3 Component Diagram
1. **Plugin UI Component** (`plugin.js`, `index.html`, `styles.css`)
   - HTML/CSS/JavaScript interface embedded in ONLYOFFICE editor
   - Toolbar button and sidebar interface
   - Prompt input with autocomplete
   - Response display with action buttons
   - History panel

2. **Plugin Logic Component** (`scripts/helpers/`)
   - Prompt processing and formatting
   - Data sanitization and privacy filtering
   - Ollama API client (HTTP requests)
   - Response interpretation and spreadsheet action mapping

3. **Ollama Backend** (external)
   - Local or remote Ollama instance
   - LLM model (e.g., llama3, mistral, codellama)
   - Formula generation and data analysis capabilities

### 4.4 Data Flow
1. User enters prompt in sidebar
2. Plugin collects context (selected range, sheet metadata) from editor via ONLYOFFICE API
3. Plugin sanitizes data based on user privacy settings
4. Plugin sends formatted prompt directly to Ollama backend via HTTP (CORS permitting)
5. Ollama returns AI response
6. Plugin interprets response into spreadsheet actions (formula insertion, chart creation, etc.)
7. Plugin applies changes to spreadsheet via ONLYOFFICE Document Editor API

## 5. Module Definitions

### 5.1 Module: Plugin Core (`plugin.js`)
**Purpose:** Main plugin initialization and ONLYOFFICE API integration  
**Files:**
- `plugin.js` - Main plugin file, registers toolbar button and sidebar
- `config.json` - Plugin manifest (name, version, GUID, dependencies)

**Methods:**
- `init()` - Plugin initialization, adds toolbar button
- `createSidebar()` - Creates and manages AI sidebar UI
- `onClick()` - Handles toolbar button click to show/hide sidebar

### 5.2 Module: AI Sidebar UI (`index.html`, `styles.css`)
**Purpose:** User interface for AI interactions  
**Files:**
- `index.html` - Sidebar HTML structure
- `styles.css` - Styling for sidebar components
- `images/` - Icons and graphics

**Components:**
- Prompt input field with auto-complete suggestions
- Response display area with syntax highlighting
- History panel for session prompts/responses
- Settings button for configuration

### 5.3 Module: Prompt Processor (`scripts/helpers/prompt.js`)
**Purpose:** Process and format prompts for AI  
**Files:**
- `scripts/helpers/prompt.js` - Main prompt handler
- `scripts/helpers/context.js` - Extract spreadsheet context
- `scripts/helpers/interpreter.js` - Convert AI responses to actions

**Methods:**
- `processPrompt(prompt, context)` → `formattedPrompt`
- `extractContext(selection)` → `SpreadsheetContext`
- `interpretResponse(aiResponse)` → `SpreadsheetAction[]`

### 5.4 Module: Ollama Client (`scripts/helpers/ollama.js`)
**Purpose:** Communicate with Ollama backend  
**Files:**
- `scripts/helpers/ollama.js` - HTTP client for Ollama API
- `scripts/helpers/prompt-formatter.js` - Format prompts for LLM

**Methods:**
- `sendPrompt(formattedPrompt)` → `Promise<rawResponse>`
- `checkHealth()` → `Promise<boolean>`
- `getAvailableModels()` → `Promise<string[]>`

### 5.5 Module: Privacy & Settings (`scripts/helpers/privacy.js`)
**Purpose:** Ensure data privacy and manage user settings  
**Files:**
- `scripts/helpers/privacy.js` - Data sanitization and privacy filtering
- `scripts/helpers/settings.js` - Manage plugin settings (localStorage)

**Methods:**
- `sanitizeData(spreadsheetData, privacyLevel)` → `safeData`
- `getSetting(key)` → `value`
- `setSetting(key, value)` → `void`
- `hasConsent()` → `boolean`
- `recordInteraction(promptHash, responseHash)` → `void`

## 6. API Specifications

### 6.1 Ollama API Integration
**Endpoint:** Configurable (default: `http://localhost:11434/api/generate`)  
**Method:** POST  
**Request Format:**
```json
{
  "model": "llama3", // or other configured model
  "prompt": "Generate Excel formula for: sum column A. Data sample: [1, 2, 3, 4, 5]",
  "context": {
    "data_sample": [1, 2, 3, 4, 5],
    "data_type": "numeric",
    "locale": "en-US",
    "privacy_level": "anonymized"
  },
  "stream": false,
  "options": {
    "temperature": 0.1,
    "num_predict": 200
  }
}
```
**Response Format:**
```json
{
  "model": "llama3",
  "created_at": "2024-01-01T00:00:00.000Z",
  "response": "The formula is =SUM(A1:A10)",
  "done": true
}
```

### 6.2 ONLYOFFICE Editor API Integration
The plugin shall use ONLYOFFICE Document Editor's JavaScript API:
- `docEditor.insertFormula(cell, formula)`
- `docEditor.insertChart(chartConfig)`
- `docEditor.setCellValues(range, values)`
- `docEditor.getSelectedRange()`

## 7. Data Models

### 7.1 SpreadsheetContext Object
```javascript
// JavaScript object representing spreadsheet context
const SpreadsheetContext = {
  sheetName: "Sheet1",
  selectedRange: "A1:B10",
  headers: ["Column A", "Column B"], // Array of column headers
  dataSample: [[1, 2], [3, 4], [5, 6]], // First 10 rows (sanitized)
  dataTypes: ["numeric", "numeric"], // Column types
  locale: "en-US",
  privacyLevel: "anonymized" // full, anonymized, metadata-only
};
```

### 7.2 AiResponse Object
```javascript
// JavaScript object representing AI response
const AiResponse = {
  rawText: "The formula is =SUM(A1:A10)",
  confidence: 0.95,
  actions: [ // Array of SpreadsheetAction objects
    {
      type: "insertFormula",
      target: "B1",
      formula: "=SUM(A1:A10)"
    }
  ],
  explanation: "The sum of values in cells A1 through A10",
  suggestedFollowUps: ["Calculate average", "Create chart"]
};
```

### 7.3 SpreadsheetAction Object
```javascript
// JavaScript object representing a spreadsheet action
const SpreadsheetAction = {
  type: "insertFormula", // 'insertFormula', 'createChart', 'fillRange', 'applyFormat'
  target: "B1", // Cell reference or range
  parameters: {
    formula: "=SUM(A1:A10)"
  },
  preview: "=SUM(A1:A10) → 15" // Visual preview for user confirmation
};
```

## 8. UI/UX Requirements

### 8.1 Sidebar Design
- Collapsible panel (default: 320px width)
- Three sections: Prompt input, Response area, History
- Visual indicators for processing state
- Action buttons to apply suggestions

### 8.2 Prompt Input Features
- Auto-complete for common operations
- Example prompts for new users
- Formatting hints (markdown support)
- Attachment of selected ranges to prompt

### 8.3 Response Display
- Formula suggestions with syntax highlighting
- Chart previews before insertion
- Step-by-step explanations
- Confidence indicators
- Option to modify before applying

### 8.4 Error States
- Network error: Retry button
- AI service unavailable: Fallback to offline help
- Unclear prompt: Request clarification
- Privacy restrictions: Explain what data can be sent

## 9. Security Considerations

### 9.1 Data Privacy Levels
Three privacy levels configurable per user:
1. **Full**: Send complete spreadsheet data (maximum AI accuracy)
2. **Anonymized**: Send data with personally identifiable information removed (default)
3. **Metadata Only**: Send only column headers and data types (maximum privacy)

### 9.2 User Consent
- First-time users must consent to data privacy policy before sending data
- Consent can be revoked at any time via plugin settings
- Clear visual indication of what data is being sent with each prompt

### 9.3 Authentication & Authorization
- Ollama backend requires API key or IP whitelisting (user-configurable)
- Plugin supports API key storage in localStorage (encrypted where possible)
- CORS must be configured on Ollama server to accept requests from ONLYOFFICE editor domain
- Rate limiting implemented client-side to prevent excessive requests

### 9.4 Audit Trail
- Optional local logging of prompts and responses (hashed for privacy)
- Logs stored in browser's localStorage with configurable retention
- Users can export/clear their own interaction history
- No server-side logging unless configured by user

## 10. Testing Strategy

### 10.1 Unit Tests (JavaScript)
- Prompt processor: Test context extraction and response interpretation
- Privacy module: Test data sanitization across privacy levels
- Ollama client: Test API communication and error handling
- Settings manager: Test localStorage operations

### 10.2 Integration Tests
- Full flow: Prompt → Ollama → Response → Spreadsheet action
- Error scenarios: Network failures, malformed responses, CORS issues
- Performance: Response time under load, editor UI responsiveness

### 10.3 User Acceptance Tests
- Formula generation accuracy (>90% correct)
- Chart creation from natural language descriptions
- Data analysis accuracy compared to manual calculations
- User satisfaction with interface and ease of use

### 10.4 Security Tests
- Data leakage prevention across privacy levels
- API key storage security (localStorage)
- CORS configuration validation
- Prompt injection prevention

## 11. Deployment and Activation

### 11.1 Installation
1. Package plugin as `.plugin` archive using `packer/pack.py`
2. Install via ONLYOFFICE Plugin Marketplace (automatic)
3. Or manually install by placing plugin folder in `sdkjs-plugins/content/spreadsheet-ai/`
4. Plugin automatically appears in editor after refresh

### 11.2 Configuration
1. User clicks plugin settings button to configure Ollama endpoint URL
2. Set privacy level (default: anonymized)
3. Enter API key if required by Ollama instance
4. Test connection to Ollama backend

### 11.3 Activation/Deactivation
- Activation: Plugin appears in ONLYOFFICE editor toolbar after installation
- Deactivation: Remove plugin via Plugin Marketplace or delete folder
- User settings preserved in browser localStorage

### 11.4 Update Procedure
1. Package updated plugin as new `.plugin` archive
2. Upload to Plugin Marketplace for distribution
3. Users receive update notification in editor
4. Manual update: replace plugin folder and refresh editor

## 12. Future Enhancements (Roadmap)

### Phase 2
- Integration with document and presentation editors
- Custom AI model training on organizational data
- Voice interface for prompts
- Batch processing of multiple spreadsheets

### Phase 3
- Real-time collaborative AI (multiple users querying same spreadsheet)
- Advanced predictive analytics (time series forecasting)
- Integration with external data sources (APIs, databases)
- Automated report generation

## 13. Glossary
- **ONLYOFFICE Plugin**: A JavaScript extension that runs inside ONLYOFFICE Document Editor
- **LLM**: Large Language Model (e.g., Llama, Mistral, CodeLlama)
- **Prompt**: Natural language instruction to AI
- **Context**: Spreadsheet metadata and data sent with prompt
- **Sanitization**: Process of removing sensitive data before sending to AI
- **Ollama**: Local LLM server that runs AI models locally
- **CORS**: Cross-Origin Resource Sharing, security feature for web requests
- **Plugin Marketplace**: Official ONLYOFFICE repository for distributing plugins

## 14. References
- ONLYOFFICE Document Editor API: https://api.onlyoffice.com/editor/
- Ollama API Documentation: https://github.com/ollama/ollama/blob/main/docs/api.md
- ONLYOFFICE Plugin Development Guide: https://github.com/ONLYOFFICE/onlyoffice.github.io
- GDPR Compliance Guidelines: https://gdpr-info.eu/
- **Plugin Documentation** (this repository):
  - [RepoAnalysis.md](./RepoAnalysis.md) — Technical architecture of ONLYOFFICE Plugin Marketplace
  - [HowthisWorks.md](./HowthisWorks.md) — Beginner-friendly overview of plugin development
  - [HowthisWorks.md#6-spreadsheet-plugins--a-closer-look](./HowthisWorks.md#6-spreadsheet-plugins--a-closer-look) — Detailed spreadsheet plugin functionality

## Appendix A: Existing Implementation Example

The following is an existing technical implementation example of an AI prompt function for ONLYOFFICE spreadsheets. This example demonstrates a simple `aiprompt` custom function that can be used as a starting point for the more comprehensive plugin described in this FRD. Note: This example shows direct Ollama API integration from client-side JavaScript, which is the pattern used by ONLYOFFICE plugins.

```javascript
/**
 * Calls a local Ollama model to process a prompt based on target cell data.
 * Usage in OnlyOffice: =aiprompt(A1, "Your prompt here")
 * @param {string} cellContent - The data from the target cell.
 * @param {string} promptText - The instruction for the AI.
 * @returns {Promise<string>} The AI's generated response.
 */
async function aiprompt(cellContent, promptText) {
  // Configuration: Update to match your infrastructure
  const ollamaEndpoint = "http://localhost:11434/api/generate";
  const modelName = "llama3"; // e.g., llama3, mistral, phi3

  // Construct the payload
  const fullPrompt = `${promptText}\n\nContext/Data: ${cellContent}`;

  try {
    const response = await fetch(ollamaEndpoint, {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        model: modelName,
        prompt: fullPrompt,
        stream: false // Disables streaming to return a single, complete response string
      })
    });

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    const data = await response.json();
    return data.response.trim();

  } catch (error) {
    return `[AI Error]: ${error.message}`;
  }
}
```

### Execution Flow
1. **Context Merging:** The function concatenates the user's explicit instruction (promptText) with the raw data from the spreadsheet (cellContent).
2. **Network Request:** A POST request is initiated to the Ollama REST API (/api/generate).
3. **Payload Construction:** The JSON body specifies the target model, the merged prompt, and disables streaming (stream: false) so the function can await a single final string to populate the cell.
4. **Error Handling:** Network failures or non-200 HTTP responses are caught and returned as a formatted error string directly in the cell, preventing silent spreadsheet failures.
5. **Data Extraction:** The JSON response is parsed, and the response property is trimmed of excess whitespace and returned.

### Critical Prerequisite: CORS Configuration
Because OnlyOffice executes JavaScript within the user's browser (client-side), requests made to a different port or domain (the Ollama server) will be blocked by Cross-Origin Resource Sharing (CORS) policies.
To execute this function successfully, the Ollama host must be configured to accept origins from the Nextcloud domain.

**Linux (Systemd) Configuration:**
1. Open the service override file: `sudo systemctl edit ollama.service`
2. Add the OLLAMA_ORIGINS environment variable pointing to your Nextcloud URL:
   ```
   [Service]
   Environment="OLLAMA_ORIGINS=https://your-nextcloud-domain.com"
   ```
3. Restart the service:
   ```
   sudo systemctl daemon-reload
   sudo systemctl restart ollama
   ```

### Deployment in OnlyOffice
To expose aiprompt as a native spreadsheet formula (=aiprompt(...)), this JavaScript must be packaged as an **OnlyOffice Plugin**.

- **Plugin API:** Use `window.Asc.plugin.executeMethod("AddCustomFunction", [ ... ])` within your plugin's init lifecycle to register the function name and parameters with the OnlyOffice calculation engine.
- **Alternative (Macros):** If deployed as a standard OnlyOffice Macro, the function cannot be used as an active cell formula. Instead, the macro must iterate over a selected range of cells, invoke the fetch request, and programmatically write the results to adjacent columns using `oWorksheet.GetRange().SetValue()`.

### Usage Examples
**Example 1: Data Extraction**
- **A1:** France
- **Formula in B1:** `=aiprompt(A1, "What is the capital of this country? Return only the city name.")`
- **Result:** Paris

**Example 2: Sentiment/Spam Analysis**
- **A1:** CONGRATULATIONS! You have won a free iPhone. Click here to claim your prize.
- **Formula in B1:** `=aiprompt(A1, "Check if this is spam. If it is spam, reply 'SPAM'. If not, reply 'SAFE'.")`
- **Result:** SPAM