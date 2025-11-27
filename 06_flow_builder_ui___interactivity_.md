# Chapter 6: Flow Builder UI & Interactivity

Welcome back! In our last chapter, [Zustand for Client-Side State](05_zustand_for_client_side_state_.md), we explored how our application efficiently manages temporary data in the browser, enabling snappy UI updates without constant server communication. We saw how this "shared notepad" is crucial for interactive features like our Kanban board.

Now, it's time to bring all these concepts together to build the star of our show: the **Flow Builder UI** itself! This is where all the data (from [Chapter 1: Relational Flow Builder Data Model](01_relational_flow_builder_data_model_.md)), the database interactions (from [Chapter 2: Drizzle ORM & Database Access](02_drizzle_orm___database_access_.md)), the API calls (from [Chapter 3: API Endpoints for Data Management](03_api_endpoints_for_data_management_.md)), the visual components (from [Chapter 4: Shadcn-UI Component System](04_shadcn_ui_component_system_.md)), and the client-side state (from Chapter 5) culminate into a powerful, interactive planning tool.

## What Problem Does Flow Builder UI & Interactivity Solve? The "Digital Whiteboard"

Imagine trying to manage a complex project plan using just text documents or static images. It would be incredibly difficult to:
*   Quickly see how long a task is expected to take.
*   Understand which tasks depend on others.
*   Adjust deadlines by dragging items on a calendar.
*   Add new project phases or tasks on the fly.

This is where the Flow Builder UI steps in. It's the core visual and interactive part of our project, transforming raw project data into an intuitive, **Gantt-chart-like interface**. Think of it as a **digital whiteboard** where you can freely arrange sticky notes, draw connections, and everything automatically snaps into place on a timeline.

Its purpose is to present complex project plans in a way that is:
1.  **Visual**: Easy to understand at a glance.
2.  **Interactive**: Users can directly manipulate elements.
3.  **Responsive**: Adjusts smoothly to user actions and screen changes.

This component handles all the visual layout, responds to user interactions (like dragging and resizing), and ensures everything stays perfectly aligned on the timeline.

## Our Central Use Case: Building an Interactive Timeline

Our goal is to create a dynamic planning board where users can:
*   **See** tasks and phases laid out on a timeline.
*   **Drag** tasks and phases to change their start times.
*   **Resize** tasks and phases to adjust their duration.
*   **Add** new tasks or phases directly onto the timeline.
*   **Manage Dependencies**: Link tasks together so changes in one affect others.

Let's explore the key concepts that make this possible.

## Key Concepts of Flow Builder UI

1.  **Hierarchical Visuals**: Project plans are structured in levels (Contexts, Products, Teams/Groups, Roles/Tasks). The UI visually nests these, allowing users to expand and collapse sections.
2.  **Timeline Representation**: Tasks and phases are represented as visual "pills" or "boxes" stretched across a timeline, where their position indicates start time and their length indicates duration.
3.  **Direct Manipulation (Drag & Resize)**: Leveraging libraries like `@dnd-kit` (a popular React drag-and-drop library) to allow users to intuitively move and stretch these visual elements.
4.  **Snap-to-Grid Logic**: When dragging or resizing, elements "snap" to logical time units (like days or hours), ensuring precise alignment and a clean look. This is achieved using `snapDays` and `pxPerDay` calculations.
5.  **Dependencies Visualization**: Displaying lines or indicators that show which tasks rely on others, and preventing tasks from starting before their prerequisites are met.
6.  **Contextual Interactions**: Right-click menus (context menus) and "Add" buttons appear dynamically, allowing users to add new items or perform actions directly where they are needed.
7.  **Responsive Layout & Scroll Sync**: The timeline can be very wide, so we need a sticky first column for hierarchy labels and synchronized scrolling between header and body sections.

## How it Works: Interacting with the Planning Board

Let's imagine you, as a user, are interacting with a task on the Flow Builder UI. You want to drag a task to a new start date.

