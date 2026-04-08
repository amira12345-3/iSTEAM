# iSTEAM PROJECT – Collaborative Classroom Portal

**American School of Creative Science | Foundations of Technology | Grade 9**

## Overview
An interactive, real-time collaborative web app for the iSTEAM Project. 7 students divided into 3 groups can enter their assigned rooms, work together on a shared document, chat live, and submit their project. The teacher has a live monitoring dashboard.

---

## Pages

| File | URL | Purpose |
|---|---|---|
| `index.html` | `/` | Student entry — animated map, name search, room selection |
| `room.html` | `/room.html?room=G1&name=StudentName` | Group work room (shared doc + chat + roster) |
| `teacher.html` | `/teacher.html` | Teacher live monitoring dashboard |

---

## Student Groups

### Room 1 (G1) 🔬
- Budoor
- Hala
- Mahra

### Room 2 (G2) 💡
- Sirine
- Shaikha

### Room 3 (G3) 🚀
- Reem
- Maitha

---

## Features

### Student Entry Page (index.html)
- Animated star field background
- Interactive map with 3 glowing room cards
- Smart name search with autocomplete
- Confetti + success sound on correct entry
- Wrong-room detection with helpful hints
- Click/hover sound effects

### Group Room (room.html)
- Dark cyberpunk theme with room color accents
- **Live team roster** with enhanced status indicators:
  - 🟢 Active - Student is in the room and active
  - 🟡 Idle - No activity for 2 minutes
  - 📱 Away - Student switched to a different browser tab
  - 🚪 Left - Student closed the tab or left the room
  - 🟣 Submitted - Project has been submitted
  - ⚫ Not Started - Student hasn't joined yet
- **Real-time collaborative document** with 4 parts + rubric:
  - Part 1: Problem + Solution
  - Part 2: Dataset description
  - Part 3: Python/Google Colab training notes
  - Part 4: Presentation notes
- **Live typing indicators**: See who is typing in which field in real-time
- **Auto-saves every 1.5 seconds** when students type
- **Auto-refreshes every 4 seconds** to show work from other students in real-time
- **Smart conflict prevention**: Won't overwrite text while a student is actively typing
- Real-time group chat with timestamps
- **Submission tracking**: Shows who submitted the project
- **Edit Mode after submission**: Students can enable edit mode to make changes even after submission
- Submit button with confirmation modal + confetti
- **Instant submission sync**: When one student submits, all students see the locked document immediately
- **Tab visibility tracking**: System detects when students switch tabs
- Idle detection (2 min = idle)
- Sound effects for save, send, new message

### Teacher Dashboard (teacher.html)
- **Enhanced Activity Monitoring Dashboard**
- Live stats: Total / Active / Idle / Not Started / Submitted
- **📊 Data Info button**: View all session, document, and chat records with timestamps
- **📥 Export CSV button**: Download complete activity report with:
  - Student activity (status, tab visibility, currently editing)
  - Document progress per room
  - Complete chat history
- **🔄 Refresh button**: Manual refresh with visual feedback
- **Activity Panel on each room card showing:**
  - ✍️ **Who is currently typing** in which field (real-time)
  - ✅ **Who submitted** the project with timestamp
  - 🔓 **Who enabled Edit Mode** after submission
- 3 room cards with enhanced information:
  - Per-student status chips with visual indicators
  - 📱 Different Tab indicator when students are away
  - 🚪 Left indicator when students have left
  - Document progress bars (0-100%)
  - Prominent activity summary panel
- **"View Room" modal** with three tabs:
  - 📄 **Work Document**: Full document with real-time typing indicators and submission details
  - 💬 **Discussion**: Complete chat history
  - 👥 **Members**: Table showing status, join time, last active, and current typing activity
- **Real-time typing indicators**: See exactly which field each student is editing
- **Tab visibility monitoring**: See when students switch to other tabs
- **Complete submission tracking**: See who submitted, when, and who enabled edit mode
- Auto-refreshes every 5 seconds

---

## Data Storage (RESTful Table API)

| Table | Purpose | New Fields Added |
|---|---|---|
| `room_sessions` | Tracks each student's room, join time, last active, status | `tab_visible` (bool), `currently_editing` (text) |
| `room_documents` | Stores group work for each room (all 5 text fields + submitted flag) | `submitted_by` (text), `edit_mode_enabled` (bool) |
| `room_chat` | Stores all chat messages per room | - |

---

## How to Use

