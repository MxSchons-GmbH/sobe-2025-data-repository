# Implementation Plan: Compact Figures for All Generated Figures

## Overview

This plan extends the compact figure infrastructure (established in PLAN.md) to create compact versions of all remaining generated figures. The goal is to have print-ready compact versions that work at half A4 page width (~4.5 inches) for use in 1-pagers, executive summaries, and print layouts.

## Current State

### Already Implemented (4 figures)
- `neural-recording-timeline-overview-compact`
- `neuron-counts-organism-comparison-compact`
- `connectomics-neuron-reconstruction-cost-compact`
- `neural-simulation-capabilities-heatmap-compact`

### Remaining Figures (35 total, excluding compact versions and heatmap-color-comparison)

## Figure Classification

### Priority Tiers

| Tier | Priority | Description | Count |
|------|----------|-------------|-------|
| **P1** | High | Core overview figures for reports/presentations | 8 |
| **P2** | Medium | Important technology & trend figures | 8 |
| **P3** | Low | Detailed organism-specific figures (batch template) | 12 |
| **P4** | Skip | Complex multi-panel figures that don't translate to compact | 6 |

---

## Tier P1: High Priority (Core Overview Figures)

These figures are most likely to appear in executive summaries and 1-pagers.

### 1. `compute-hardware-trends-brain-emulation-compact`
**Current**: 12" × 6" scatter plot with many data points, external legend, organism reference lines
**Complexity**: Medium
**Adaptation**:
- Reduce to 4.5" × 3"
- Move legend inside plot (top-left corner)
- Keep only key organism reference lines (C. elegans, Fly, Mouse, Human)
- Reduce marker size to 20-25
- Simplify domain legend to 4-5 key categories
- X-axis: 2000-2025, 5 ticks

### 2. `gpu-memory-brain-emulation-compact`
**Current**: 14" × 8" scatter plot with reference lines
**Complexity**: Low (clean design already)
**Adaptation**:
- Reduce to 4.5" × 3"
- Legend inside (top-left): 3 categories (NVIDIA, AMD, Intel)
- Keep key organism reference lines, abbreviate labels
- Reduce marker size
- X-axis: 1995-2030, 5 ticks

### 3. `brain-emulation-compute-time-based-compact`
**Current**: 12" × 8" bar chart
**Complexity**: Low (simple bar chart)
**Adaptation**:
- Reduce to 4.5" × 2.5"
- Keep all 6 bars (4 organisms + 2 reference)
- Reduce font sizes
- Shorter title: "Emulation Compute (Time-Based)"

### 4. `brain-emulation-storage-requirements-compact`
**Current**: 12" × 8" bar chart
**Complexity**: Low (simple bar chart)
**Adaptation**:
- Same as compute-time-based
- Reduce to 4.5" × 2.5"

### 5. `megaproject-funding-brain-vs-other-comparison-compact`
**Current**: 10" × 12" horizontal bar chart with 30+ bars
**Complexity**: High (many labels)
**Adaptation**:
- Reduce to 4.5" × 4"
- Show only top 15-20 projects (filter by budget)
- Smaller font for project names (8pt)
- Shorter title: "Brain vs Megaproject Funding"

### 6. `connectomics-tissue-scanning-progress-compact`
**Current**: 18" × 5" three-panel figure
**Complexity**: High (multi-panel)
**Adaptation**:
- Reduce to 4.5" × 3.5"
- Keep 3 panels but stack vertically OR
- Show only middle panel (Volume Imaged) as most impactful
- Significantly reduce marker size
- Smaller shared legend

### 7. `brain-initiatives-budget-categories-bars-compact`
**Current**: 14" × 8" density/distribution plot
**Complexity**: Medium
**Adaptation**:
- Reduce to 4.5" × 3"
- Reduce number of categories to top 5-6
- Thin lines
- Smaller legend inside plot

### 8. `gpu-memory-interconnect-scaling-compact`
**Current**: 10" × 6" three-trend figure
**Complexity**: Medium
**Adaptation**:
- Reduce to 4.5" × 3"
- Keep 3 trend lines with confidence intervals
- Legend inside plot (top-left)
- Key annotations only (start/end points)
- Shorter title: "Hardware Scaling Trends"

---

## Tier P2: Medium Priority (Technology & Trend Figures)