```mermaid
sequenceDiagram
    participant User as User
    participant FB_UI as Flow Builder UI <br/> (TaskBox/PhasePill)
    participant DndKit as @dnd-kit Library
    participant UI_State as React Local State / Zustand <br/> (Chapter 5)
    participant API as API Endpoint <br/> (Chapter 3)
    participant DB as Database <br/> (Chapter 2)

    User->>FB_UI: Starts dragging a TaskBox
    FB_UI->>DndKit: Registers drag event via `useDraggable` hook
    DndKit->>FB_UI: Provides `transform` (current drag position)
    FB_UI->>User: Renders TaskBox moving with cursor (visual feedback)
    FB_UI->>UI_State: Dispatches `onLiveOffset` (optional: for live dependency updates)
    User->>FB_UI: Stops dragging TaskBox
    DndKit->>FB_UI: Triggers `onDragEnd` event
    FB_UI->>UI_State: Calls `onSetTask` with new `start`/`end` dates
    UI_State->>User: Re-renders TaskBox at new snapped position (instant UI update)
    UI_State->>API: (Debounced/Batch) Calls `PATCH /api/tux/tasks/[taskId]`
    API->>DB: Updates task record via Drizzle ORM
    DB-->>API: Confirmation
    API-->>UI_State: Confirmation
```

This sequence highlights a crucial pattern:
1.  **Immediate UI Feedback**: User interactions (like dragging) trigger direct visual changes in the UI components, often managed by local React state or Zustand (Chapter 5), providing instant responsiveness.
2.  **Delayed Persistence**: Actual saving to the database (via API endpoints from Chapter 3 and Drizzle ORM from Chapter 2) is often debounced or batched, or happens on an explicit "Save" action, to avoid overwhelming the server with frequent updates.

## Diving Deeper into Code: The Building Blocks of Interactivity

The core of our interactive timeline resides in components like `TaskBox.tsx`, `PhasePill.tsx`, and `FlowBuilderRow.tsx`, along with helper hooks for managing the overall layout and scroll behavior.

### 1. The `TaskBox`: Making Tasks Draggable and Resizable (`src/features/flow-builder/components/TaskLane.tsx`)

The `TaskBox` component is the visual representation of an individual task. It's built to be both draggable and resizable.

**a. Draggability with `@dnd-kit`**

```typescript
// Simplified from src/features/flow-builder/components/TaskLane.tsx (inside TaskBox function)
import { useDraggable } from '@dnd-kit/core';
import { CSS } from '@dnd-kit/utilities';
// ... other imports

function TaskBox({ level4Id, index, task, pxPerDay, onLiveOffset, disableInteractions, ... }) {
  const { attributes, listeners, setNodeRef, transform, isDragging } = useDraggable({
    id: `task-${level4Id}-${index}`, // Unique ID for Dnd-kit
    disabled: (disableInteractions ?? false), // Disable if interactions are globally off
  });

  // Calculate position based on task's start time and drag transform
  const leftPx = task.start * pxPerDay;
  const translateX = transform ? (transform.x ?? 0) : 0; // Current drag offset

  // Inform parent about live offset during drag (e.g., for dependency line updates)
  useEffect(() => {
    if (!onLiveOffset) return;
    onLiveOffset(`task-${level4Id}-${index}`, isDragging ? translateX : 0);
  }, [transform?.x, isDragging, onLiveOffset, level4Id, index]);

  return (
    <div
      ref={setNodeRef} // Connects this div to the draggable system
      {...attributes}   // Standard Dnd-kit attributes for accessibility
      className={`absolute ... ${isDragging ? 'shadow-lg' : 'shadow-sm'}`}
      style={{
        left: leftPx,
        width: (task.end - task.start) * pxPerDay,
        // Apply the real-time drag translation
        transform: CSS.Translate.toString({ x: isDragging ? translateX : 0, y: 0, scaleX: 1, scaleY: 1 }),
        willChange: 'transform', // Performance optimization
      }}
    >
      <div
        className="absolute inset-0 cursor-grab active:cursor-grabbing"
        {...(disableInteractions ? ({} as any) : listeners)} // Attach drag listeners
      />
      {/* ... Task title, duration, menu, etc. ... */}
    </div>
  );
}
```
*   `useDraggable`: This hook from `@dnd-kit/core` is the magic behind dragging. It provides properties (`attributes`, `listeners`, `setNodeRef`, `transform`, `isDragging`) that we apply to our `TaskBox`.
*   `setNodeRef`: Links our `div` to the draggable system, so `@dnd-kit` knows what element to track.
*   `transform.x`: Gives us the live horizontal pixel offset as the user drags.
*   `CSS.Translate.toString`: A helper to apply the `transform` style property, moving the task visually.
*   `isDragging`: A boolean that tells us if the element is currently being dragged, allowing us to apply visual feedback (e.g., `shadow-lg`).
*   `onLiveOffset`: A callback that updates the parent component with the current drag position, crucial for features like drawing live dependency lines that follow the dragging task.

