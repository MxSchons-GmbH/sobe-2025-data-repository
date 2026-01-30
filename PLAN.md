# Implementation Plan: 1-Pager Compact Figures

## Overview

Create compact versions of 4 figures optimized for the 1-pager layout where figures occupy approximately half of an A4 page width (~105mm or ~4.1 inches) and are stacked vertically.

## Target Figures (top to bottom)

1. **neural-simulation-capabilities-heatmap** (NEW - replacing brain fab)
2. **neuron-counts-organism-comparison**
3. **neural-recording-timeline-overview**
4. **connectomics-neuron-reconstruction-cost**

## Naming Convention

Following the existing naming pattern, add `-compact` suffix:
- `neural-simulation-capabilities-heatmap-compact`
- `neuron-counts-organism-comparison-compact`
- `neural-recording-timeline-overview-compact`
- `connectomics-neuron-reconstruction-cost-compact`

## Space Constraints

- **Width**: ~4.1 inches (half of A4 width minus margins)
- **Height per figure**: ~2.5-3.5 inches each (4 figures need to fit in ~11 inches of vertical space)
- **Resolution**: 300 DPI (print quality - now the default)

### Figure-Specific Dimensions

| Figure | Target Size | Aspect | Rationale |
|--------|-------------|--------|-----------|
| Heatmap | 4" × 4" | Square | Many rows need vertical space |
| Neuron counts | 4.5" × 2.5" | Landscape | Time series works better wide |
| Recording timeline | 4.5" × 2.5" | Landscape | Time series works better wide |
| Connectomics cost | 4.5" × 3" | Landscape | Needs room for key annotations |

## Design Principles

### Font Sizes (LARGER relative to figure, not smaller)

When figures shrink, fonts must be proportionally larger to remain readable at print size.

| Element | Standard Figure | Compact Figure | Notes |
|---------|-----------------|----------------|-------|
| Title | 16pt | 14-16pt | Bold weight for scanability |
| Axis labels | 12pt | 11-12pt | |
| Tick labels | 11pt | 10pt | |
| Legend | 11pt | 9-10pt | |
| Annotations | 11pt | 9-10pt | Use sparingly |
| Attribution | 7pt | 7pt | Keep consistent |

### Layout Principles

1. **Legends inside plots** - no external legends eating horizontal space
2. **Horizontal legend strips** above/below plot when multiple categories
3. **Explicit margins** using `subplots_adjust()` not just `tight_layout()`
4. **Fewer tick marks** - 4-5 on each axis maximum
5. **Abbreviated labels** where meaning is preserved

## Figure-Specific Adaptations

### 1. neural-simulation-capabilities-heatmap-compact

**Problem**: Current figure is 16" × 10" with 25 rows × 10 columns. At 4" wide, cells would be illegibly small.

**Solution**: Redesign as organism-aggregated summary

| Approach | Description |
|----------|-------------|
| Aggregate by organism | 5 rows (C. elegans, Drosophila, Zebrafish, Mouse, Human) × 10 capability columns |
| Show "best achieved" | Color shows highest level achieved by any simulation for that organism |
| Add count indicator | Small number or annotation showing how many simulations per organism |

**Implementation**:
- Group data by organism
- For each capability column, take max value per organism
- Use same color scale as original
- Column headers: abbreviated (e.g., "Conn." for Connectivity, "Plast." for Plasticity)
- No individual simulation labels (too small) - organism names on y-axis only

### 2. neuron-counts-organism-comparison-compact

**Current**: 10" × 5" with complex dual-encoding (color=organism, shape=category) and external legend

**Changes**:
- **Simplify encoding**: Color for organism only, remove shape encoding
- **Reduce organisms**: Show top 6-7 most important (C. elegans, Drosophila, Zebrafish, Mouse, Human, + 1-2 others)
- **Legend**: Horizontal strip above plot, single row
- **Reference lines**: Keep but abbreviate labels ("C.e.", "Fly", "Fish", "Mouse", "Human")
- **Markers**: Size 35-40 (down from 48+)
- **X-axis**: 1980-2025, 5 tick marks
- **Title**: "Neuron Simulations Over Time" (shorter)

### 3. neural-recording-timeline-overview-compact

**Current**: 12" × 5" - actually the cleanest of the four

**Changes**:
- **Legend**: Move inside plot (upper-left), keep 2 categories only
- **Reference lines**: Abbreviate to "C.e. (body)", "Fly", "Mouse ctx", "Mouse brain"
- **Markers**: Size 35-40
- **X-axis**: 1955-2025, 5 tick marks
- **Y-axis**: Keep log scale, fewer tick labels
- **Title**: "Neural Recording Information Rate" (shorter)

### 4. connectomics-neuron-reconstruction-cost-compact

