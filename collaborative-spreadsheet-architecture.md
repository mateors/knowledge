# Collaborative Browser-Based Spreadsheet Architecture & Knowledge Base

A comprehensive technical guide and architectural roadmap for building a real-time, multi-user collaborative spreadsheet application (similar to Google Sheets) from scratch using **Vanilla JavaScript** and **Go (Golang)**.

---

## Part 1: Core Knowledge & Engineering Domains

Building a browser-based spreadsheet requires high-performance UI rendering, a custom formula calculation engine, complex state management, and real-time collaborative networking. Because spreadsheets manage massive grids of interdependent data at 60 frames per second, standard web development techniques often fall short without specialized engineering knowledge.

### 1. High-Performance Frontend & Rendering
Standard HTML DOM elements (`<div>` or `<table>`) crash or lag severely when rendering tens of thousands of cells simultaneously.

* **HTML5 Canvas / WebGL:** Modern web spreadsheets draw the grid, text, borders, and selections onto a `<canvas>` element rather than using standard DOM nodes to keep scrolling smooth.
* **Grid Virtualization (Windowing):** Calculate which rows and columns are currently visible in the user's viewport and render *only* those cells, dynamically updating as the user scrolls.
* **DOM Overlay Management:** Since `<canvas>` cannot natively handle text selection, copy-paste, or rich text editing, layer invisible or floating HTML `<input>` / `contenteditable` elements precisely over the active cell when a user types.
* **Custom Layout & Typography:** Measuring text width (`measureText`), handling text overflow, wrapping, merged cells, and high-DPI (Retina) scaling on Canvas.

### 2. Formula Engine & Compiler Design
A spreadsheet is essentially a reactive programming environment.

* **Lexical Analysis & Parsing:** Build or integrate a parser that breaks formula strings (e.g., `=SUM(A1:B5) * 10`) into tokens and constructs an **Abstract Syntax Tree (AST)**.
* **Graph Theory & Dependency Resolution:** Maintain a **Directed Acyclic Graph (DAG)** to track which cells must recalculate when a value changes, use topological sorting to evaluate them in the right order, and detect **circular references** (`#REF!`).
* **Expression Evaluation:** Write clean, fast implementations of mathematical, logical, text, and lookup functions (`VLOOKUP`, `INDEX/MATCH`, `IF`).
* **Web Workers:** Offload heavy formula recalculations to background threads so the main UI thread never freezes while crunching large datasets.

### 3. Data Structures & State Management
* **Sparse Matrices:** Most cells in a 10,000 × 1,000 sheet are empty. Storing data in a 2D array wastes gigabytes of memory. Use sparse data structures (such as hash maps keyed by `row:col` coordinates or quadtrees) to store only populated cells.
* **Command Pattern (Undo/Redo):** Encapsulate every user action—typing, formatting, pasting, or inserting rows—as a reversible command object stored in history stacks.
* **Clipboard & Serialization:** Parse and generate tab-separated values (TSV), CSV, and HTML table fragments so users can copy-paste seamlessly between your app, Excel, and Google Sheets.

### 4. Real-Time Collaboration & Backend Architecture
* **Conflict Resolution Algorithms:** Mastery of **CRDTs (Conflict-free Replicated Data Types)** or **OT (Operational Transformation)** to merge simultaneous edits (e.g., User A inserts a row while User B edits cell C4) without corrupting data.
* **Real-Time Transport:** Use **WebSockets** or **WebRTC** for low-latency bidirectional communication, cursor presence, and live selection broadcasting.
* **Database & Delta Storage:** Instead of saving the entire spreadsheet on every keystroke, persist incremental change logs (deltas) and periodically compact them into snapshots using databases suited for fast reads/writes.

### Reference Open-Source Projects to Study
* **Formula Parsing:** HyperFormula, Formula.js
* **Collaboration / CRDTs:** Yjs, Automerge
* **Canvas Grid Engines:** Glide Data Grid, Luckysheet / Univer

---

## Part 2: Full-Stack Architecture (Vanilla JS + Go)

Vanilla JS eliminates virtual-DOM overhead for 60fps canvas rendering, while Go's lightweight goroutines, channels, and native concurrency handle WebSocket rooms and server-side state synchronization efficiently.

### System Architecture Diagram

```text
[ Browser: Vanilla JS ]                         [ Server: Go ]
 ├── Canvas Renderer (60fps Viewport)            ├── WebSocket Hub (Goroutines per Room)
 ├── DOM Input Overlay (Active Cell)             ├── Sync Engine (CRDT / OT State Merger)
 ├── Web Worker (Formula Engine & DAG)           ├── Persistence Worker (Delta Logs -> DB)
 └── Local State Store (Sparse Matrix) <──WS──>  └── Snapshot Compactor
```

---

### Phase 1: The Vanilla JS Canvas Grid & Virtualization
Do not implement formulas or networking until the grid scrolls smoothly with 100,000+ rows.