**b. Resizability**

The `TaskBox` also includes resize handles on its left and right edges.

```typescript
// Simplified from src/features/flow-builder/components/TaskLane.tsx (inside TaskBox function)
function TaskBox({ index, onStartResize, disableInteractions, ... }) {
  // ... draggable code ...

  return (
    <div /* ... task box structure ... */>
      {/* Left resize handle */}
      <div
        role="presentation"
        className="pointer-events-auto absolute left-0 top-0 h-full w-4 cursor-ew-resize"
        onPointerDown={(e) => onStartResize(index, 'left', e)} // Start resize on pointer down
      />
      {/* Right resize handle */}
      <div
        role="presentation"
        className="pointer-events-auto absolute right-0 top-0 h-full w-4 cursor-ew-resize"
        onPointerDown={(e) => onStartResize(index, 'right', e)} // Start resize on pointer down
      />
    </div>
  );
}
```
*   `onPointerDown`: When the user clicks and holds on these hidden `div` elements, the `onStartResize` callback is triggered. This callback in the parent `TaskLane` component then handles updating the `start` or `end` properties of the task in response to mouse movements, effectively resizing the box.

### 2. The `PhasePill`: Draggable Phases (`src/features/flow-builder/components/PhasePill.tsx`)

Similar to tasks, phases (represented by `PhasePill`) can also be dragged along the timeline.

```typescript
// Simplified from src/features/flow-builder/components/PhasePill.tsx
import { useDraggable } from '@dnd-kit/core';
import { CSS } from '@dnd-kit/utilities';
// ... other imports

export function PhasePill({ level3Id, index, phase, start, pxPerDay, snapDays, allowDrag, onLiveOffset, ... }) {
  const phaseDraggableId = `phase-${level3Id}-${index}`;
  const phaseHook = useDraggable({ 
    id: phaseDraggableId,
    disabled: !allowDrag // Disable if dragging is not allowed (e.g., zoomed out)
  });

  // Calculate base position
  const perDayPx = pxPerDay ?? 1;
  const leftPx = Math.max(0, (start * perDayPx));

  // Apply snap logic during drag
  let phaseTranslateX = phaseHook.transform ? phaseHook.transform.x : 0;
  if (snapDays && phaseHook.isDragging) {
    const desired = (start * perDayPx) + phaseTranslateX;
    const snappedDays = Math.round((desired / perDayPx) / snapDays) * snapDays;
    phaseTranslateX = (snappedDays * perDayPx) - (start * perDayPx);
  }

  // Update live offset for drawing vertical lines
  useEffect(() => {
    if (!onLiveOffset) return;
    const x = phaseHook.transform ? (phaseHook.transform.x ?? 0) : 0;
    onLiveOffset(phaseDraggableId, phaseHook.isDragging ? x : 0);
  }, [phaseHook.transform?.x, phaseHook.isDragging, onLiveOffset, phaseDraggableId]);

  return (
    <div
      ref={phaseHook.setNodeRef} // Connect to Dnd-kit for dragging
      {...phaseHook.attributes}
      {...(allowDrag ? phaseHook.listeners : {})} // Attach listeners only if drag is allowed
      className={`group/pill absolute select-none ${phaseHook.isDragging ? 'shadow-lg' : 'shadow-sm'}`}
      style={{ 
        left: leftPx, 
        top: 0, 
        width: (pxPerDay ?? 1), // Phase pill is usually 1 day wide
        height: rowHeight, 
        transform: CSS.Translate.toString({ x: phaseTranslateX, y: 0, scaleX: 1, scaleY: 1 }),
        cursor: allowDrag ? (phaseHook.isDragging ? 'grabbing' : 'grab') : 'default',
        zIndex: phaseHook.isDragging ? 30 : 10
      }}
    >
      {/* ... Phase title, deliverables, menu, etc. ... */}
    </div>
  );
}
```
*   The logic here is very similar to `TaskBox`, using `useDraggable` to enable dragging.
*   `snapDays`: This property ensures that the phase snaps to specific day intervals during dragging, making placement precise.
*   `onLiveOffset`: For phases, this is used to update the position of the vertical green line that marks the phase's start, ensuring it follows the pill during a drag.

