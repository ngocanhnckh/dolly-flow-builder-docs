# Chapter 3: API Endpoints for Data Management

Welcome back, aspiring developer! In our last chapter, [Drizzle ORM & Database Access](02_drizzle_orm___database_access_.md), we learned how our application speaks to the database using Drizzle ORM – like a universal remote control. We explored how to fetch, add, update, and delete our project's "LEGO bricks" (data records) in the database.

But there's still a missing piece: how does the *frontend* (the part of the application you see and interact with, like buttons, forms, and lists) actually *tell* the backend to perform these database operations? How does your browser ask the server for "all master tasks" or tell it "to create a new deliverable"?

This is where **API Endpoints** come into play!

## What Problem Do API Endpoints Solve? The "Waiter" for Your App

Imagine you're at a restaurant. You don't go into the kitchen (the database) and cook your own food. Instead, you tell the waiter (the **API**) what you want from the menu. The waiter then communicates with the kitchen, gets your order prepared, and brings it back to you.

In our application, the **frontend** (your web browser running the `code_to_analyze` app) is like the customer. The **backend** (our server, which talks to the database using Drizzle) is like the kitchen. **API Endpoints** are our "waiters" and the "menu" that allow the frontend and backend to communicate.

They are specific web addresses (URLs) that the frontend uses to request and send data to the backend. They are organized to handle different types of data, such as master tasks, phases, products, and template-specific flows. Each endpoint performs a specific action like getting a list, creating a new item, or updating an existing one.

### The Post Office Analogy

Think of these API Endpoints as the different counter windows at a post office:

*   **Window 1: "Get Master Tasks" (`/api/master/tasks`)**
    *   You go here to get a list of all standard, reusable tasks.
*   **Window 2: "Create New Deliverable" (`/api/master/deliverables`)**
    *   You go here to submit information to create a brand new deliverable in the system.
*   **Window 3: "Update Project Task" (`/api/tux/tasks/[taskId]`)**
    *   You go here to change details for a specific task within a particular project.

Each "window" (endpoint) has a specific purpose and knows how to handle certain types of requests.

## Key Concepts of API Endpoints

1.  **URL (Uniform Resource Locator):** This is the web address of the endpoint. Just like a website has a URL (e.g., `google.com`), our API endpoints have URLs (e.g., `/api/master/tasks`).

2.  **HTTP Method:** This tells the endpoint *what kind of action* you want to perform. The most common ones are:
    *   **GET:** Request data (like asking for the menu).
    *   **POST:** Create new data (like placing a new order).
    *   **PUT/PATCH:** Update existing data (like changing your order details).
    *   **DELETE:** Remove data (like canceling an order).

3.  **Request Body:** For POST, PUT, or PATCH requests, you often need to send data along with your request. This data is put into the "request body" (like filling out an order form). It's usually in JSON format.

4.  **Response:** After processing your request, the server sends back a "response." This might be the data you asked for, a confirmation message, or an error message.

## Our Central Use Case: Managing Project Data via API

Let's look at how our `code_to_analyze` project uses these endpoints to manage data, building on what we learned about the data model in [Chapter 1: Relational Flow Builder Data Model](01_relational_flow_builder_data_model_.md) and database access in [Chapter 2: Drizzle ORM & Database Access](02_drizzle_orm___database_access_.md).

### 1. Getting All Master Tasks (Using a `GET` Request)

**Scenario:** The Flow Builder UI needs to display a list of all available, reusable "Master Tasks" so you can pick them for your project.

*   **Endpoint:** `/api/master/tasks`
*   **HTTP Method:** `GET`
*   **What it does:** Asks the server for all entries in the `tuxMasterTasks` table (and their related phases/teams).
*   **Example Frontend Request (conceptual):**

    ```javascript
    // Imagine this is in your web browser's code
    async function fetchMasterTasks() {
      const response = await fetch('/api/master/tasks'); // Make the GET request
      const data = await response.json(); // Parse the JSON response
      console.log(data.data); // This would be the list of tasks
    }
    fetchMasterTasks();
    ```

*   **Example Server Response (simplified):**

    ```json
    {
      "success": true,
      "data": [
        {
          "id": "task_1",
          "name": "Initial Project Setup",
          "purpose": "Set up environment",
          "phases": [{ "id": "phase_a", "name": "Planning" }],
          "teams": [{ "id": "team_dev", "name": "Development Team" }]
        },
        {
          "id": "task_2",
          "name": "Code Review",
          "purpose": "Ensure code quality",
          "phases": [{ "id": "phase_b", "name": "Execution" }],
          "teams": [{ "id": "team_qa", "name": "QA Team" }]
        }
      ],
      "count": 2,
      "message": "Master tasks retrieved successfully"
    }
    ```

