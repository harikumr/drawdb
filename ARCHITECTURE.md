# drawDB Architecture

This document provides a high-level overview of the drawDB architecture. drawDB is a client-side Database Entity Relationship (DBER) editor built with React.

## Tech Stack

- **Framework**: React (managed with Vite)
- **State Management**: React Context API
- **Persistence**: IndexedDB (using Dexie.js)
- **UI Components**: Semi UI, Tailwind CSS
- **Diagramming**: SVG-based custom implementation using `react-hotkeys-hook` and mouse events.
- **Parsers**: `node-sql-parser`, `oracle-sql-parser` for SQL import/export.
- **Editors**: `monaco-editor` (via `@monaco-editor/react`) for SQL/DBML editing.

## Project Structure

- `src/main.jsx`: Application entry point.
- `src/App.jsx`: Main routing and global provider setup.
- `src/context/`: Contains React Context providers for managing global state (diagram data, UI state, undo/redo).
- `src/components/`: Reusable UI components.
  - `Workspace.jsx`: The main editor layout orchestrator.
  - `EditorCanvas/`: Components for the visual diagram (Canvas, Table, Relationship, Note).
  - `EditorSidePanel/`: Components for the sidebar tools.
  - `EditorHeader/`: Components for the top toolbar.
- `src/data/`: Data models, constants, and database initialization (`db.js`).
- `src/hooks/`: Custom React hooks (e.g., `useDiagram`, `useUndoRedo`).
- `src/pages/`: Top-level page components (`Editor`, `LandingPage`).

## Architecture Diagram

The following diagram illustrates the key components and their interactions:

```mermaid
C4Component
    title Component Diagram for drawDB

    Person(user, "User", "A user interacting with the application")

    Container_Boundary(drawDB, "drawDB Application") {
        Component(App, "App.jsx", "React Root", "Sets up Routing and Global Providers")

        Container_Boundary(ContextLayer, "Context Layer") {
             Component(DiagramContext, "DiagramContext", "React Context", "Manages Tables, Relationships, and core schema data")
             Component(UndoRedoContext, "UndoRedoContext", "React Context", "Manages Undo/Redo Stacks")
             Component(LayoutContext, "LayoutContext", "React Context", "Manages UI Layout (Sidebar, Header)")
             Component(CanvasContext, "CanvasContext", "React Context", "Manages Canvas interactions")
        }

        Container_Boundary(Pages, "Pages") {
            Component(EditorPage, "Editor.jsx", "Page", "Main Editor View")
            Component(LandingPage, "LandingPage.jsx", "Page", "Home/Intro Page")
        }

        Container_Boundary(Components, "UI Components") {
            Component(Workspace, "Workspace.jsx", "Component", "Orchestrates the Editor Layout")
            Component(Header, "EditorHeader", "Component", "Toolbar, Import/Export, Settings")
            Component(SidePanel, "EditorSidePanel", "Component", "Tools to edit Tables, Relationships, Notes")
            Component(Canvas, "Canvas.jsx", "Component", "SVG Rendering of the Diagram")
        }

        Container_Boundary(DataAccess, "Data Access & Utilities") {
            Component(DexieDB, "db.js", "Dexie.js", "IndexedDB Wrapper for persistence")
            Component(Parsers, "SQL Parsers", "Libraries", "Parses and generates SQL")
            Component(ImportExport, "Import/Export", "Modules", "Handles JSON/SQL/Image export")
        }
    }

    System_Ext(BrowserStorage, "IndexedDB / LocalStorage", "Browser's local storage")

    Rel(user, App, "Visits")
    Rel(App, EditorPage, "Routes to")
    Rel(EditorPage, Workspace, "Renders")

    Rel(EditorPage, DiagramContext, "Provides")
    Rel(EditorPage, UndoRedoContext, "Provides")

    Rel(Workspace, Header, "Includes")
    Rel(Workspace, SidePanel, "Includes")
    Rel(Workspace, Canvas, "Includes")

    Rel(Canvas, DiagramContext, "Consumes (Tables, Rels)")
    Rel(SidePanel, DiagramContext, "Updates (Tables, Rels)")

    Rel(Workspace, DexieDB, "Saves/Loads Diagrams")
    Rel(DexieDB, BrowserStorage, "Persists Data")

    Rel(Header, Parsers, "Uses for Import/Export")
```

## Data Flow

1.  **Initialization**: `App.jsx` sets up the router. When accessing `/editor`, `Editor.jsx` initializes all Context Providers.
2.  **Loading**: `Workspace.jsx` triggers data loading from `DexieDB` (IndexedDB) or Gist. It populates the Contexts (`DiagramContext`, `AreasContext`, etc.).
3.  **Interaction**:
    *   **Canvas**: The user interacts with the `Canvas`. `Canvas.jsx` listens for pointer events and updates local state (dragging, panning) or global state (adding tables/relationships) via Context hooks.
    *   **Sidebar**: The user selects an element. `SidePanel` renders the appropriate tab. Edits in the sidebar call update functions in `DiagramContext`.
4.  **Persistence**: `Workspace.jsx` monitors state changes and triggers auto-save to `DexieDB`.
5.  **Export**: The user clicks export in `Header`. `ImportDiagram.jsx` (or similar) reads from Contexts, formats the data (JSON or SQL using parsers), and triggers a file download.
