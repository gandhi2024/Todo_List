# TaskMaster – To-Do List App

A simple yet elegant task management web application that allows users to add, delete, edit, and manage daily tasks efficiently. All tasks are saved to your browser's local storage, so your data persists between sessions.

## Features

✨ **Core Functionality:**
- ➕ Add new tasks easily
- ✏️ Edit existing tasks
- ❌ Delete tasks with confirmation
- ✅ Mark tasks as completed/pending
- 📊 View real-time task statistics
- 🎯 Filter tasks by status (All, Pending, Completed)
- 💾 Automatic local storage persistence
- 📱 Fully responsive design

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with Flexbox and gradients
- **JavaScript (ES6)** - Dynamic functionality and DOM manipulation
- **Local Storage API** - Data persistence in the browser
- **Font Awesome 6.4.0** - Icon library

## Getting Started

### Installation

1. Clone or download this project to your local machine
2. Open `index.html` in a modern web browser

**That's it!** No build process, no dependencies to install. It's a static HTML/CSS/JS application.

### Usage

1. **Add a Task:** Type your task in the input field and click "Add Task" or press Enter
2. **Complete a Task:** Check the checkbox next to a task to mark it as completed
3. **Edit a Task:** Click the edit icon (pencil) to modify the task text
4. **Delete a Task:** Click the delete icon (trash) to remove a task
5. **Filter Tasks:** Use the filter buttons to view All Tasks, Pending tasks, or Completed tasks
6. **View Statistics:** See total, pending, and completed task counts in real-time

## Project Structure

```
Todo_List/
├── index.html      # Main application file (HTML, CSS, and JavaScript)
└── README.md       # This file
```

## How It Works

### Local Storage
All tasks are automatically saved to browser local storage with the key `taskmaster-tasks`. The app loads tasks on startup, so your to-do list persists even after closing and reopening the browser.

### Task Object Structure
Each task is stored as an object with the following properties:
```javascript
{
  id: 1707304800000,        // Unique timestamp identifier
  text: "Sample task",      // Task description
  completed: false,         // Completion status
  date: "Feb 7, 2026"       // Creation date
}
```

### State Management
- Tasks are stored in memory as an array and persisted to localStorage
- Filter preferences are also saved to localStorage
- Statistics update in real-time as tasks are modified

## Browser Compatibility

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Opera 76+

The application requires:
- ES6 JavaScript support
- Local Storage API support
- CSS Grid and Flexbox support

## Features in Detail

### Adding Tasks
- Input validation ensures empty tasks cannot be added
- Tasks are assigned a unique ID based on their creation timestamp
- The creation date is automatically recorded

### Task Filtering
Three filter options are available:
- **All Tasks** - Shows all tasks regardless of status
- **Pending** - Shows only incomplete tasks
- **Completed** - Shows only finished tasks

The selected filter is saved and restored on page reload.

### Task Statistics
Real-time stats display:
- **Total Tasks** - Count of all tasks
- **Pending Tasks** - Count of incomplete tasks
- **Completed Tasks** - Count of finished tasks

### Responsive Design
The application is fully responsive and works seamlessly on:
- Desktop computers
- Tablets
- Mobile phones

The layout adapts at 768px breakpoint for optimal mobile experience.

## Customization

You can easily customize the appearance by modifying the CSS variables and classes in the `<style>` section:
- Primary color: `#6a11cb` (purple)
- Secondary color: `#2575fc` (blue)
- Success color: `#4CAF50` (green)
- Danger color: `#f44336` (red)

## Future Enhancements

Potential features for future versions:
- 🔄 Drag and drop task reordering
- 📁 Task categories/tags
- ⏰ Task due dates and reminders
- 🎨 Multiple theme options
- 📤 Export/Import tasks as JSON
- 🌙 Dark mode
- 🔔 Browser notifications

## Notes

- Tasks are stored in your browser's local storage (not on a server)
- Clearing browser data will delete all stored tasks
- Each browser/device has its own separate task list
- No personal data is transmitted to any server

## License

This project is free to use and modify for personal and educational purposes.

## Author

Created May 2025 | Updated February 2026