### 2. Creating a New Master Deliverable (Using a `POST` Request)

**Scenario:** You want to add a new, reusable "Deliverable" (like "User Story Document") to the master catalog.

*   **Endpoint:** `/api/master/deliverables`
*   **HTTP Method:** `POST`
*   **What it does:** Sends data to the server to create a new entry in the `tuxMasterDeliverables` table.
*   **Example Frontend Request (conceptual):**

    ```javascript
    // Imagine this is in your web browser's code
    async function createDeliverable() {
      const newDeliverableData = {
        name: "User Story Document",
        category: "Documentation"
      };
      const response = await fetch('/api/master/deliverables', {
        method: 'POST', // Specify the POST method
        headers: { 'Content-Type': 'application/json' }, // Tell the server we're sending JSON
        body: JSON.stringify(newDeliverableData) // Convert our data to a JSON string
      });
      const data = await response.json();
      console.log(data.data); // The newly created deliverable
    }
    createDeliverable();
    ```

*   **Example Server Response (simplified):**

    ```json
    {
      "success": true,
      "data": {
        "id": "deliv_1700000000_abcde",
        "name": "User Story Document",
        "category": "Documentation",
        "defaultDoneStatus": false,
        "isActive": true
      },
      "message": "Master deliverable created successfully"
    }
    ```

### 3. Updating a Specific Project Task (Using a `PATCH` Request)

**Scenario:** In your project's flow, you want to assign a specific role to a task or update its outcomes. Remember the "template-specific instances" from Chapter 1? This is where we update one of those instances.

*   **Endpoint:** `/api/tux/tasks/[taskId]` (where `[taskId]` is the unique ID of the specific task in your project, e.g., `/api/tux/tasks/flow_abc_task_xyz`)
*   **HTTP Method:** `PATCH`
*   **What it does:** Updates fields in the `tuxFlowTasks` table (for template-specific details) and potentially the `tuxTasks` table (for master-task details like outcomes).
*   **Example Frontend Request (conceptual):**

    ```javascript
    // Imagine this is in your web browser's code
    async function updateProjectTask() {
      const taskIdToUpdate = "flow_abc_task_xyz"; // A specific task instance in a flow
      const updateData = {
        allocatedRole: "engineer_role_id_123", // Assign this role
        outcome: "Fully reviewed and approved design" // Update master task's outcome
      };
      const response = await fetch(`/api/tux/tasks/${taskIdToUpdate}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(updateData)
      });
      const data = await response.json();
      console.log(data); // { success: true } or an error
    }
    updateProjectTask();
    ```

*   **Example Server Response:**
    ```json
    { "success": true }
    ```

## Under the Hood: How API Endpoints Work in Our Project

Our project uses Next.js, which has a powerful feature called "App Router" for creating API endpoints. In Next.js, API endpoints are defined in special files named `route.ts` (or `.js`) inside the `src/app/api/` directory.

When the frontend makes a request to a URL like `/api/master/tasks`, Next.js looks for `src/app/api/master/tasks/route.ts` and runs the function inside it that matches the HTTP method (e.g., `GET`, `POST`, `PATCH`).

Here's a simplified view of the flow:

```mermaid
sequenceDiagram
    participant Frontend as Web Browser (Your App UI)
    participant Endpoint as API Endpoint (Next.js `route.ts`)
    participant Drizzle as Drizzle ORM (Chapter 2)
    participant Database as PostgreSQL Database (Chapter 1)

    Frontend->>Endpoint: HTTP Request (e.g., GET /api/master/tasks)
    Endpoint->>Drizzle: Call Drizzle methods (e.g., `db.select().from(tuxMasterTasks)`)
    Drizzle->>Database: SQL Query (e.g., `SELECT * FROM tux_master_tasks;`)
    Database-->>Drizzle: Raw data from tables
    Drizzle-->>Endpoint: Type-safe JavaScript objects
    Endpoint->>Endpoint: Process data, add relations, format response
    Endpoint-->>Frontend: HTTP Response (JSON data or status)
```

Now let's look at simplified code examples of how these `route.ts` files handle the requests.

### 1. `GET /api/master/tasks` - Fetching Master Tasks

This endpoint (`src/app/api/master/tasks/route.ts`) handles fetching all active master tasks. Notice how it uses the `db` object (our Drizzle ORM client from Chapter 2) to interact with the database.

```typescript
// src/app/api/master/tasks/route.ts (simplified)
import { NextResponse } from 'next/server';
import { db } from '@/lib/db'; // Our Drizzle database client
import { tuxMasterTasks, tuxTaskPhase, tuxPhases } from '@/lib/db/schema';
import { eq } from 'drizzle-orm';

