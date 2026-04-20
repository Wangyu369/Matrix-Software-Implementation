# Product Backlog

## Overview
This backlog contains all user stories for the project, prioritized and estimated with story points.

---

## User Stories

| ID | User Story | Priority | Story Points | Status |
|----|------------|----------|--------------|--------|
| US-01 | As a **user**, I want to register an account so that I can access the platform. | High | 3 | To Do |
| US-02 | As a **user**, I want to log in with my email and password so that I can securely access my data. | High | 2 | To Do |
| US-03 | As a **user**, I want to reset my password via email so that I can recover my account if I forget my credentials. | High | 3 | To Do |
| US-04 | As a **user**, I want to view a dashboard so that I can see a summary of my activity at a glance. | High | 5 | To Do |
| US-05 | As a **user**, I want to create a new item/entry so that I can add data to the system. | High | 5 | To Do |
| US-06 | As a **user**, I want to edit an existing item so that I can keep my information up to date. | Medium | 3 | To Do |
| US-07 | As a **user**, I want to delete an item so that I can remove data I no longer need. | Medium | 2 | To Do |
| US-08 | As a **user**, I want to search and filter items so that I can quickly find what I'm looking for. | Medium | 5 | To Do |
| US-09 | As a **user**, I want to receive notifications so that I can stay informed about important updates. | Low | 5 | To Do |
| US-10 | As an **admin**, I want to manage user accounts so that I can control access to the platform. | Medium | 8 | To Do |
| US-11 | As a **user**, I want to export my data as a CSV so that I can use it in other tools. | Low | 3 | To Do |
| US-12 | As a **user**, I want the interface to be responsive so that I can use the app on mobile devices. | High | 5 | To Do |

---

## Acceptance Criteria

### US-01 — Register an account
- User can fill in name, email, and password fields
- Form validates required fields and email format
- Password must be at least 8 characters
- Success shows confirmation message and redirects to login
- Duplicate email shows an error message

### US-02 — Log in
- User can enter email and password to log in
- Invalid credentials show a clear error message
- Successful login redirects to dashboard
- Session persists across page refreshes

### US-03 — Password reset
- User can request a reset link via email
- Reset link expires after 24 hours
- New password must meet minimum requirements
- Success message shown after reset

### US-04 — View dashboard
- Dashboard loads within 3 seconds
- Shows summary stats (total items, recent activity)
- Displays a welcome message with the user's name
- Empty state shown when no data exists

### US-05 — Create a new item
- Form includes all required fields with validation
- Successful creation adds item to the list
- User is redirected or sees confirmation
- Invalid input shows field-level error messages

### US-06 — Edit an existing item
- Edit button visible on each item
- Pre-fills form with current data
- Changes are saved and reflected immediately
- Cancel discards unsaved changes

### US-07 — Delete an item
- Delete button visible on each item
- Confirmation dialog shown before deletion
- Item is removed from the list after confirmation
- Action is undoable within 5 seconds (undo toast)

### US-08 — Search and filter
- Search bar filters results in real time
- Filter by at least one category/tag
- No results state shown when nothing matches
- Filters can be cleared with one click

### US-09 — Notifications
- Notifications appear in a bell icon in the nav
- Unread count badge shown
- User can mark notifications as read
- Notification links navigate to the relevant item

### US-10 — Admin user management
- Admin can view list of all users
- Admin can activate or deactivate accounts
- Admin can assign or change user roles
- Actions are logged for audit purposes

### US-11 — Export data as CSV
- Export button visible on the data list page
- Downloads a properly formatted CSV file
- File includes all current filtered results
- Column headers match field names

### US-12 — Responsive design
- Layout adjusts correctly on screens 375px and wider
- Navigation collapses to a hamburger menu on mobile
- All interactive elements are touch-friendly (min 44px target)
- No horizontal scroll on standard mobile viewports