1. **Publish** the project (use the Publish tab) to get a live URL
2. Share the URL with students — they open `index.html`
3. Each student types their name → autocomplete shows their room → they enter
4. Open `teacher.html` on your device to monitor all groups live
5. Students write together in the shared document and chat
6. **Real-time collaboration**: All students see each other's work as they type (updates every 4 seconds)
7. When done, any student clicks **Submit Project** — all group members will see the locked document instantly

---

## Recent Updates (2026-04-08)

### ✅ Updated Room Structure & Export Features (Update 4)
**🏫 New Room Configuration**
- **Reduced from 4 rooms to 3 rooms**
- **7 total students** distributed across rooms:
  - Room 1 (G1): Budoor, Hala, Mahra (3 students)
  - Room 2 (G2): Sirine, Shaikha (2 students)
  - Room 3 (G3): Reem, Maitha (2 students)

**📥 New Export CSV Feature**
- **One-click CSV export** from teacher dashboard
- Comprehensive report includes:
  - **Student Activity**: Room, name, status, tab visibility, currently editing field, join time, last active
  - **Document Progress**: Room, submission status, who submitted, when, completion percentage, edit mode status
  - **Chat Activity**: Complete chat history with room, student, message, and timestamp
- Downloads as timestamped file: `isteam_report_[timestamp].csv`
- Perfect for attendance tracking, participation assessment, and project documentation

**🔄 Manual Refresh Button**
- Teachers can now manually refresh the dashboard with visual feedback
- Shows "✅ Refreshed!" confirmation
- Helps ensure latest data is displayed when needed

**🎨 Redesigned Teacher Dashboard Header**
- Streamlined button layout
- Clear action buttons: Data Info, Export CSV, Refresh, Back
- Improved visual hierarchy

### ✅ Enhanced Teacher Dashboard Visibility (Update 3)
**📊 Real-Time Activity Panels**
- **Each room card now shows a prominent Activity Panel with:**
  - ✍️ Who is currently typing and in which field
  - ✅ Who submitted the project with full timestamp
  - 🔓 Who enabled Edit Mode (if applicable)
- All information updates every 5 seconds automatically
- Color-coded panels matching each room's theme

**🔍 Improved Modal View**
- Submission details prominently displayed with student name and timestamp
- Edit Mode information shows who enabled it
- Enhanced visual design with bordered panels
- All typing indicators clearly visible

**📝 Edit Mode Tracking**
- System now tracks who enabled Edit Mode
- Shows in both the room card Activity Panel and modal view
- Helps teachers understand the complete workflow

### ✅ Fixed Real-Time Collaboration Issues (Update 1)
- **Document syncing**: Added automatic refresh every 4 seconds so students see each other's work in real-time
- **Smart editing detection**: The system won't overwrite text while a student is actively typing or has a field focused
- **Submission status sync**: When one student submits the project, all team members instantly see the locked document
- **Teacher dashboard visibility**: Submitted answers and all student work now properly appear on the teacher dashboard
- **Conflict prevention**: Uses timestamp comparison to ensure latest changes are always preserved

### ✅ Advanced Monitoring & Collaboration Features (Update 2)
**🎯 Enhanced Student Tracking**
- **Tab visibility monitoring**: System detects when students switch to different browser tabs (shows as "Away 📱")
- **Left room detection**: Tracks when students close the tab or navigate away (shows as "Left 🚪")
- **Live typing indicators**: Students and teachers see exactly who is typing in which field in real-time
- **Submission attribution**: Shows who submitted the project and when

**🔓 Post-Submission Editing**
- **Edit Mode**: After submission, students can enable "Edit Mode" to make changes
- **Collaborative editing after submit**: Even if one student submits with incomplete work, others can still edit
- **Edit mode banner**: Clear visual indicator when document is submitted but editable

**👨‍🏫 Teacher Dashboard Enhancements**
- **Real-time typing visibility**: Teachers see which student is typing in which field
- **Enhanced status tracking**: Away, Left, Active, Idle, Submitted - all visible at a glance
- **Tab activity monitoring**: See which students have switched to other tabs
- **Submission details**: See who submitted and the exact time
- **Live document preview**: Watch students work in real-time with typing indicators

### How It Works Now
- Students' typed content auto-saves every 1.5 seconds to the shared database
- Every 4 seconds, the page checks for updates from other students
- Tab visibility is monitored - switching tabs marks you as "away"
- Typing activity is tracked and shown to all team members and teacher
- When submitted, students can request Edit Mode to make changes
- **Teacher dashboard shows real-time activity with prominent Activity Panels**
- All changes sync instantly across all connected students and the teacher dashboard
