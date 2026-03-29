# Formula Generation Module FRD

**Module:** Formula Generation  
**Parent FRD:** [AI-prompt-function-for-spreadsheet-plugin-FRD.md](../AI-prompt-function-for-spreadsheet-plugin-FRD.md)  
**Status:** Draft  
**Version:** 1.0

## Overview
This module handles natural language to spreadsheet formula conversion, formula explanation, and formula optimization for the AI Spreadsheet Assistant plugin.

## Functional Requirements

### FGM-001: Natural Language to Formula Conversion
Given a natural language description of a calculation, the module shall generate appropriate spreadsheet formulas in Excel/Google Sheets syntax.

**Examples:**
- "sum column A" → `=SUM(A:A)`
- "average of cells B1 to B10" → `=AVERAGE(B1:B10)`
- "count unique values in column C" → `=COUNTUNIQUE(C:C)`

### FGM-002: Formula Explanation
Users can select an existing formula in the spreadsheet and ask the AI to explain it in plain language.

**Examples:**
- `=VLOOKUP(A1, Sheet2!A:B, 2, FALSE)` → "Looks up the value in cell A1 within the range Sheet2!A:B, returns the corresponding value from the second column, with exact match."

### FGM-003: Formula Optimization
The AI shall suggest optimizations for complex formulas (e.g., replace nested IFs with SWITCH, simplify array formulas).

**Examples:**
- `=IF(A1="Yes", "Approved", IF(A1="No", "Denied", IF(A1="Pending", "Wait", "")))` → `=SWITCH(A1, "Yes", "Approved", "No", "Denied", "Pending", "Wait", "")`

### FGM-004: Formula Debugging
Identify errors in formulas and suggest fixes.

**Examples:**
- `=SUM(A1:A10` (missing parenthesis) → "Missing closing parenthesis. Should be `=SUM(A1:A10)`"

## Technical Specifications

### Input
- Natural language prompt (string)
- Optional cell range context (selected cells)
- Optional formula to explain/optimize (string)

### Output
- Generated formula (string)
- Explanation text (string)
- Confidence score (0-1)
- Alternative suggestions (array)

### Integration Points
- **ONLYOFFICE API:** `docEditor.getSelectedRange()`, `docEditor.insertFormula()`
- **Ollama API:** `/api/generate` with specialized prompt templates
- **Plugin UI:** Formula suggestion display with apply button

### Data Flow
1. User selects cell range and types "sum these values"
2. Module extracts selected range values via ONLYOFFICE API
3. Module formats prompt: "Generate Excel formula for: sum these values. Data: [1, 2, 3, 4, 5]"
4. Send to Ollama with formula generation template
5. Parse response, extract formula
6. Display formula with explanation and apply button

### Error Handling
- If AI response cannot be parsed as valid formula, show error and fallback to formula library
- If no data selected, prompt user to select range
- If Ollama unavailable, use local formula library (predefined mappings)

## Implementation Files
- `scripts/helpers/formula-generator.js` - Main formula generation logic
- `scripts/helpers/formula-explain.js` - Formula explanation
- `scripts/helpers/formula-optimize.js` - Formula optimization
- `scripts/data/formula-library.json` - Predefined formula mappings

## Testing Criteria
- **Accuracy:** >90% correct formula generation for common operations
- **Performance:** <2 seconds response time for formula generation
- **Coverage:** Support for top 50 most used Excel functions
- **User Testing:** Users can successfully generate formulas without manual editing

## Dependencies
- ONLYOFFICE Document Editor API
- Ollama backend with formula-aware model (or general LLM)
- Formula syntax validation library

## Related Modules
- [Chart Generation Module](./FRD-chart-generation.md)
- [Data Analysis Module](./FRD-data-analysis.md)
- [Data Transformation Module](./FRD-data-transformation.md)