### 9. `neuroimaging-speed-comparison-compact`
**Current**: 18" × 5" three-panel scatter
**Complexity**: High (multi-panel)
**Adaptation**:
- Option A: Single panel showing most important metric (Imaging Rate)
- Option B: 4.5" × 4" with 3 vertically stacked mini-panels
- Reduce marker size significantly
- Compress legend

### 10. `neural-recording-modalities-comparison-compact`
**Current**: 10" × 6" parallel coordinates plot
**Complexity**: Medium (unique chart type)
**Adaptation**:
- Reduce to 4.5" × 3"
- Keep all 7 methods
- Thinner lines
- Smaller axis labels
- Legend inside or below

### 11. `brain-emulation-compute-event-driven-compact`
**Current**: Similar to time-based
**Complexity**: Low
**Adaptation**: Same pattern as time-based

### 12. `megaproject-budgets-brain-vs-other-timeline-compact`
**Current**: 14" × 10" timeline scatter
**Complexity**: High (many labels)
**Adaptation**:
- Reduce to 4.5" × 3.5"
- Show only key projects (top 15-20 by budget)
- Smaller project labels (7pt)
- Reduce horizontal bar thickness

### 13. `brain-initiatives-budget-categories-timeline-compact`
**Current**: Stacked area chart
**Complexity**: Medium
**Adaptation**:
- Reduce to 4.5" × 3"
- Keep stacked area format
- Smaller legend inside

### 14. `brain-simulation-compute-by-organism-compact`
**Current**: Bar chart by organism
**Complexity**: Low
**Adaptation**:
- Reduce to 4.5" × 2.5"
- Standard compact bar chart treatment

### 15. `brain-imaging-bandwidth-requirements-compact`
**Current**: Heatmap or scaling chart
**Complexity**: Medium
**Adaptation**:
- Reduce to 4.5" × 3"
- Keep key data, simplify annotations

### 16. `neural-recording-capabilities-heatmap-compact`
**Current**: Large heatmap
**Complexity**: High (same issue as simulation heatmap)
**Adaptation**:
- Apply same transposition pattern as simulation heatmap
- Capabilities as rows, recordings as columns
- 4" × 4" square format

---

## Tier P3: Low Priority (Organism-Specific - Batch Template)

These 12 figures follow the same radar/polar chart pattern and can be batch-processed.

### Simulation Radar Charts (5 figures)
- `neural-simulation-celegans-compact`
- `neural-simulation-drosophila-compact`
- `neural-simulation-zebrafish-compact`
- `neural-simulation-mouse-compact`
- `neural-simulation-human-compact`

**Pattern**: All use same polar/radar layout
**Adaptation**:
- Reduce to 3.5" × 3.5" (square)
- Smaller radial labels (8pt)
- Keep 10 dimensions
- Reduce to single fill color (no layering)

### Recording Radar Charts (7 figures)
- `neural-recording-celegans-fixated-compact`
- `neural-recording-celegans-moving-compact`
- `neural-recording-drosophila-fixated-compact`
- `neural-recording-zebrafish-fixated-compact`
- `neural-recording-mouse-fixated-compact`
- `neural-recording-mouse-moving-compact`
- `neural-recording-human-fixated-compact`

**Pattern**: Same polar/radar layout with annotation boxes
**Adaptation**:
- Reduce to 3.5" × 3.5"
- Remove or minimize annotation boxes
- Smaller axis labels
- Keep key metrics only

---

## Tier P4: Skip (Don't Create Compact Versions)

These figures are too complex for the compact format or serve specialized purposes.

### 1. `neural-simulations-recordings-overview`
**Reason**: 15-panel grid showing all organisms × 3 recording types. No reasonable way to compact without losing the comparative value.

### 2. `compute-storage-trends-parallel`
**Reason**: Two-panel side-by-side comparison. Compacting would require showing only one panel, losing the parallel comparison purpose.

### 3. `connectomics-neuron-cost-estimates` (non-illustration version)
**Reason**: Already have `connectomics-neuron-reconstruction-cost-compact`. This is a variant.

### 4. `heatmap-color-comparison`
**Reason**: Diagnostic/comparison image, not a report figure.

---

## Implementation Phases

### Phase 1: P1 Figures (8 figures)
**Estimated effort**: 2-3 hours
**Approach**: Implement one-by-one, testing each at print size