export async function GET() { // This function runs for GET requests
  try {
    // 1. Fetch all master tasks
    const tasks = await db.select().from(tuxMasterTasks).where(eq(tuxMasterTasks.isActive, true));

    // 2. Fetch relationships (e.g., which phases a task belongs to)
    const taskPhaseLinks = await db
      .select({ taskId: tuxTaskPhase.taskId, phaseName: tuxPhases.name })
      .from(tuxTaskPhase)
      .leftJoin(tuxPhases, eq(tuxTaskPhase.phaseId, tuxPhases.id));

    // 3. Process data: Combine tasks with their phase names
    const tasksWithRelations = tasks.map(task => ({
      ...task,
      phases: taskPhaseLinks
        .filter(link => link.taskId === task.id)
        .map(link => ({ name: link.phaseName || 'Unnamed Phase' }))
    }));

    // 4. Send back a JSON response
    return NextResponse.json({ success: true, data: tasksWithRelations });

  } catch (error) {
    console.error('Error fetching master tasks:', error);
    return NextResponse.json( // Send an error response
      { success: false, error: 'Failed to fetch master tasks' },
      { status: 500 } // HTTP status code for server error
    );
  }
}
```
*   `export async function GET()`: This is the function Next.js calls when a `GET` request comes to this endpoint.
*   `db.select().from(tuxMasterTasks)...`: Uses Drizzle (from Chapter 2) to get data from the database.
*   `leftJoin(...)`: Helps fetch related data, just like we learned in Chapter 2.
*   `tasks.map(...)`: The server processes the raw database results to add the `phases` directly into each task object, making it easier for the frontend to use.
*   `NextResponse.json(...)`: This is how our server sends back the data (or an error) as a JSON response to the frontend.

### 2. `POST /api/master/deliverables` - Creating a New Deliverable

This endpoint (`src/app/api/master/deliverables/route.ts`) handles creating new master deliverables.

```typescript
// src/app/api/master/deliverables/route.ts (simplified)
import { NextRequest, NextResponse } from 'next/server';
import { db } from '@/lib/db';
import { tuxMasterDeliverables } from '@/lib/db/schema';

export async function POST(request: NextRequest) { // This function runs for POST requests
  try {
    const body = await request.json(); // Get the data sent by the frontend
    const { name, category } = body;

    if (!name?.trim()) { // Basic validation
      return NextResponse.json({ error: 'Deliverable name is required' }, { status: 400 });
    }

    // Generate a unique ID for the new deliverable
    const deliverableId = `deliv_${Date.now()}_${Math.random().toString(36).slice(2, 11)}`;
    
    // Insert the new deliverable into the database
    const [newDeliverable] = await db.insert(tuxMasterDeliverables).values({
      id: deliverableId,
      name: name.trim(),
      category: category?.trim() || null,
      isActive: true
    }).returning(); // Get the newly inserted row back

    return NextResponse.json({ success: true, data: newDeliverable }, { status: 201 }); // 201 means "Created"

  } catch (error) {
    console.error('Error creating master deliverable:', error);
    return NextResponse.json(
      { success: false, error: 'Failed to create master deliverable' },
      { status: 500 }
    );
  }
}
```
*   `POST(request: NextRequest)`: This function handles `POST` requests. `request` contains details about the incoming request, including its body.
*   `await request.json()`: Reads the JSON data sent from the frontend.
*   `if (!name?.trim())`: Performs basic validation to ensure necessary data is present.
*   `db.insert(tuxMasterDeliverables).values(...).returning()`: Uses Drizzle to add a new record to the database and get the created record back.
*   `status: 201`: This HTTP status code tells the frontend that the resource was successfully created.

### 3. `PATCH /api/tux/tasks/[taskId]` - Updating a Project Task

This endpoint (`src/app/api/tux/tasks/[taskId]/route.ts`) handles updates for specific tasks within a flow. It's a great example of updating both the "template-specific instance" and potentially its "master definition."

```typescript
// src/app/api/tux/tasks/[taskId]/route.ts (simplified)
import { db } from '@/lib/db';
import { tuxFlowTasks, tuxTasks } from '@/lib/db/schema';
import { eq } from 'drizzle-orm';
import { NextRequest, NextResponse } from 'next/server';
import { z } from 'zod'; // Zod is used for robust data validation

// Define what the update request body should look like
const updateTaskSchema = z.object({
  outcome: z.string().optional().nullable(),
  allocatedRole: z.string().optional().nullable(),
  masterTaskId: z.string().optional().nullable(),
});

