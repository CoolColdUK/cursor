---
name: Target Page Todo List
overview: Add a new target page with a todo list feature that includes search (with tag support), filtering, saved searches, and repeat functionality. The todos will be stored directly in Firebase Firestore at `/user/{uid}/target` with visual indication for expired done items.
todos:
  - id: create-schema
    content: Create Zod schemas for Target and Repeat objects with tags field (array of strings)
    status: completed
  - id: update-firestore-rules
    content: Update firestore.rules to allow read/write access to /user/{uid}/target collection
    status: completed
  - id: create-utility-functions
    content: Create utility functions for expiration checking and date calculations using dayjs
    status: completed
    dependencies:
      - create-schema
  - id: create-saved-searches-hook
    content: Create hook for managing saved searches in localStorage (useSavedSearches)
    status: completed
  - id: create-firebase-hooks
    content: Create Firebase hooks for CRUD operations (useTargets, useCreateTarget, useUpdateTarget, useDeleteTarget, useUntickExpiredTargets)
    status: completed
    dependencies:
      - create-schema
      - create-utility-functions
  - id: create-page-components
    content: Create TargetPage with search, saved search dropdown, switches, and untick expired button
    status: completed
    dependencies:
      - create-firebase-hooks
      - create-saved-searches-hook
  - id: create-list-components
    content: Create TargetList and TargetListItem components with expired done styling (50% opacity)
    status: completed
    dependencies:
      - create-firebase-hooks
  - id: create-form-component
    content: Create TargetForm with tag selection/creation (autocomplete with existing and new tags)
    status: completed
    dependencies:
      - create-firebase-hooks
  - id: add-route
    content: Add /target route to routeFeatures.ts
    status: completed
    dependencies:
      - create-page-components
---

# Target Page Todo List Implementation

## Overview

Add a new `/target` route with a todo list page that supports:

- Search by title, note, and tags
- Saved searches stored in localStorage with names
- Filtering by done/archived status
- Repeat functionality with visual expiration indication
- Tag management (add existing or new tags when creating/editing)
- Bulk untick expired done items

Todos are stored in Firestore at `/user/{uid}/target`. Expired done items are displayed with 50% opacity instead of being automatically unmarked.

## Implementation Steps

### 1. Data Schema & Validation

- **File**: `packages/app/src/schemas/targetSchema.ts` (new)
  - Create Zod schema for `Repeat` object with `unit` (enum: day, week, month, year), `number` (number), and `startDate` (Firestore Timestamp)
  - Create Zod schema for `Target` (todo) with `title`, `note`, `done` (Firestore Timestamp | null), `repeat` (Repeat | null), `status` (enum: active, archive), and `tags` (array of strings)
  - Export TypeScript types from schemas

### 2. Firebase Rules

- **File**: `firestore.rules`
  - Add rule for `/user/{uid}/target/{targetId}` allowing read/write if `request.auth.uid == uid`
  - Follow existing pattern from `/user/{uid}` rule

### 3. Saved Searches Hook

- **File**: `packages/app/src/hooks/target/useSavedSearches.ts` (new)
  - Create hook to manage saved searches in localStorage
  - Store array of `{ id: string, name: string, query: string }` objects
  - Functions: `saveSearch(name, query)`, `loadSearches()`, `deleteSearch(id)`, `loadSearch(id)`
  - Use localStorage key: `target_saved_searches_{uid}`

### 4. Firebase Hooks

