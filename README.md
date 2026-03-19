# 🗂️ TaskFlow — Task & Workflow Tracker

> A fully interactive, single-file web application for managing tasks, employees,
> deadlines, and team workflows — built with pure HTML, CSS, and Vanilla JavaScript.





## 📌 Overview

TaskFlow is a professional-grade **Database Management System UI** designed for
tracking work assignments, employee records, team workflows, and project deadlines.
Built as a fully self-contained single HTML file with zero dependencies, zero
frameworks, and zero build tools — just open and run.

This project was built as a portfolio piece to demonstrate front-end engineering
skills including dynamic DOM manipulation, real-time state management, drag-and-drop
interaction, data export, and responsive UI design.

---

## ✨ Features

### 📊 Dashboard
- Personalized hero banner with live greeting for **Tanzim Akash**
- Animated stat counters (Total Tasks, Completed, In Progress, Overdue, Members)
- Weekly performance bar chart with clickable bars
- Live task distribution donut chart
- Quick task checklist with one-click toggle
- Live activity feed timeline

### ✅ Task Management
- Create, Read, Update, Delete (full CRUD) for all tasks
- Form validation with inline error messages
- Sort tasks by Name, Priority, Deadline, or Progress
- Filter tasks by status: All / To Do / In Progress / Review / Done / Overdue
- View task details in a modal popup
- Export all tasks as a downloadable CSV file
- Real-time task count and progress bars

### 🗃️ Kanban Board
- 4-column visual workflow: To Do → In Progress → Review → Done
- Full drag-and-drop support — dragging a card updates task status live
- Per-card progress bar and assignee avatar
- Quick add card button per column

### 📅 Calendar
- Full monthly calendar with navigation (Prev / Next / Today)
- Days with due tasks show a dot indicator
- Click any day to see all tasks due on that date
- Upcoming deadlines sidebar with urgency color coding

### ⏰ Deadlines
- Overdue tasks table with Reassign, Extend (+7 days), and Mark Done actions
- Upcoming deadlines table with urgency badges (Critical / High / Normal)
- All changes reflected live across the app

### 👥 Team Members
- Member cards with role, team, task count, completion rate, and progress bar
- Add, Edit, Delete members with confirmation dialogs
- Filter members by team (Team A–E)
- All member selects in task forms update dynamically

### 🏢 Teams
- Team cards with member avatars, task count, completion stats
- Create new teams via modal — auto-adds to filter chips
- Navigate to team-specific members or tasks directly from each card

### 📈 Reports & Analytics
- Live KPIs: Completion Rate, Tasks per Member, On-Time Delivery, Total Members
- Team Performance progress bars (calculated from real data)
- Top Performers leaderboard with medal icons
- Full tasks summary table
- Print Report (browser print dialog)
- Export all tasks as CSV

### 📋 Activity Log
- Real audit trail — every create, edit, delete, move, login action is logged
- Filter by type: All / Tasks / Members
- Export log as CSV

### ⚙️ Settings
- Edit profile name and email — updates live across the app
- Change password with validation
- Toggle notifications (Deadline Alerts, Assignments, Team Updates, Digest)
- **Dark Mode toggle** — switches theme in real time
- Compact view toggle
- Two-Factor Auth toggle
- Export all data as JSON
- Sign out with confirmation

### 🔔 Notifications
- Sliding notification panel
- Unread indicators with badge count
- Mark individual or all notifications as read

### 🔍 Search
- Live search across tasks, members, and teams
- Click result to open directly
- Keyboard shortcut: `Ctrl+K`

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| **HTML5** | Page structure, semantic markup, modals, forms |
| **CSS3** | Variables, Grid, Flexbox, animations, transitions, dark mode |
| **Vanilla JavaScript (ES6+)** | All logic, state, DOM, drag-and-drop, export |
| **Google Fonts** | `Fraunces` (display) + `Plus Jakarta Sans` (body) |
| **Font Awesome 6.5** | All icons (via CDN) |

**No frameworks. No libraries. No build tools. No dependencies.**
One single `.html` file — open in any browser and it works.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + K` | Focus search bar |
| `Ctrl + N` | Open New Task modal |
| `Escape` | Close any open modal or panel |

---
html css javascript dashboard task-manager kanban workflow vanilla-js single-page-app portfolio crud drag-and-drop responsive dark-mode no-framework