export async function PATCH(
  req: NextRequest,
  { params }: { params: { taskId: string } } // Get dynamic 'taskId' from the URL
) {
  try {
    const { taskId } = params; // Extract the specific task ID
    const body = await req.json();
    const parsed = updateTaskSchema.safeParse(body); // Validate the request body

    if (!parsed.success) { // If validation fails
      return NextResponse.json({ error: 'Invalid request body' }, { status: 400 });
    }

    const { outcome, allocatedRole, masterTaskId } = parsed.data;

    // 1. Update template-specific fields (e.g., allocated role for THIS task instance)
    await db.update(tuxFlowTasks).set({
      allocatedRole: allocatedRole ?? null,
    }).where(eq(tuxFlowTasks.id, taskId));

    // 2. If a master task ID is provided, update the master task's outcome
    if (masterTaskId && outcome !== undefined) {
      await db.update(tuxTasks).set({
        outcome: outcome ?? null,
      }).where(eq(tuxTasks.id, masterTaskId));
    }

    return NextResponse.json({ success: true });
  } catch (error) {
    console.error('Error updating task:', error);
    return NextResponse.json({ success: false, error: 'Failed to update task' }, { status: 500 });
  }
}
```
*   `{ params }: { params: { taskId: string } }`: This is how Next.js lets us access dynamic parts of the URL, like `[taskId]`.
*   `z.object(...)` and `updateTaskSchema.safeParse(body)`: This uses a library called Zod to define and validate the expected structure of the incoming data. If the data doesn't match the schema, it automatically returns an error, preventing bad data from reaching our database.
*   `db.update(tuxFlowTasks).set(...).where(...)`: Updates the specific task instance in the project.
*   `if (masterTaskId && outcome !== undefined) { ... }`: This demonstrates the power of our relational model! If the frontend requests to update the *outcome*, and this task instance is linked to a *master task*, we update the `outcome` in the `tuxTasks` (master) table. This means the change could potentially affect other project instances linked to the same master task's outcome.

### 4. `PUT /api/tux/flows/[flowId]/context` - Updating Flow Context

This endpoint (`src/app/api/tux/flows/[flowId]/context/route.ts`) handles updating the `contextId` for a specific project flow.

```typescript
// src/app/api/tux/flows/[flowId]/context/route.ts (simplified)
import { NextRequest, NextResponse } from 'next/server';
import { z } from 'zod';
import { db } from '@/lib/db';
import { tuxFlows } from '@/lib/db/schema';
import { eq } from 'drizzle-orm';

const Body = z.object({ contextId: z.string().min(1).nullable() }); // Expects a contextId string or null

export async function PUT(
  request: NextRequest,
  { params }: { params: { flowId: string } } // Get dynamic 'flowId' from the URL
) {
  try {
    const { flowId: id } = params; // Extract the specific flow ID
    const json = await request.json();
    const parsed = Body.safeParse(json); // Validate the request body

    if (!parsed.success) {
      return NextResponse.json({ error: 'Validation error' }, { status: 400 });
    }
    
    // Update the specific flow's contextId
    const [row] = await db
      .update(tuxFlows)
      .set({ contextId: parsed.data.contextId ?? null, updatedAt: new Date().toISOString() })
      .where(eq(tuxFlows.id, id))
      .returning(); // Return the updated row

    if (!row) return NextResponse.json({ error: 'Flow not found' }, { status: 404 }); // 404 means "Not Found"
    
    return NextResponse.json({ success: true, data: row });
  } catch (error) {
    console.error('Error setting template context:', error);
    return NextResponse.json({ success: false, error: 'Failed to set context' }, { status: 500 });
  }
}
```
*   `PUT(request: NextRequest, { params }: { params: { flowId: string } })`: Handles `PUT` requests, expecting a `flowId` in the URL.
*   `Body = z.object({ contextId: z.string().min(1).nullable() })`: Validates that the request body contains a `contextId` which is either a non-empty string or `null`.
*   `db.update(tuxFlows).set(...).where(...).returning()`: Updates the `contextId` for the specific flow.
*   `if (!row) return NextResponse.json({ error: 'Flow not found' }, { status: 404 });`: If `db.update` doesn't return a row, it means the `flowId` didn't match any existing flow, so a "Not Found" error is returned.

## Conclusion

In this chapter, we've demystified **API Endpoints for Data Management**. We learned that these are the specific "counter windows" or "waiters" that allow our frontend to communicate with the backend. We explored different HTTP methods (`GET`, `POST`, `PATCH`, `PUT`) and saw how our project uses these to fetch master data, create new items, and update specific instances of data within project flows. We also glimpsed into how Next.js `route.ts` files use Drizzle ORM to perform these operations, acting as the crucial bridge between what you see in the browser and the data stored in the database.

Now that we understand how the frontend talks to the backend, let's turn our attention to how the frontend *itself* is built. In the next chapter, we'll explore the [Shadcn-UI Component System](04_shadcn_ui_component_system_.md) and see how our application creates its beautiful and functional user interface!

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)