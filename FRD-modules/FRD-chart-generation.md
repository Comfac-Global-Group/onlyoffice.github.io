# Chart Generation Module FRD

**Module:** Chart Generation  
**Parent FRD:** [AI-prompt-function-for-spreadsheet-plugin-FRD.md](../AI-prompt-function-for-spreadsheet-plugin-FRD.md)  
**Status:** Draft  
**Version:** 1.0

## Overview
This module handles chart creation from natural language descriptions and chart recommendations based on selected data for the AI Spreadsheet Assistant plugin.

## Functional Requirements

### CGM-001: Chart from Description
Users can describe a desired chart and the AI shall insert an appropriate chart object.

**Examples:**
- "show sales by month as a bar chart" → Creates bar chart with months on X-axis, sales on Y-axis
- "create a pie chart of market share" → Creates pie chart with data labels
- "line chart showing revenue trend over time" → Creates line chart with time series

### CGM-002: Chart Recommendation
The AI shall recommend optimal chart types for selected data ranges.

**Examples:**
- Selected range with categories and values → "Bar chart recommended"
- Selected time series data → "Line chart recommended"
- Selected proportional data → "Pie chart recommended"

### CGM-003: Chart Customization
Users can request chart customizations (titles, colors, labels) via natural language.

**Examples:**
- "make the bars blue" → Updates chart bar color
- "add a title 'Sales Performance'" → Sets chart title
- "show data labels" → Enables data labels

### CGM-004: Chart Data Validation
Validate that selected data is appropriate for chart type and suggest corrections.

**Examples:**
- Pie chart with negative values → "Pie charts require positive values. Consider using absolute values or a different chart type."

## Technical Specifications

### Input
- Natural language description (string)
- Selected cell range with data
- Optional chart type preference

### Output
- Chart configuration object (compatible with ONLYOFFICE API)
- Chart preview image (optional)
- Explanation of chart choice

### Integration Points
- **ONLYOFFICE API:** `docEditor.insertChart(chartConfig)`, `docEditor.getSelectedRange()`
- **Ollama API:** `/api/generate` with chart generation templates
- **Plugin UI:** Chart preview and customization options

### Data Flow
1. User selects data range and types "create a bar chart of this data"
2. Module extracts data and column headers
3. Module formats prompt: "Create chart configuration for: bar chart of this data. Data: [[...]] Headers: [...]"
4. Send to Ollama with chart generation template
5. Parse response, generate ONLYOFFICE chart configuration object
6. Display chart preview, allow customization
7. Insert chart when user confirms

### Chart Configuration Object
```javascript
{
  type: "bar", // bar, column, line, pie, scatter, etc.
  dataRange: "A1:B10",
  title: "Sales by Month",
  series: [
    { name: "Sales", values: "B2:B10" }
  ],
  categories: "A2:A10",
  options: {
    showLegend: true,
    dataLabels: false,
    colors: ["#4A90E2", "#50E3C2", "#F5A623"]
  }
}
```

### Error Handling
- If data format incompatible with chart type, suggest alternative chart types
- If insufficient data selected, prompt user to select appropriate range
- If Ollama unavailable, use rule-based chart selection (based on data characteristics)

## Implementation Files
- `scripts/helpers/chart-generator.js` - Main chart generation logic
- `scripts/helpers/chart-recommender.js` - Chart recommendation engine
- `scripts/helpers/chart-customizer.js` - Chart customization
- `scripts/data/chart-templates.json` - Predefined chart templates

## Testing Criteria
- **Accuracy:** >85% appropriate chart type selection
- **Performance:** <3 seconds for chart generation
- **ONLYOFFICE Compatibility:** Generated charts render correctly in editor
- **User Testing:** Users can create charts with minimal manual adjustments

## Dependencies
- ONLYOFFICE Document Editor API (chart insertion)
- Ollama backend with data visualization understanding
- Data analysis module for data characteristics

## Related Modules
- [Formula Generation Module](./FRD-formula-generation.md)
- [Data Analysis Module](./FRD-data-analysis.md)
- [Data Transformation Module](./FRD-data-transformation.md)