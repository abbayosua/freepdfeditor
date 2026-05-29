# Plan: tool-behavior-rework

> Created: 2026-05-29 01:21:09
> **Status**: Draft

## Objective

Rework tool behaviors: Select mode for moving text, Text mode for creating new text

## Scope

**In Scope:**
- Select tool: click-drag existing text to move/reposition
- Text tool: click empty area to create new text
- Whiteout tool: unchanged (drag to draw white rect)
- Double-click in any mode: edit text content
- Floating toolbar only shown during active text editing

**Out of Scope:**
- Undo/redo for text moves
- Multi-select text

## Acceptance Criteria

1) Select tool: click-drag on existing text span to move/reposition it. No new text created. 2) Text tool: click on empty area to create new text. 3) Whiteout tool: drag to draw white rectangle (unchanged). 4) Double-click still edits text content in all modes.

## Approach

### Current Problem
- All spans are `contenteditable` from start, which captures mouse events and prevents drag
- Click behavior is same in all modes — no distinction between Select, Text, Whiteout

### Solution — Tool-Based Interaction

**Select mode (cursor):**
- mousedown on existing text span → start drag
- mousemove → update span left/top (update dataset for PDF coordinate tracking)
- mouseup → stop drag
- click empty area → deselect
- double-click text → toggle contenteditable for editing

**Text mode (T):**
- click empty area → create new text at that position
- click existing text → focus for editing
- double-click → edit

**Whiteout mode:**
- Same as before (drag to draw white rectangle)

### Key code changes:
1. Spans NOT contenteditable by default — only set on double-click or Text-tool click
2. Select mode: add mousedown/move/up on spans for dragging
3. Text mode: click on empty layer creates span
4. Double-click always enters edit mode regardless of tool
5. Floating toolbar only visible during active edit

## Tasks

| # | Task | Files | Status |
|---|------|-------|--------|
| 1 | Ubah inisialisasi span (tidak contenteditable default) | index.html | pending |
| 2 | Implementasi drag-to-move di Select mode | index.html | pending |
| 3 | Click di Text mode bikin text baru | index.html | pending |
| 4 | Double-click edit teks di semua mode | index.html | pending |

## Risks & Mitigations

| Risk | Mitigasi |
|------|----------|
| Drag konflik dengan whiteout detect | Whiteout sudah pakai mousedown sendiri tidak terpengaruh |
| Span kecil susah di-click untuk drag | Tambah padding/hover area |
| Span posisi berubah tapi dataset tidak update untuk saving | Update dataset.originalText position saat drag selesai |

## Verification

- [ ] All tasks completed
- [ ] Tests pass
- [ ] Edge cases handled