### 3. The `TaskLane` and `Level3PhasesRow`: Orchestrating Tasks and Phases (`src/features/flow-builder/components/TaskLane.tsx`, `src/features/flow-builder/components/Level3PhasesRow.tsx`)

These components act as containers. `TaskLane` holds all `TaskBox` components for a specific role, while `Level3PhasesRow` holds `PhasePill` components for a specific team/group. They also provide mechanisms for adding new elements.

**a. Adding New Tasks/Phases**

```typescript
// Simplified from src/features/flow-builder/components/TaskLane.tsx
export function TaskLane({ level4Id, tasks, onAddTask, colWidth, hoverCol, isCellFree, ... }) {
  // ... other hooks and state ...

  return (
    <div ref={laneRef} className="col-span-60 relative group/l4lane" style={{ height: rowHeight }} /* ... mouse events ... */>
      {/* Hover skeleton to add a new task when no task covers the cell */}
      {hoverCol !== null && isCellFree(hoverCol) && (
        <div
          className="absolute inset-y-0 z-10"
          style={{ left: hoverCol * colWidth, width: colWidth }}
        >
          <button
            type="button"
            className="h-full w-full border-2 border-dashed border-gray-400/60 rounded-sm ..."
            onClick={() => onAddTask?.(hoverCol)} // Calls parent to add a task at `hoverCol`
          >
            Add Task
          </button>
        </div>
      )}
      {/* ... rendering existing TaskBoxes ... */}
    </div>
  );
}
```
*   `hoverCol` and `isCellFree`: The `TaskLane` tracks which grid cell the mouse is hovering over (`hoverCol`). If that cell is free (no other task occupies it), it displays an "Add Task" button.
*   `onClick={() => onAddTask?.(hoverCol)}`: Clicking this button triggers `onAddTask`, which is a callback passed from the parent. This callback then creates a new task in the UI state (and eventually saves it). The same pattern is used for `Level3PhasesRow` and `onAddPhase`.

### 4. The `FlowBuilderRow`: The Orchestrator (`src/features/flow-builder/components/FlowBuilderRow.tsx`)

This component is responsible for rendering an individual row in the hierarchical grid (Level 1, Level 2, Level 3, or Level 4). It decides whether to render a `TaskLane`, `Level3PhasesRow`, or just empty cells based on the row's type. It also handles the expansion/collapse of the hierarchy.

```typescript
// Simplified from src/features/flow-builder/components/FlowBuilderRow.tsx
export function FlowBuilderRow({ row, expandedLevel3, tasks, phases, pxPerDay, onSetTask, onAddTask, onToggleLevel3, ... }) {
  // ... other state and props ...

  const rowH = row.type === 'level4' ? LAYOUT_CONSTANTS.TASK_ROW_HEIGHT : /* ... */ ;

  return (
    <motion.div
      key={`${row.type}-${(row.data as any).id}`}
      animate={{ height: rowH }} // Animate row height on expand/collapse
      className={`grid ...`}
      style={{ gridTemplateColumns: `${LAYOUT_CONSTANTS.FIRST_COL_PX} repeat(${stepCount}, ${stepPx}px)` }} // Defines grid layout
    >
      {/* Sticky first column for hierarchy labels */}
      <div
        className="sticky left-0 z-[9999] border-r border-border px-4 h-full flex items-center ..."
        onClick={() => onToggleLevel3((row.data as any).id)} // Toggle expand/collapse
      >
        {/* ... Chevron icon for expand/collapse ... */}
        <span className="font-medium">{(row.data as any).title}</span>
      </div>

      {/* Right side cells: render TaskLane or Level3PhasesRow */}
      <div style={{ gridColumn: '2 / -1' }}>
        {row.type === 'level4' ? (
          <TaskLane
            level4Id={(row.data as any).id}
            tasks={tasks[(row.data as any).id] ?? []}
            setTask={(taskIndex, upd) => onSetTask((row.data as any).id, taskIndex, upd)}
            onAddTask={(startCol) => onAddTask((row.data as any).id, startCol)}
            pxPerDay={pxPerDay}
            // ... other props passed down ...
          />
        ) : row.type === 'level3' ? (
          <Level3PhasesRow
            level3Id={(row.data as any).id}
            items={phases[(row.data as any).id] ?? []}
            pxPerDay={pxPerDay}
            // ... other props passed down ...
          />
        ) : (
          <div className={`col-span-${stepCount}`} /> // Empty cells for Level 1 & 2
        )}
      </div>

      {/* ... Dialogs for adding/editing items (e.g., custom roles/teams) ... */}
    </motion.div>
  );
}
```
*   `gridTemplateColumns`: This CSS property is dynamically set to create the layout: a fixed-width sticky column on the left (for hierarchy labels) and many variable-width columns for the timeline content, scaling with `stepPx` (pixel width of each time unit).
*   `animate={{ height: rowH }}`: This uses `framer-motion` (a React animation library) to smoothly animate the height of rows when they are expanded or collapsed, enhancing the user experience.
*   `onToggleLevel3`: Clicking on a Level 3 row's sticky header calls this function, which updates the `expandedLevel3` state (likely managed by a parent component or Zustand), causing sub-rows to appear or disappear.