1. `gpu-memory-brain-emulation-compact` (simplest adaptation)
2. `brain-emulation-compute-time-based-compact`
3. `brain-emulation-storage-requirements-compact`
4. `compute-hardware-trends-brain-emulation-compact`
5. `gpu-memory-interconnect-scaling-compact`
6. `brain-initiatives-budget-categories-bars-compact`
7. `megaproject-funding-brain-vs-other-comparison-compact`
8. `connectomics-tissue-scanning-progress-compact`

### Phase 2: P2 Figures (8 figures)
**Estimated effort**: 2-3 hours

9. `brain-emulation-compute-event-driven-compact`
10. `brain-simulation-compute-by-organism-compact`
11. `neural-recording-modalities-comparison-compact`
12. `neuroimaging-speed-comparison-compact`
13. `megaproject-budgets-brain-vs-other-timeline-compact`
14. `brain-initiatives-budget-categories-timeline-compact`
15. `brain-imaging-bandwidth-requirements-compact`
16. `neural-recording-capabilities-heatmap-compact`

### Phase 3: P3 Figures (12 figures)
**Estimated effort**: 1-2 hours (template-based batch processing)

Create a `generate_organism_radar_compact()` template function, then apply to all 12 organism-specific figures.

---

## Technical Approach

### Shared Utilities (Add to style.py)

```python
# Already implemented:
COMPACT = { ... }
apply_compact_style()
get_compact_figsize(aspect)
apply_compact_margins(fig)

# New helpers to add:
def compact_legend_inside(ax, loc='upper left', ncol=1):
    """Create compact legend inside plot area."""
    ax.legend(
        loc=loc,
        fontsize=COMPACT['font_sizes']['legend'],
        framealpha=0.9,
        ncol=ncol,
        borderpad=0.3,
        handletextpad=0.3
    )

def compact_reference_lines(ax, lines, orientation='horizontal'):
    """Add compact reference lines with abbreviated labels."""
    for label, value in lines:
        if orientation == 'horizontal':
            ax.axhline(y=value, linestyle='--', color=GOLD, lw=1.0, alpha=0.7)
            ax.text(ax.get_xlim()[1], value * 1.1, label,
                   va='bottom', ha='right', fontsize=8, color=COLORS['text'])
```

### Naming Convention

All compact figures follow the pattern:
```
{original-filename}-compact.{svg,png,webp,avif}
```

### Registration Pattern

```python
@figure("gpu-memory-brain-emulation-compact", "Single GPU memory vs brain emulation (compact)")
def generate_gpu_memory_compact():
    apply_compact_style()
    fig, ax = plt.subplots(figsize=get_compact_figsize('landscape'))
    # ... plotting code ...
    apply_compact_margins(fig)
    save_figure(fig, 'gpu-memory-brain-emulation-compact', attribution_x=1.0)
    plt.close()
    apply_style()  # Reset
```

---

## Metadata Updates

For each new compact figure, add entry to `dist/figures/generated/_metadata.json`:

```json
{
  "id": "{original-id}-compact",
  "title": "{Original Title} (Compact)",
  "description": "{Same description as original}",
  "filename": "{original-filename}-compact",
  "path": "figures/generated",
  "organism": [...],
  "type": [..., "compact"]
}
```

---

## Quality Checklist

For each compact figure:

- [ ] Text readable at 4.5" print width
- [ ] Key data points clearly visible
- [ ] No overlapping labels
- [ ] Legend doesn't obscure data
- [ ] Consistent with other compact figures (golden lines, no grid, font colors)
- [ ] Attribution right-aligned with image edge
- [ ] Generated all 4 formats (SVG, PNG, WebP, AVIF)
- [ ] Metadata entry added

---

## Summary

| Priority | Count | Status |
|----------|-------|--------|
| P1 (High) | 8 | Pending |
| P2 (Medium) | 8 | Pending |
| P3 (Low/Batch) | 12 | Pending |
| P4 (Skip) | 4 | N/A |
| **Already Done** | 4 | ✓ Complete |
| **Total New** | 28 | Pending |

## Recommended Approach

1. **Start with Phase 1** (P1 figures) - highest impact, varying complexity
2. **Validate at print size** after each figure
3. **Batch P3 figures** using template approach
4. **Update metadata** as each figure is completed
5. **Run validate.py** after each phase
