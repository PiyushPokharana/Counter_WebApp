# Tally Counter Application - 2 Phase Development Plan

## Phase 1: Core Functionality & Persistence (MVP)
**Goal:** Build a fully functional counter app with all essential features and data persistence.

### 1.1 HTML Structure & Layout
- Create semantic HTML with sections for:
  - Header with app title
  - Task input area (input field + Add button)
  - Task container/grid for displaying task cards
  - Footer with export/import buttons
- Establish responsive card-based layout using CSS Grid/Flexbox

### 1.2 Core JavaScript Functionality
- **Task Management:**
  - Add new task with input validation
  - Increment (+) and decrement (-) counters
  - Delete task functionality
  - Display task count/list dynamically

- **State Management:**
  - Maintain in-memory task array with structure: `{id, name, count}`
  - Update UI reactively when state changes

### 1.3 localStorage Persistence
- Save tasks to localStorage after every state change
- Load tasks from localStorage on page load
- Handle edge cases (empty storage, corrupted data)

### 1.4 Basic Styling
- Implement clean, modern UI with soft color palette
- Create responsive card design for each task
- Style buttons, input fields, and layout for mobile/desktop
- Ensure readable typography and clear visual hierarchy

**Deliverable:** Fully functional single HTML file with working counter, persistence, and basic design.

---

## Phase 2: Data Import/Export & Polish
**Goal:** Add import/export capabilities, refine UX, and optimize presentation.

### 2.1 Export Functionality
- Create "Export" button that downloads current tasks as `.json` file
- JSON format: `{tasks: [{id, name, count}, ...]}`
- Use browser's download API (Blob + URL.createObjectURL)

### 2.2 Import Functionality
- Create file input for uploading `.json` files
- Parse and validate imported JSON structure
- Implement merge logic:
  - **Duplicate Task Logic:** If imported task name matches existing task, add counts together
  - **New Task Logic:** If imported task doesn't exist, add it to the list
  - Preserve existing data (no replacement)

### 2.3 User Experience Enhancements
- Add success/error notifications for import operations
- Disable buttons during file operations
- Add confirmation dialogs for destructive actions (if needed)
- Improve button styling and visual feedback

### 2.4 Advanced Styling & Responsiveness
- Fine-tune responsive breakpoints for mobile/tablet/desktop
- Add hover/active states for better interactivity
- Optimize spacing, padding, and alignment
- Implement subtle animations/transitions where appropriate
- Ensure accessibility (ARIA labels, keyboard navigation)

### 2.5 Edge Cases & Testing
- Handle corrupted JSON during import
- Test localStorage limits
- Verify merge logic with duplicate names
- Test across different browsers/devices

**Deliverable:** Production-ready single HTML file with complete feature set and polished UX.

---

## Technology Stack
- **Language:** Vanilla HTML5, CSS3, JavaScript (ES6+)
- **Storage:** browser localStorage API
- **File Handling:** File API (Blob, FileReader, download)
- **Layout:** CSS Flexbox/Grid
- **No dependencies required**

## Success Criteria
✅ All tasks persist across browser refreshes  
✅ Import/Export functionality works correctly  
✅ Merge logic handles duplicates intelligently  
✅ Mobile-responsive design  
✅ Clean, modern UI with soft color palette  
✅ No console errors