### 5. Layout Constants and Scroll Synchronization (`src/features/flow-builder/types.ts`, `src/features/flow-builder/hooks/useScrollSync.ts`)

For the Flow Builder to be truly effective, its visual layout needs to be precise and responsive.

**a. `LAYOUT_CONSTANTS`**

```typescript
// src/features/flow-builder/types.ts
export const LAYOUT_CONSTANTS = {
  TOTAL_COLS: 61,            // 1 fixed + 60 scrollable
  SCROLLABLE_COLS: 60,       // 60 days total timeline length
  COL_PX: 200,               // width of one scrollable column
  ROW_HEIGHT: 48,            // px; default height for L1/L2 rows
  TASK_ROW_HEIGHT: 80,       // px; height for L4 rows with task boxes
  PHASE_ROW_HEIGHT: 56,      // px; height for L3 rows (phases)
  FIRST_COL_PX: 240,         // width of the sticky first column
  MIN_TASK_WIDTH_COLS: 1 / 32, // minimum 15 minutes (8-hour workday)
} as const;
```
These constants define the foundational pixel dimensions and proportions of the grid, ensuring a consistent and controlled layout. `FIRST_COL_PX` is vital for the sticky left column.

**b. `useScrollSync` Hook**

```typescript
// Simplified from src/features/flow-builder/hooks/useScrollSync.ts
import { useEffect, useRef } from 'react';

export function useScrollSync() {
  const headerXRef = useRef<HTMLDivElement | null>(null); // Ref for the horizontal header
  const bodyXRef = useRef<HTMLDivElement | null>(null);   // Ref for the main scrollable body

  useEffect(() => {
    const header = headerXRef.current;
    const body = bodyXRef.current;
    if (!header || !body) return;
    
    let syncing = false; // Prevent infinite loops during sync
    
    const onHeaderScroll = () => { /* ... sync body.scrollLeft = header.scrollLeft ... */ };
    const onBodyScroll = () => { /* ... sync header.scrollLeft = body.scrollLeft ... */ };
    
    header.addEventListener("scroll", onHeaderScroll);
    body.addEventListener("scroll", onBodyScroll);
    
    return () => { /* ... remove event listeners ... */ };
  }, []);

  return { headerXRef, bodyXRef };
}
```
*   `useScrollSync` is a custom hook that ensures the horizontal scroll position of the header (which displays dates/time units) always matches the horizontal scroll position of the main content area (where tasks and phases are). This provides a seamless user experience, making it feel like one continuous scrollable area.
*   `useViewport` (in the same file) tracks the visible `left` scroll position and `width` of the scrollable area, which is important for calculations like centering elements or detecting if elements are off-screen.

## Conclusion

In this chapter, we've explored the **Flow Builder UI & Interactivity**, the dynamic heart of our `code_to_analyze` project. We learned how it transforms complex project data into an intuitive, interactive timeline, much like a digital whiteboard. We delved into the key concepts of hierarchical visuals, direct manipulation via drag-and-drop and resizing (using `@dnd-kit`), snap-to-grid logic, and responsive layout. We then examined the code for core components like `TaskBox`, `PhasePill`, and `FlowBuilderRow`, seeing how they enable dragging, resizing, adding new elements, and managing the overall visual structure and scroll synchronization.

This interactive frontend is seamlessly integrated with the backend services we discussed in previous chapters. But how do all these individual components and client-side states come together within the broader application? Next, we'll connect the dots by understanding the overarching architecture of our application in [Next.js App Router Architecture](07_next_js_app_router_architecture.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)