---
name: Equation Lines and SVG Paths for Scatter Plot
overview: Add support for equation-based lines (including circles) and SVG paths to the scatter plot renderer, allowing multiple customizable lines and direct SVG element specification.
todos:
  - id: "1"
    content: Create expression evaluator utility (evaluateExpression.ts) with safe math evaluation and point generation functions
    status: completed
  - id: "2"
    content: "Update pebbleplotScatterSchema.ts: Add equationLineSchema and svgPathSchema, make data optional, add refinement"
    status: completed
  - id: "3"
    content: "Update ScatterPlotGraph.tsx: Add equationLines and svgPaths props, implement point generation from equations"
    status: completed
  - id: "4"
    content: "Update ScatterPlotGraph.tsx: Add rendering logic for equation lines (function, parametric, circle types)"
    status: completed
  - id: "5"
    content: "Update ScatterPlotGraph.tsx: Add rendering logic for svgPaths (<path> overlays)"
    status: completed
  - id: "6"
    content: "Update ScatterPlotGraph.tsx: Include equation-generated points in axis min/max calculation"
    status: completed
  - id: "7"
    content: "Update PebblePlotRenderer.tsx: Pass equationLines and svgPaths props to ScatterPlotGraph"
    status: completed
isProject: false
---

# Implementation Plan: Equation-Based Lines & SVG Paths for Scatter Plot

## Overview

Extend the scatter plot renderer to support:

- Multiple equation-based lines (y=f(x), parametric, circles) with customizable styling
- SVG `<path>` overlays via `svgPaths[]` (path `d` string in plot-pixel coordinates)

## Files to Create/Modify

### 1. Create Expression Evaluator Utility

**File:** `packages/app/src/atoms/PebblePlotRenderer/utils/evaluateExpression.ts`

Create a safe expression evaluator that:

- Supports basic math operations: `+`, `-`, `*`, `/`, `^` (power), `%`
- Supports Math functions: `sin`, `cos`, `tan`, `log`, `exp`, `sqrt`, `abs`, `min`, `max`, `PI`, `E`
- Supports variables: `x` for y=f(x) equations, `t` for parametric equations
- Uses Function constructor with restricted scope for safe evaluation
- Handles errors gracefully (returns NaN for invalid expressions)

Key functions:

- `evaluateExpression(expr: string, variables: Record<string, number>): number`
- `generatePointsFromEquation(equation: string, equationType: 'function' | 'parametric' | 'circle', range: {min: number, max: number, step?: number}, circleParams?: {centerX: number, centerY: number, radius: number}): Array<{x: number, y: number}>`

### 2. Update Schema

**File:** `packages/app/src/atoms/PebblePlotRenderer/utils/pebbleplotScatterSchema.ts`

Add new schemas:

#### Equation Line Schema

```typescript
const equationLineRangeSchema = z.object({
  min: z.number(),
  max: z.number(),
  step: z.number().optional(), // Optional: sampling step (auto-calculated if not provided)
});

const equationLineSchema = z.object({
  equation: z.string(), // e.g., "2*x + 1" or "sin(x)" or "t, cos(t)" for parametric
  equationType: z
    .enum(["function", "parametric", "circle"])
    .default("function"),
  range: equationLineRangeSchema.optional(), // If not provided, use xAxis min/max
  // Styling (similar to scatterDataPointSchema)
  color: z.string().optional(),
  label: z.string().optional(),
  labelFontSize: z.union([z.string(), z.number()]).optional(),
  labelFontColor: z.string().optional(),
  strokeWidth: z.number().optional().default(2),
  strokeDasharray: z.string().optional(),
  // For circles: center and radius (alternative to equation)
  centerX: z.number().optional(),
  centerY: z.number().optional(),
  radius: z.number().optional(),
});
```

#### SVG Path Schema

```typescript
const svgPathSchema = z.object({
  svgPath: z.string(), // SVG path `d` attribute, in plot-pixel coordinates
  // Common styling
  color: z.string().optional(),
  strokeWidth: z.number().optional().default(2),
  strokeDasharray: z.string().optional(),
  fill: z.string().optional(),
  label: z.string().optional(),
  labelFontSize: z.union([z.string(), z.number()]).optional(),
  labelFontColor: z.string().optional(),
});
```

#### Update Main Schema

Modify `pebbleplotScatterSchema`:

- Make `data` optional (allow equation-only or SVG-only plots)
- Add `equationLines?: z.array(equationLineSchema)`
- Add `svgPaths?: z.array(svgPathSchema)`
- Add refinement to ensure at least one of `data`, `equationLines`, or `svgPaths` is provided
- When `equationLines` or `svgPaths` are present, ensure `xAxis.min`/`max` are provided or can be auto-calculated

### 3. Update Component

**File:** `packages/app/src/atoms/PebblePlotRenderer/graphTypes/Scatter/ScatterPlotGraph.tsx`

#### Update Props Interface

Add new props:

