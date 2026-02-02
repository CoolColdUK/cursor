---
name: PebblePlot Graph System
overview: Create a JSON-based graph definition system called "pebbleplot" similar to Plotly's reference, with initial support for number line graphs. Includes a specification page in the web package (staging only, excluded from search), a parser component, and integration with MarkdownContentRenderer.
todos:
  - id: create-pebbleplot-schema
    content: Create Zod schema for pebbleplot JSON specification in pebbleplotSchema.ts with number line type support
    status: completed
  - id: create-json-parser
    content: Create parsePebblePlotJson.ts utility to parse JSON with comment support
    status: completed
  - id: create-number-line-component
    content: Create NumberLineGraph.tsx component to render number line with open/closed markers
    status: completed
  - id: create-pebbleplot-renderer
    content: Create main PebblePlotRenderer.tsx component that parses, validates, and routes to graph type components
    status: completed
  - id: integrate-markdown-renderer
    content: Update MarkdownContentRenderer.tsx to handle pebbleplot code blocks
    status: completed
  - id: create-reference-page
    content: Create pebbleplot-reference.tsx page in web package with staging-only access and SEO exclusion
    status: completed
  - id: update-robots-txt
    content: Update robots.txt.tsx to disallow /pebbleplot-reference page
    status: completed
isProject: false
---

# PebblePlot Graph System Implementation Plan

## Overview

Create a JSON-based graph definition system called "pebbleplot" that allows defining graphs via JSON specification, similar to Plotly's reference. The system will start with number line graph support and be extensible for future graph types.

## Architecture

### Components Structure

```
packages/app/src/atoms/
  └── PebblePlotRenderer/
      ├── PebblePlotRenderer.tsx          # Main renderer component
      ├── utils/
      │   ├── pebbleplotSchema.ts         # Zod schema for validation
      │   └── parsePebblePlotJson.ts       # JSON parser (with comment support)
      └── graphTypes/
          └── NumberLine/
              ├── NumberLineGraph.tsx     # Number line graph component
              └── types.ts                # Number line specific types
```

### Web Package Structure

```
packages/web/
  └── pages/
      └── pebbleplot-reference.tsx        # Specification page (staging only)
```

## Implementation Details

### 1. PebblePlot JSON Schema (`pebbleplotSchema.ts`)

Create a Zod schema that defines the pebbleplot specification structure:

```typescript
// Base schema structure
{
  type: 'numberline',  // Future: 'scatter', 'bar', etc.
  range: [min: number, max: number],
  // Graph-specific configuration
}
```

For number line graphs specifically:

- `range`: [number, number] - The min and max values for the number line
- `lines`: Array of line definitions with:
  - `value`: number - Position on the number line
  - `open`: boolean - Whether the endpoint is open (○) or closed (●)
  - `label?`: string - Optional label for the line
  - `color?`: string - Optional color for the line/marker

### 2. PebblePlot Parser (`parsePebblePlotJson.ts`)

Similar to `extractPlotlyJsonFromMarkdown.ts`, create a parser that:

- Removes single-line (`//`) and multi-line (`/* */`) comments
- Parses JSON
- Returns parsed object or null on error
- Located in `packages/app/src/atoms/PebblePlotRenderer/utils/`

### 3. Number Line Graph Component (`NumberLineGraph.tsx`)

Create a React component that renders a number line:

- Horizontal line with tick marks
- Range from `min` to `max`
- Lines/markers above the number line at specified values
- Open circles (○) for `open: true`, closed circles (●) for `open: false`
- Optional labels above markers
- Uses Material-UI for styling (sx props)
- Responsive width (100% container)

### 4. Main PebblePlot Renderer (`PebblePlotRenderer.tsx`)

Main component that:

- Takes `jsonString` prop (similar to `ObservableWithPlotlyJson`)
- Parses JSON using `parsePebblePlotJson`
- Validates using Zod schema
- Routes to appropriate graph type component based on `type` field
- Handles errors gracefully with user-friendly messages
- Uses `useEffect` and `useRef` pattern similar to `ObservableWithPlotlyJson`

### 5. MarkdownContentRenderer Integration

Update `MarkdownContentRenderer.tsx`:

- In `CodeComponent`, add check for `language === 'pebbleplot'`
- Lazy load `PebblePlotRenderer` component
- Render with Suspense fallback
- Follow the same pattern as plotly code blocks (lines 164-170)

### 6. Web Package Specification Page (`pebbleplot-reference.tsx`)

Create a Next.js page at `/pebbleplot`:

- **Staging Only**: Check `env.isStaging` - if not staging, return 404 or redirect
- **SEO Exclusion**:
  - Set `noindex: true` in SEO component
  - Add `Disallow: /pebbleplot-reference` to `robots.txt.tsx`
- **Content**: Display the pebbleplot JSON specification:
  - Base schema structure
  - Number line graph specification with examples
  - JSON examples for common use cases
  - Format similar to Plotly's reference documentation
- Use `ContentContainer` component for consistent layout
- Format JSON examples in code blocks with syntax highlighting

### 7. Robots.txt Update

Update `packages/web/pages/robots.txt.tsx`:

- Add `Disallow: /pebbleplot-reference` to the robots.txt output
- This ensures the page is excluded from search engines even if accessed

## File Changes Summary

### New Files

1. `packages/app/src/atoms/PebblePlotRenderer/PebblePlotRenderer.tsx`
2. `packages/app/src/atoms/PebblePlotRenderer/utils/pebbleplotSchema.ts`
3. `packages/app/src/atoms/PebblePlotRenderer/utils/parsePebblePlotJson.ts`
4. `packages/app/src/atoms/PebblePlotRenderer/graphTypes/NumberLine/NumberLineGraph.tsx`
5. `packages/app/src/atoms/PebblePlotRenderer/graphTypes/NumberLine/types.ts`
6. `packages/web/pages/pebbleplot-reference.tsx`

### Modified Files

1. `packages/app/src/atoms/MarkdownContentRenderer/MarkdownContentRenderer.tsx`
   - Add pebbleplot code block handling
   - Lazy load PebblePlotRenderer

2. `packages/web/pages/robots.txt.tsx`
   - Add Disallow rule for `/pebbleplot-reference`

## Example Usage

In markdown content:

````markdown
```pebbleplot
{
  "type": "numberline",
  "range": [0, 10],
  "lines": [
    {"value": 3, "open": false, "label": "x = 3"},
    {"value": 7, "open": true, "label": "x > 7", "color": "#1976d2"}
  ]
}
```
````

## Future Extensibility

The architecture supports adding new graph types:

- Add new type to `pebbleplotSchema.ts` discriminated union
- Create new component in `graphTypes/[GraphType]/`
- Add routing logic in `PebblePlotRenderer.tsx`

## Testing Considerations

- Test JSON parsing with comments
- Test invalid JSON handling
- Test number line rendering with various configurations
- Test staging-only page access
- Test SEO exclusion (robots.txt, noindex meta tag)