**Current**: 14" × 10" with dense annotation boxes - the most challenging to adapt

**Problem**: Inline text annotations will be illegible at small size

**Solution**: Radical simplification with numbered legend

**Changes**:
- **Remove**: All curved annotation arrows and text boxes
- **Keep**: Only 5-6 key data points as labeled markers
- **Reference lines**: "Mouse connectome $1B", "Human connectome $1B" - move labels to left margin
- **Add legend key**: Small numbered circles on plot, legend below explains each:
  1. C. elegans (White, 1986)
  2. Drosophila (Zheng, 2018)
  3. Zebrafish larva (2024)
  4. Mouse cortex column (est.)
  5. Mouse brain (projection)
- **X-axis**: 1985-2045, 5 tick marks
- **Y-axis**: $0.01 - $10,000 per neuron
- **Title**: "Connectomics Cost per Neuron"

## Implementation Approach

### Phase 1: Style Infrastructure

Add to `scripts/figures/style.py`:

```python
# Compact figure settings
COMPACT = {
    'figsize_landscape': (4.5, 2.5),
    'figsize_square': (4.0, 4.0),
    'figsize_tall': (4.5, 3.0),
    'font_sizes': {
        'title': 14,
        'axis_title': 11,
        'tick': 10,
        'legend': 9,
        'annotation': 9,
        'data_label': 8,
    },
    'scatter_size': 36,
    'line_width': 1.5,
    'margins': {
        'left': 0.15,
        'right': 0.92,
        'top': 0.88,
        'bottom': 0.15,
    },
}

def apply_compact_style():
    """Apply compact figure styling for 1-pager layouts."""
    # Override font sizes
    # Set tighter margins
    # Adjust marker sizes
    pass
```

### Phase 2: Implement One Figure First (Validation)

Start with `neural-recording-timeline-overview-compact` because:
- Simplest adaptation (no major redesign needed)
- Good test case for font sizes and margins
- Quick to validate at actual print size

### Phase 3: Implement Remaining Figures

After validating Phase 2:
1. `neuron-counts-organism-comparison-compact`
2. `connectomics-neuron-reconstruction-cost-compact`
3. `neural-simulation-capabilities-heatmap-compact` (most complex, do last)

### Phase 4: Print Test

1. Generate all 4 compact figures
2. Create test PDF at actual A4 size with figures in right column
3. Print and verify legibility
4. Iterate if needed

## File Changes

### scripts/figures/style.py
- [x] Change default DPI to 300 (print quality)
- [x] Add `COMPACT` configuration dictionary
- [x] Add `apply_compact_style()` function
- [x] Add `get_compact_figsize()` helper
- [x] Add `apply_compact_margins()` helper
- [x] Add `skip_attribution` and `attribution_x` params to `save_figure()`

### scripts/figures/run_all_figures.py
- [x] Add `generate_neuro_recordings_compact()`
- [x] Add `generate_num_neurons_compact()`
- [x] Add `generate_cost_per_neuron_compact()`
- [x] Add `generate_sim_heatmap_compact()` (transposed layout)

### dist/figures/generated/_metadata.json
- [x] Add entries for 4 new compact figures
- [x] Add "compact" type category

### CLAUDE.md
- [x] Add comprehensive documentation for creating compact figures

## Output Files

Each figure generates (at 300 DPI):
- `{name}-compact.svg` - vector
- `{name}-compact.png` - raster (300 DPI)
- `{name}-compact.webp` - web optimized
- `{name}-compact.avif` - web optimized

## Testing Checklist

- [x] Generate: `python run_all_figures.py neural-recording-timeline-overview-compact`
- [x] Visual check: Open PNG, verify text is readable
- [x] Iterate on font sizes if needed
- [x] Generate remaining 3 figures
- [x] Run `python validate.py` for metadata consistency
- [ ] Print test: Insert into A4 layout, print, verify at actual size
- [ ] Final print test with all 4 figures

## Success Criteria

1. All text readable at actual print size (A4, half-width column)
2. Key data points clearly visible
3. Visual hierarchy preserved (title > labels > annotations)
4. Consistent style with full-size figures
5. No overlapping elements

## Implementation Status: COMPLETE ✓

All 4 compact figures have been implemented and committed. See CLAUDE.md for documentation on creating additional compact figures in the future.

### Final Design Decisions

| Decision | Outcome |
|----------|---------|
| Heatmap layout | Transposed (capabilities as rows, simulations as columns) |
| X-axis alignment | Recording and cost figures aligned to 1955-2035 |
| Reference lines | Golden dashed, labels above lines |
| Color scheme | Gold gradient (compact heatmap), warm orange (full heatmap) |
| Grid | Removed for cleaner look |
| Attribution | Right-aligned with image edge (`attribution_x=1.0`) |