- **File**: `packages/app/src/hooks/target/useTargets.ts` (new)

  - Create hook using Firestore `onSnapshot` to listen to `/user/{uid}/target` collection
  - Apply expiration checking: if `done` exists and `repeat` exists, check if expired (but don't auto-update)
  - Return filtered list based on search query (searches title, note, and tags), showDone, and showArchive switches
  - Include `isExpired` flag for each target
  - Handle loading and error states

- **File**: `packages/app/src/hooks/target/useCreateTarget.ts` (new)

  - Create hook for adding new todos using Firestore `addDoc`
  - Validate data with Zod schema before saving
  - Support tags array

- **File**: `packages/app/src/hooks/target/useUpdateTarget.ts` (new)

  - Create hook for updating todos using Firestore `updateDoc`
  - Handle marking as done (set `done` to Firestore Timestamp) and unmarking (set to null)
  - Handle status changes (active/archive)
  - Handle tag updates
  - Validate data with Zod schema

- **File**: `packages/app/src/hooks/target/useDeleteTarget.ts` (new)

  - Create hook for deleting todos using Firestore `deleteDoc`

- **File**: `packages/app/src/hooks/target/useUntickExpiredTargets.ts` (new)
  - Create hook to bulk untick all expired done items in the current filtered list
  - Takes array of target IDs and updates their `done` field to null
  - Use Firestore batch write for efficiency

### 5. Utility Functions

- **File**: `packages/app/src/utils/target/checkTargetExpired.ts` (new)

  - Function to check if a todo's `done` timestamp has expired based on repeat config
  - Use dayjs for date calculations
  - Return boolean indicating if expired
  - Formula: `currentTime > doneTime + (number * unit_duration)`

- **File**: `packages/app/src/utils/target/calculateNextDueDate.ts` (new)

  - Helper to calculate next due date based on repeat config and done timestamp

- **File**: `packages/app/src/utils/target/filterTargetsBySearch.ts` (new)
  - Function to filter targets by search query
  - Search in title, note, and tags (case-insensitive)
  - Return filtered array

### 6. Page Component

- **File**: `packages/app/src/pages/target/TargetPage.tsx` (new)
  - Main page component following pattern from `CoursesPage.tsx`
  - Use `ContentContainer` and `PageHeader`
  - Search bar with save button (use `SearchField` or Material UI `TextField`)
  - Dropdown/Select to load saved searches (populated with saved names)
  - Two `Switch` components for "Show Done" and "Show Archive"
  - Button to "Untick Expired" (only visible when there are expired done items)
  - Display filtered todo list below
  - Handle loading and error states
  - Integrate `useSavedSearches` hook

### 7. Todo List Components

- **File**: `packages/app/src/pages/target/TargetList.tsx` (new)

  - Component to render list of todos
  - Use Material UI `List` and `ListItem` components
  - Handle empty state
  - Pass `isExpired` prop to list items for styling

- **File**: `packages/app/src/pages/target/TargetListItem.tsx` (new)

  - Individual todo item component
  - Display title, note, tags (as chips), done checkbox, repeat indicator
  - Show actions: toggle done, edit, delete, archive/unarchive
  - Apply expiration styling: if `isExpired` and `done` exists, show checkbox with 50% opacity
  - Use Material UI `Chip` for tags

- **File**: `packages/app/src/pages/target/TargetForm.tsx` (new)
  - Form component for creating/editing todos
  - Fields: title (required), note (optional), tags (autocomplete), repeat config (optional), status
  - Use Material UI `Dialog`, `TextField`, `Autocomplete` (for tags), `Select`, `Switch`
  - Tag autocomplete: show existing tags from all targets, allow creating new tags
  - Validate with Zod schema

### 8. Route Configuration

- **File**: `packages/app/src/config/routeFeatures.ts`
  - Add import for `TargetPage`
  - Add route entry: `{ path: '/target', component: TargetPage }`

### 9. Expiration Display Logic

- **Visual Indication**: Expired done items are displayed with 50% opacity on the checkbox/checkmark
- **No Auto-Update**: Expired items keep their `done` timestamp in Firestore, only displayed differently
- **Bulk Untick**: "Untick Expired" button calls `useUntickExpiredTargets` to clear `done` field for all expired items in current search results

## Technical Details

### Repeat Calculation Logic

- When a todo is marked done at time `T` with repeat config `{ unit: 'day', number: 1, startDate: S }`:
  - Calculate expiration: `T + (number * unit_duration)`
  - If current time > expiration, mark as expired (for display purposes only)
  - Unit durations: day = 1 day, week = 7 days, month = 1 month, year = 1 year
  - Expired items keep their `done` timestamp in Firestore but are displayed with 50% opacity
  - User can manually untick expired items using the "Untick Expired" button

### Data Structure

```typescript
interface Repeat {
  unit: "day" | "week" | "month" | "year";
  number: number;
  startDate: Timestamp; // Firestore Timestamp
}

interface Target {
  title: string;
  note?: string;
  done: Timestamp | null; // Firestore Timestamp when done, null otherwise
  repeat: Repeat | null;
  status: "active" | "archive";
  tags: string[]; // Array of tag strings
}

interface SavedSearch {
  id: string;
  name: string;
  query: string;
}
```

### Firestore Path

- Collection: `/user/{uid}/target`
- Documents: Each todo is a document with auto-generated ID

## Files to Create/Modify

**New Files:**

- `packages/app/src/schemas/targetSchema.ts`
- `packages/app/src/hooks/target/useSavedSearches.ts`
- `packages/app/src/hooks/target/useTargets.ts`
- `packages/app/src/hooks/target/useCreateTarget.ts`
- `packages/app/src/hooks/target/useUpdateTarget.ts`
- `packages/app/src/hooks/target/useDeleteTarget.ts`
- `packages/app/src/hooks/target/useUntickExpiredTargets.ts`
- `packages/app/src/utils/target/checkTargetExpired.ts`
- `packages/app/src/utils/target/calculateNextDueDate.ts`
- `packages/app/src/utils/target/filterTargetsBySearch.ts`
- `packages/app/src/pages/target/TargetPage.tsx`
- `packages/app/src/pages/target/TargetList.tsx`
- `packages/app/src/pages/target/TargetListItem.tsx`
- `packages/app/src/pages/target/TargetForm.tsx`

**Modified Files:**

- `firestore.rules` - Add target collection rules
- `packages/app/src/config/routeFeatures.ts` - Add /target route

## Key Features

### Tags Support

- Each target can have multiple tags (array of strings)
- Search box searches in title, note, and tags
- When creating/editing targets, use Material UI Autocomplete to:
  - Show existing tags from all targets
  - Allow creating new tags on the fly

### Saved Searches

- Search queries can be saved with a custom name
- Saved searches stored in localStorage (key: `target_saved_searches_{uid}`)
- Dropdown/Select component to load saved searches by name
- Each saved search has: `id`, `name`, and `query`

### Expiration Display

- Expired done items are NOT automatically unmarked in Firestore
- Visual indication: expired done items show checkbox/checkmark with 50% opacity
- "Untick Expired" button appears when there are expired done items in current search
- Button bulk-unticks all expired done items in the current filtered results

### Search & Filtering

- Search bar searches across title, note, and tags (case-insensitive)
- "Show Done" switch to filter done items
- "Show Archive" switch to filter archived items
- Filters work in combination with search query
