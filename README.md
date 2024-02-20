# Task Management Application

A modern, responsive task management application built with Vue 3, featuring task creation, editing, search, and filtering capabilities. The application uses local storage for data persistence and provides an intuitive user interface with Tailwind CSS.

## Features

- ✅ **Task Creation**: Create new tasks with title, description, deadline, and status
- 🔍 **Search**: Search tasks by title in real-time
- 🎯 **Filter by Status**: Filter tasks by completion status (Completed/Ongoing)
- 📅 **Filter by Deadline**: Filter tasks by deadline date
- ✏️ **Edit Tasks**: Update existing tasks with a simple click
- 💾 **Local Storage**: All tasks are persisted in browser local storage
- 📱 **Responsive Design**: Mobile-friendly interface built with Tailwind CSS
- 🎨 **Modern UI**: Beautiful gradient design with smooth transitions

## Tech Stack

- **Vue 3** - Progressive JavaScript framework
- **Vite** - Next-generation frontend build tool
- **Vue Router** - Official router for Vue.js
- **Pinia** - State management for Vue
- **Tailwind CSS** - Utility-first CSS framework
- **Axios** - HTTP client (included in dependencies)
- **vue-draggable** - Drag and drop functionality support

## Prerequisites

- Node.js (v16 or higher recommended)
- npm or yarn package manager

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd task
```

2. Install dependencies:
```bash
npm install
```

## Available Scripts

### Development
Start the development server with hot-reload:
```bash
npm run dev
```
The application will be available at `http://localhost:5173` (or the next available port).

### Build
Build the application for production:
```bash
npm run build
```
The production-ready files will be in the `dist/` directory.

### Preview
Preview the production build locally:
```bash
npm run preview
```

### Build CSS
Build Tailwind CSS styles:
```bash
npm run build-css
```

## Project Structure

```
task/
├── public/                 # Static assets
│   └── favicon.png
├── src/
│   ├── assets/            # Images, fonts, etc.
│   ├── components/        # Vue components
│   │   ├── Home.vue       # Main home page component
│   │   ├── SideBar.vue    # Sidebar navigation component
│   │   ├── TaskCreationForm.vue  # Task creation/edit form
│   │   └── TaskListing.vue       # Task list display component
│   ├── router/
│   │   └── index.js       # Vue Router configuration
│   ├── stores/
│   │   └── store.js       # Pinia store for state management
│   ├── App.vue            # Root component
│   └── main.js            # Application entry point
├── index.html             # HTML template
├── package.json           # Project dependencies and scripts
├── tailwind.config.js     # Tailwind CSS configuration
└── vite.config.js         # Vite configuration
```

## Usage

### Creating a Task

1. Click the "Create Task" button on the home page
2. Fill in the required fields:
   - **Title**: Task name
   - **Description**: Detailed task description
   - **Deadline**: Due date (must be today or future)
   - **Status**: Select "Completed" or "Ongoing"
3. Click "Submit" to save the task
4. Tasks are automatically saved to local storage

### Searching Tasks

- Use the search bar at the top of the page
- Type the task title and press Enter or click the search button
- Results are filtered in real-time

### Filtering Tasks

- **By Status**: Select a status from the "Filter (by Status)" dropdown
- **By Deadline**: Select a date from the "Filter (by Deadline)" date picker

### Editing Tasks

- Click the edit icon (pencil) on any task card
- The task form will open with pre-filled values
- Modify the fields and submit to update

## Development Setup

### Recommended IDE

- [VSCode](https://code.visualstudio.com/) with [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) extension
- Make sure to disable Vetur if you have it installed

### Configuration

- **Vite Config**: See `vite.config.js` for build configuration
- **Tailwind Config**: See `tailwind.config.js` for styling configuration
- **Router Config**: See `src/router/index.js` for route definitions

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

ISC

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
