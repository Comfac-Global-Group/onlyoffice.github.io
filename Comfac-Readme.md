# Comfac-Global-Group ONLYOFFICE Plugin Development - Internal Notes
**Date:** March 30, 2026  
**AI Tool:** DeepSeek (deepseek/deepseek-reasoner) used for analysis, documentation generation, and planning

---

## **IMPORTANT: INTERNAL USE ONLY**
This document is for Comfac-Global-Group internal team use only. It contains analysis, planning notes, and implementation strategies for our ONLYOFFICE plugin development. **This file should NEVER be pushed to the upstream ONLYOFFICE repository** or included in any pull requests to the official repository.

---

## **TABLE OF CONTENTS**
1. [Project Overview](#1-project-overview)
2. [Repository Structure & Branch Strategy](#2-repository-structure--branch-strategy)
3. [Plugin Analysis: Current State](#3-plugin-analysis-current-state)
4. [FRD Review & Gap Analysis](#4-frd-review--gap-analysis)
5. [DeepSeek Attribution & Usage](#5-deepseek-attribution--usage)
6. [Implementation Priorities](#6-implementation-priorities)
7. [Testing Strategy](#7-testing-strategy)
8. [Questions & Decisions Needed](#8-questions--decisions-needed)

---

## **1. PROJECT OVERVIEW**

### **Goal**
Develop an AI Spreadsheet Assistant plugin for the ONLYOFFICE Plugin Marketplace that provides natural language interaction with spreadsheets, while maintaining:
- A fork that syncs with upstream ONLYOFFICE updates
- Internal team documentation separate from upstream contributions
- Plugin development in feature branches for clean PRs to ONLYOFFICE
- All documentation ready for review before testing and PR submission

### **Key Requirements**
1. **Fork Strategy**: `master` stays synced with upstream, `internal-docs` contains internal documentation
2. **Internal Documentation**: Never merged upstream (`RepoAnalysis.md`, `HowthisWorks.md`, `AI-prompt-function-for-spreadsheet-plugin-FRD.md`, `FRD-modules/`)
3. **Plugin Development**: Happens in `feature/` branches containing only plugin code
4. **Clean PRs**: Submit only plugin code from `feature/` branches to upstream
5. **Organization**: "Everything has its place and ordered, and organization allows me to prioritize problems and needs"

---

## **2. REPOSITORY STRUCTURE & BRANCH STRATEGY**

### **Current Branch Status**
| Branch | Status | Purpose |
|--------|--------|---------|
| `master` | Synced with upstream ONLYOFFICE | Base for upstream sync |
| `internal-docs` | **1 commit ahead** of `origin/internal-docs` | Contains all internal documentation |
| `feature/spreadsheet-ai` | **Not yet pushed** to origin | Plugin skeleton (copied from AI plugin) |

### **Branch Contents**

#### **`internal-docs` Branch**
- `RepoAnalysis.md` - Comprehensive technical breakdown of plugin marketplace architecture
- `HowthisWorks.md` - Beginner-friendly plugin development guide
- `AI-prompt-function-for-spreadsheet-plugin-FRD.md` - Main requirements document for AI Spreadsheet Assistant plugin
- `FRD-modules/` - Directory containing modular FRDs:
  - `FRD-formula-generation.md` - Formula generation module specifications
  - `FRD-chart-generation.md` - Chart generation module specifications
  - `FRD-data-analysis.md` - Data analysis module specifications
  - `FRD-data-transformation.md` - Data transformation module specifications
- `.gitattributes` - Marks internal docs as `-export-ignore`

#### **`feature/spreadsheet-ai` Branch**
- Plugin skeleton copied from existing AI plugin (713 files, 9.3MB)
- Updated `config.json`: GUID changed, name="AI Spreadsheet Assistant", `EditorsSupport: ["cell"]`
- 24 spreadsheet-specific helper files in `.dev/helpers/cell/`
- Comprehensive AI engine with 18+ LLM provider integrations
- **Note:** Contains many word/presentation files not needed for spreadsheet-only plugin

---

## **3. PLUGIN ANALYSIS: CURRENT STATE**

### **Existing Spreadsheet Helper Functions (24 total)**

| Category | Helper Functions | Description | FRD Module Alignment |
|----------|------------------|-------------|----------------------|
| **Formula Generation** | `explain-formula.js`, `fix-formula.js` | Formula explanation and error fixing | Formula Generation Module |
| **Chart Generation** | `add-chart.js` | Creates charts with 25+ chart types | Chart Generation Module |
| **Data Analysis** | `summarize-data.js`, `highlight-anomalies.js`, `highlight-duplicates.js`, `insert-pivot-table.js`, `add-above-average.js`, `add-cell-value-condition.js`, `add-color-scale.js`, `add-conditional-formatting.js`, `add-data-bars.js`, `add-icon-set.js`, `add-top10-condition.js`, `add-unique-values.js`, `clear-conditional-formatting.js` | Comprehensive data analysis and visualization | Data Analysis Module |
| **Data Transformation** | `fill-missing-data.js`, `format-table.js`, `set-auto-filter.js`, `set-multi-sort.js`, `set-sort.js`, `text-style.js` | Data cleaning, formatting, sorting | Data Transformation Module |
| **General Utility** | `write-macro.js`, `add-image.js` | General spreadsheet operations | Cross-module utility |

### **Plugin Skeleton Details**
- **Size:** 713 files, 9.3MB (full AI plugin copy)
- **Non-spreadsheet components:** 10 word helpers, 10 slide helpers, many UI files for word/presentation features
- **AI Engine:** Supports 18+ LLM providers including DeepSeek, OpenAI, Anthropic, Google Gemini, etc.
- **Configuration:** `config.json` properly configured for spreadsheet-only support

---

## **4. FRD REVIEW & GAP ANALYSIS**

### **FRD Modules vs. Existing Implementation**

| FRD Module | Coverage Status | Existing Helpers | Missing from FRD |
|------------|-----------------|------------------|------------------|
| **Formula Generation** | **PARTIAL** | Formula explanation, formula fixing | Natural language → formula conversion, formula optimization |
| **Chart Generation** | **GOOD** | Chart creation with 25+ chart types | Chart recommendation, customization via natural language |
| **Data Analysis** | **EXCELLENT** | 13 helpers covering summaries, anomalies, duplicates, pivots, conditional formatting | Predictive analysis, insight generation |
| **Data Transformation** | **GOOD** | Missing data filling, table formatting, sorting, filtering | Data enrichment, restructuring, formula-based transformation |

### **Key Gaps Identified (Priority Order)**
1. **Natural Language → Formula Conversion** (Highest priority - core FRD requirement)
2. **Formula Optimization & Debugging**
3. **Predictive Analysis & Insights**
4. **Chart Customization via Natural Language**
5. **Data Enrichment & Restructuring**

---

## **5. DEEPSEEK ATTRIBUTION & USAGE**

### **Current Integration**
DeepSeek is already integrated as an AI provider in the plugin skeleton:
- File: `sdkjs-plugins/content/spreadsheet-ai/scripts/engine/providers/internal/deepseek.js`
- Included in pre-installed example configurations
- Supports both `deepseek-chat` and `deepseek-reasoner` models

### **Attribution Requirements**
1. **This Document:** Credits DeepSeek (deepseek/deepseek-reasoner) for analysis, planning, and documentation generation
2. **Plugin Documentation:** Should credit DeepSeek as a supported AI provider (already in code)
3. **Internal Team Awareness:** Team should know DeepSeek AI was used for development planning

### **Usage in This Project**
- **Analysis:** DeepSeek used to analyze repository structure, plugin architecture, and existing code
- **Planning:** Used to develop branch strategy, implementation priorities, and gap analysis
- **Documentation:** Assisted in creating comprehensive technical documentation

---

## **6. IMPLEMENTATION PRIORITIES**

### **Immediate Actions (Before PR)**
1. **Organize Plugin Skeleton** - Archive non-spreadsheet files without deletion
2. **Implement Core FRD Gaps** - Starting with natural language → formula conversion
3. **Test in ONLYOFFICE** - Follow testing strategy below
4. **Prepare Clean PR** - Ensure feature branch contains only plugin code

### **Organization Options**
**Option A: Minimal Approach** (Recommended)
- Create `archive/` directory for non-spreadsheet files
- Move word/slide helpers to `archive/`
- Keep everything else in place for initial testing

**Option B: Structured Approach**
- Create `spreadsheet/` subdirectory for spreadsheet-specific assets
- Reorganize helpers by FRD module categories
- Update import paths accordingly

**Option C: Keep As-Is**
- Leave everything in place for initial testing
- Organize later based on testing feedback

**Recommended:** **Option A (Minimal)** - Quickest path to testing while keeping files organized.

---

## **7. TESTING STRATEGY**

### **Testing Sequence**
1. **Desktop Testing First**
   - Package as `.plugin` archive
   - Test in ONLYOFFICE Desktop Editors with debug mode (`--ascdesktop-support-debug-info`)
   - Verify all 24 spreadsheet helpers work

2. **Web Testing**
   - Use plugin-dev extension from `store/plugin-dev/extension/`
   - Configure `inject.js` with GitHub path
   - Test in ONLYOFFICE Document Server

3. **Plugin Manager Testing**
   - Verify plugin appears correctly in ONLYOFFICE Plugin Manager
   - Check store configuration in `config.json`

4. **Functionality Testing**
   - Test each FRD module functionality
   - Verify natural language interactions
   - Test AI provider integrations

### **Testing Checklist**
- [ ] Plugin installs without errors
- [ ] Sidebar appears in spreadsheet editor
- [ ] All 24 spreadsheet helpers function
- [ ] AI integration works (test with DeepSeek)
- [ ] Natural language prompts produce correct results
- [ ] No word/presentation features appear in spreadsheet editor
- [ ] Plugin uninstalls cleanly

---

## **8. QUESTIONS & DECISIONS NEEDED**

### **For Team Discussion**

1. **Organization Preference**
   - Which approach should we use for organizing the plugin skeleton? (A, B, or C above)

2. **Testing Priority**
   - Should we focus on getting documentation reviewed first?
   - Or proceed directly to organizing plugin files?
   - Or start testing basic functionality immediately?

3. **Branch Management**
   - Keep both branches separate (`internal-docs` and `feature/spreadsheet-ai`)?
   - Merge documentation into feature branch later?
   - Create a new clean branch for upstream PR?

4. **Timeline Expectations**
   - When should initial review of pushed branches happen?
   - What's the expected timeline for testing phase?
   - Target date for first upstream PR submission?

5. **Team Resource Allocation**
   - Who will review the documentation?
   - Who will conduct testing?
   - Who will implement missing FRD features?

### **Technical Decisions**

1. **Natural Language Processing**
   - Use existing AI engine with prompt templates?
   - Implement specialized NLP for spreadsheet commands?
   - Combination approach?

2. **Error Handling Strategy**
   - How should failed AI responses be handled?
   - Fallback to local formula library?
   - User feedback mechanisms?

3. **Privacy & Data Handling**
   - What data privacy level defaults?
   - How to handle sensitive spreadsheet data?
   - User consent mechanisms?

---

## **NEXT STEPS**

### **Immediate (Today)**
1. Push both branches to Comfac's fork
2. Review this document and provide feedback
3. Decide on organization approach

### **Short-term (This Week)**
1. Organize plugin skeleton per chosen approach
2. Begin testing in ONLYOFFICE Desktop Editors
3. Start implementing highest priority FRD gaps

### **Medium-term (Next 2 Weeks)**
1. Complete testing and bug fixes
2. Implement all core FRD requirements
3. Prepare clean PR for upstream submission

### **Long-term (Ongoing)**
1. Maintain fork sync with upstream
2. Develop additional plugin features
3. Expand to other document types (word, presentation)

---

## **CONTACT & RESPONSIBILITIES**

**Project Lead:** [Name TBD]  
**Technical Lead:** [Name TBD]  
**Documentation:** [Name TBD]  
**Testing:** [Name TBD]  
**Development:** [Name TBD]

**Last Updated:** March 30, 2026  
**Version:** 1.0  
**Status:** Draft - For Review

---

*This document will be updated as decisions are made and progress occurs.*