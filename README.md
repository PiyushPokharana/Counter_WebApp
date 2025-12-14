# Tally Counter

A simple, clean, and modern web-based counter application for tracking anything you want.

## Features

- 📊 **Task Creation**: Add multiple tasks to track simultaneously
- ➕➖ **Counter Controls**: Increment and decrement counts with one click
- 🗑️ **Delete Tasks**: Remove tasks you no longer need
- 💾 **Auto-Save**: All data persists using browser localStorage
- 📥 **Export**: Download your task list as a JSON file
- 📤 **Import**: Upload JSON files with smart merge logic
  - New tasks are added to your list
  - Duplicate tasks have their counts combined
- 📱 **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- 🎨 **Modern UI**: Clean design with soft color palette and smooth animations

## Getting Started

1. Open `index.html` in your web browser
2. Enter a task name and click "Add" to create a new task
3. Use the "+" and "−" buttons to increment/decrement counts
4. Use "Delete" to remove a task
5. Your data is automatically saved to browser storage

## Export & Import

### Export Tasks
Click the "📥 Export" button to download your current task list as a `.json` file.

### Import Tasks
Click the "📤 Import" button to upload a previously exported JSON file. The app will:
- Add any new tasks from the file
- Merge counts for tasks with matching names

## Technical Stack

- **HTML5** - Semantic structure
- **CSS3** - Responsive layout with Flexbox/Grid
- **Vanilla JavaScript** - No dependencies required
- **localStorage API** - Client-side data persistence

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge).

## License

MIT
