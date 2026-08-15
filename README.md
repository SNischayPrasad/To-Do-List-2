# Listful — To Do List Manager

Listful is a responsive, dependency-free to-do manager contained entirely in `index.html`. It runs in any modern browser and keeps your tasks private on your device.

## Start

Open `index.html` in a modern browser. No installation, build step, account, or internet connection is required.

## Features

- Add and edit titles, notes, priorities, due dates, and comma-separated tags
- Complete, reopen, and delete individual tasks
- Select visible tasks for bulk completion or deletion
- Clear all completed tasks
- Search titles, notes, and tags
- Filter by status, priority, due window, or tag
- Sort by creation date, due date, or priority
- Import and export portable JSON backups
- Responsive layout with accessible labels, focus states, and live status messages

## Keyboard shortcuts

Shortcuts are paused while typing in a field so they do not interfere with text entry.

| Key | Action |
| --- | --- |
| `Enter` | Focus the add field, or add the drafted task |
| `/` | Focus search |
| `C` | Complete the focused task |
| `E` | Edit the focused task |
| `Delete` | Delete the focused task |
| `Escape` | Cancel editing |

Click or focus a task before using `C`, `E`, or `Delete`.

## Data and backups

All tasks are saved in browser `localStorage` under the exact key `tdms v1`. Each task contains:

`id`, `title`, `notes`, `priority`, `due`, `tags`, `done`, `createdAt`, and `updatedAt`.

Data belongs to the browser profile and device where the file is opened. Clearing site data can remove it, so use **Export JSON** for backups. Import accepts both Listful export objects and plain arrays of valid task objects; importing replaces the current list after confirmation.

## Privacy

Listful uses no external libraries, services, analytics, or network requests. Everything stays in the single HTML file and your browser storage.