```typescript
interface ScatterPlotGraphProps {
  data?: ScatterDataPoint[]; // Make optional
  xAxis?: ScatterAxis;
  yAxis?: ScatterAxis;
  legend?: ScatterLegend;
  line?: ScatterLine;
  equationLines?: EquationLine[]; // NEW
  svgPaths?: SvgPath[]; // NEW
  width?: number;
  height?: number;
}
```

#### Add Helper Functions

1. **Generate points from equations:**
   - `generateEquationPoints(equationLine: EquationLine, xAxis: ScatterAxis, yAxis: ScatterAxis): Array<{x: number, y: number}>`
   - Handles function, parametric, and circle types
   - For circles: use `centerX + radius * cos(t)`, `centerY + radius * sin(t)` for t in [0, 2π]

2. **Convert data coordinates to SVG:**
   - Use existing `scaleX` and `scaleY` functions
   - For SVG paths with data coordinates, convert before rendering

#### Update Axis Calculation

- When calculating auto min/max, include:
  - Points from `equationLines` (sample equations to get bounds)
- Consider equation-generated points when determining domain
- `svgPaths` are in plot-pixel space and do **not** affect data-domain auto-ranging

#### Add Rendering Logic

1. **Render equation lines:**
   - Generate points from equation
   - Render as `<path>` element with `d` attribute (smooth curves) or connected `<line>` elements
   - Apply styling (color, strokeWidth, strokeDasharray)
   - Render label if provided

2. **Render SVG paths:**
   - Render each `svgPaths[]` item as a `<path d={svgPath} />` overlay
   - Interpret `svgPath` in **plot-pixel coordinates** (0..plotWidth, 0..plotHeight)
   - Render inside a `<g transform={`translate(${svgPadding.left},${svgPadding.top})`}>` so (0,0) maps to plot area top-left
   - Apply styling and optional labels

3. **Rendering order:**
   - Grid lines
   - Axes
   - Equation lines (before data points)
   - SVG paths (before data points)
   - Data points
   - Labels

### 4. Update Main Renderer

**File:** `packages/app/src/atoms/PebblePlotRenderer/PebblePlotRenderer.tsx`

Update the scatter case to pass new props:

```typescript
case 'scatter':
  return (
    <ScatterPlotGraph
      data={pebblePlotJson.data}
      xAxis={pebblePlotJson.xAxis}
      yAxis={pebblePlotJson.yAxis}
      legend={pebblePlotJson.legend}
      line={pebblePlotJson.line}
      equationLines={pebblePlotJson.equationLines} // NEW
      svgPaths={pebblePlotJson.svgPaths} // NEW
      width={pebblePlotJson.width}
      height={pebblePlotJson.height}
    />
  );
```

## Implementation Details

### Equation Types

1. **Function** (`y = f(x)`):
   - `equation = "2*x + 1"`
   - Sample x from range, evaluate equation to get y

2. **Parametric** (`x = f(t), y = g(t)`):
   - `equation = "t, sin(t)"` (comma-separated, first is x, second is y)
   - Sample t from range [0, 2π] or specified range

3. **Circle**:
   - Use `centerX`, `centerY`, `radius` if provided
   - Generate: `x = centerX + radius * cos(t)`, `y = centerY + radius * sin(t)` for t in [0, 2π]
   - Or use equation: `equation = "centerX + radius*cos(t), centerY + radius*sin(t)"` with `equationType: 'parametric'`

### SVG Path Coordinate Systems

- **Plot-pixel coordinates**: `svgPaths[].svgPath` is authored in plot pixels (0..plotWidth, 0..plotHeight) and rendered with a translate into the plot area

### Sampling Strategy

- Default step size: `(max - min) / 200` (200 points for smooth curves)
- For circles: Always use 100 points for full circle (t from 0 to 2π)
- Allow custom step size via `range.step`

## Example Usage

```json
{
  "type": "scatter",
  "xAxis": { "min": -10, "max": 10 },
  "yAxis": { "min": -10, "max": 10 },
  "equationLines": [
    {
      "equation": "2*x + 1",
      "equationType": "function",
      "range": { "min": -5, "max": 5 },
      "color": "#1976d2",
      "label": "y = 2x + 1",
      "strokeWidth": 2
    },
    {
      "equationType": "circle",
      "centerX": 0,
      "centerY": 0,
      "radius": 3,
      "color": "#d32f2f",
      "label": "Circle",
      "strokeDasharray": "5,5"
    }
  ],
  "svgPaths": [
    {
      "svgPath": "M 0 0 L 100 100",
      "color": "#388e3c",
      "strokeWidth": 1
    }
  ]
}
```

## Testing Considerations

- Test with various equation types (linear, quadratic, trigonometric, circles)
- Test with multiple equation lines
- Test SVG paths in data coordinates vs raw SVG coordinates
- Test axis auto-calculation with equation lines
- Test error handling for invalid expressions
- Test edge cases (empty ranges, invalid equations, etc.)