* **Sparse Data Storage:** Store cell data in a JavaScript `Map` using composite keys (e.g., `"10:4"` for row 10, col 4) or nested maps (`Map<RowIndex, Map<ColIndex, CellObject>>`).
* **Prefix Sum Arrays for Sizing:** Maintain two arrays for custom row heights and column widths. Using binary search on a prefix-sum array finds which cell sits at pixel `(x, y)` in $O(\log N)$ time during mouse clicks or scrolling.
* **Viewport Culling:** Listen to `wheel` or custom scrollbar events. Calculate `startRow`, `endRow`, `startCol`, and `endCol` based on scroll offsets, then clear and redraw only those cells inside `requestAnimationFrame`.
* **High-DPI Scaling:** Multiply `canvas.width` and `canvas.height` by `window.devicePixelRatio` and scale the 2D context (`ctx.scale(dpr, dpr)`) so text and gridlines render sharply.
* **Floating Input Overlay:** Position a single `<textarea>` or `<input>` element absolutely over the canvas. When a user double-clicks a cell or starts typing, move the input to that cell's exact pixel coordinates, sync the value on `Enter` or `Blur`, and hide it again.

---

### Phase 2: The From-Scratch Formula Engine (Web Worker)
Run the entire calculation engine inside a **Web Worker** so heavy formulas never drop frames on the main UI thread.

1. **Tokenizer (Lexer):** Write a state-machine scanner in JS that converts `=SUM(A1:B2)+10` into tokens: `[FUNC("SUM"), LPAREN, RANGE("A1:B2"), RPAREN, PLUS, NUMBER(10)]`.
2. **Parser (Shunting-Yard or Recursive Descent):** Convert the token stream into an **Abstract Syntax Tree (AST)**. Shunting-Yard is the simplest algorithm to implement from scratch for operator precedence (`*` before `+`) and nested functions.
3. **Dependency Graph (DAG):**
   * Maintain two maps: `dependencies` (what A1 needs) and `dependents` (who needs A1).
   * When `A1` updates, run a **Depth-First Search (DFS)** to detect cycles (`#REF!`) and collect all affected downstream cells in topological order.
   * Evaluate only the affected subgraph.

---

### Phase 3: Real-Time Collaboration (Go + Vanilla JS)
For a from-scratch build with a centralized Go backend, **Server-Authoritative Operational Transformation (OT) with Fractional Indexing** keeps memory usage low and simplifies debugging.

#### 1. Handling Concurrent Edits
* **Cell Value Edits (Last-Write-Wins):** Attach a Hybrid Logical Clock (HLC) or server-assigned monotonically increasing `revision_id` to every cell mutation. If two users edit `B2` simultaneously, the higher revision wins cleanly.
* **Row & Column Insertions (Fractional Indexing):** Instead of integer row indices (`0, 1, 2`), assign rows string-based fractional keys (e.g., `"a0"`, `"a1"`). Inserting a row between `"a0"` and `"a1"` generates `"a0V"`. Because keys never shift when rows are inserted or deleted, concurrent cell edits never land in the wrong row.

#### 2. The Go WebSocket Server
* **Room Architecture:** Create a `DocumentRoom` struct in Go managed by a single dedicated goroutine (`select` loop). All incoming client mutations enter a buffered channel (`opsChan`), guaranteeing sequential, race-free state application without complex mutex locks.
* **Binary Protocol:** Use lightweight JSON for initial prototyping, then switch to **MessagePack** or a custom binary frame format over WebSockets (`gorilla/websocket` or `nhooyr.io/websocket`) to keep cursor and cell payloads compact.
* **Ephemeral Presence:** Broadcast cursor coordinates and active cell selections through a separate unpersisted channel in the Go hub so user highlights move in real time without hitting the database.

---

### Phase 4: Persistence & Snapshotting in Go
Never overwrite the entire spreadsheet document on every edit.

* **Append-Only Operation Log:** When the Go room processes a mutation, broadcast it to connected clients and push it to a background persistence worker that writes delta operations (`doc_id, rev, op_type, payload`) to your database.
* **Periodic Compaction:** After every ~500 operations (or when the last user leaves a room), compact the operation log into a single serialized snapshot document and truncate old deltas.
* **Client Catch-Up:** When a user opens a sheet, load the latest snapshot plus any trailing deltas since that snapshot's revision number.

---

### Part 3: Suggested Build Roadmap (Milestones)

| Milestone | Core Deliverable | Key Challenge to Solve |
| :--- | :--- | :--- |
| **1. Static Grid** | Canvas rendering 100k rows/cols at 60fps | Custom scrollbar math & viewport culling |
| **2. Interactive Sheet** | Cell selection, keyboard navigation, text editing, copy/paste | Syncing the floating DOM `<input>` with canvas coordinates |
| **3. Formula Worker** | Basic math (`+`, `-`, `*`, `/`), cell refs (`A1`), and `SUM` | Topological sorting & circular dependency detection |
| **4. Go Sync Server** | Multi-tab live cell updates and colored user cursors | Handling offline/reconnecting clients and revision ordering |
| **5. Structural Edits** | Inserting/deleting rows & columns without breaking formulas | Implementing fractional indexing and dynamic formula reference rewriting |
