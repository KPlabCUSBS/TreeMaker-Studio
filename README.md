# Tree Maker Studio

A lightweight, zero-dependency, browser-based phylogenetic tree viewer, editor, and exporter. The UI layout and interactive workflow is inspired by iTOL (Interactive Tree Of Life). Built with vanilla HTML, CSS, JavaScript, and inline SVG—just open the file in a browser and start working with Newick trees (or related).

## Features

### Tree Input & Samples
- **Upload or Paste Newick:** Supports `.nwk`, `.newick`, `.tre`, `.tree`, and `.txt` files, or direct Newick string pasting.
- **Built-in Sample Trees:** Includes a 35-leaf UniProt Protein Tree and a 24-leaf Vertebrate Phylogeny for immediate testing.

### Layout Modes
- **Unrooted:** Felsenstein equal-angle layout with optional equal-daylight optimization (0–10 iterations).
- **Circular:** Adjustable arc angle (10°–360°), rotation, and tree inversion.
- **Rectangular:** Supports square, curved, and slanted branches, plus horizontal/vertical scaling and tree inversion.

### Interactive Editing & Exploration
- **Navigation:** Smooth pan, cursor-centered scroll zoom, and Fit-to-Screen.
- **Search & Focus:** Real-time leaf search with match counter; press `Enter` or click the match badge to zoom directly to matching nodes.
- **Node & Clade Context Menu:** Click any node or branch to:
  - Collapse or expand clades (triangle, isosceles triangle, or circle shapes)
  - Rename nodes or set custom collapsed clade labels
  - Color individual branches or entire clades
  - Add clade range highlights
  - Swap child branches or reroot the tree at any node
  - Extract leaf names (copy or download `.txt`) and copy subtree Newick strings
  - Delete nodes/clades
- **Quick Collapse Mode:** Toggle on to collapse/expand internal nodes with a single click (also available anytime via `Double-Click` or `Shift + Click`).
- **Auto-Collapse & Pruning:** Automatically collapse clades by average branch length, bootstrap threshold, or text match, or collapse low-support branches into polytomies.
- **History & Views:** 40-step Undo stack, tree reset, midpoint rooting, bulk leaf label editor, and local view saving (`localStorage`).

### Datasets & Annotations
- **Clade Ranges:** Highlight entire clades with custom colors and labels.
- **Color Strip Track:** Map categorical metadata to color strips alongside leaves.
- **Simple Bar Chart:** Plot numerical leaf data as aligned bars.
- **Auto-Generated Legend & Tree Scale:** Configurable scale bar and metadata legend.

### Export
- **SVG:** Clean scalable vector graphics (excludes interactive hit layers).
- **PNG:** High-resolution 3x raster export.
- **Newick (`.nwk`):** Export the edited/rerooted tree topology.
- Supports both **Full image** and **Screen** export areas.

### Action,Control
- **Pan canvas** Left-click + Drag
- **Zoom in/out** Mouse wheel (centered on cursor)
- **Open node menu** "Single-click node, branch, or label"
- **Collapse/Expand clade** Double-click or Shift + Click (or enable Quick Collapse Mode and then click)
- **Zoom to search matches** Press Enter in search bar or click the match count badge

### License
This project is open source and available under the [MIT License](LICENSE).
