# Teacher Quick Reference Guide

## iSTEAM Project - Foundations of Technology Grade 9

---

## Current Class Setup

### 📚 Class Structure
- **Total Students:** 7
- **Number of Rooms:** 3
- **Room Distribution:**
  - Room 1 (G1): 3 students
  - Room 2 (G2): 2 students  
  - Room 3 (G3): 2 students

### 👥 Student Roster

**Room 1 🔬**
1. Budoor
2. Hala
3. Mahra

**Room 2 💡**
1. Sirine
2. Shaikha

**Room 3 🚀**
1. Reem
2. Maitha

---

## Teacher Dashboard Features

### 📊 Live Statistics Bar
At the top of the dashboard, you'll see real-time counts:

- **TOTAL STUDENTS** (7) - All students in class
- **ACTIVE** - Currently working in their rooms
- **IDLE** - Inactive for 2+ minutes
- **NOT STARTED** - Haven't joined yet
- **SUBMITTED** - Groups that submitted projects

### 🎯 Dashboard Buttons

#### 📊 Data Info
**What it does:** Shows detailed database information
- Number of active sessions
- Document records per room
- Chat message counts
- Time since last update
- Helps verify data is current

**When to use:**
- Check if data is from current session or old
- Verify database connectivity
- Debug submission issues
- See how long ago students were active

---

#### 📥 Export CSV
**What it does:** Downloads complete activity report

**Report includes:**
1. **Student Activity**
   - Who joined which room
   - Current status
   - Tab visibility (are they on a different tab?)
   - What field they're editing
   - Join time and last active time

2. **Document Progress**
   - Each room's submission status
   - Who submitted
   - When they submitted
   - Completion percentage (0-100%)
   - Edit mode status

3. **Chat Activity**
   - All messages from all rooms
   - Student names and timestamps
   - Complete conversation history

**When to use:**
- End of class for attendance records
- Grading participation
- Documentation for reports
- Parent-teacher conferences
- Track student engagement

**How to use:**
1. Click "📥 Export CSV" button
2. File downloads automatically
3. Open with Excel or Google Sheets
4. Review data in three sections

---

#### 🔄 Refresh
**What it does:** Manually refreshes all dashboard data

**Features:**
- Updates immediately
- Shows "✅ Refreshed!" confirmation
- Button turns green briefly
- Reloads all room cards and stats

**When to use:**
- After database reset
- If data seems outdated
- Before taking screenshots
- When you want fresh data immediately

**Note:** Dashboard auto-refreshes every 5 seconds anyway

---

#### ← Back
**What it does:** Returns to student entry page (index.html)

---

## Room Cards

Each room card shows:

### 📈 Header
- Room name and icon (🔬 💡 🚀)
- Student count
- Color-coded border

### 📊 Progress Bar
- Shows document completion (0-100%)
- Based on 5 required fields filled

### 🎯 Activity Panel
**Most Important Section!** Shows real-time activity:

- **✍️ Typing:** "Budoor is typing in Part 1 → Problem"
- **✅ Submitted:** "Submitted by Hala at 2:34 PM"
- **🔓 Edit Mode:** "Edit mode enabled by Mahra"

### 👥 Student Chips
Color-coded status for each student:

- **🟢 Green** - Active (working now)
- **🟡 Yellow** - Idle (inactive 2+ min)
- **🟠 Orange** - Away (different tab open)
- **🔴 Red** - Left (closed the window)
- **🟣 Purple** - Submitted
- **⚫ Gray** - Not Started

### 🔍 View Room Button
Opens detailed modal with three tabs:

1. **📄 Work Document**
   - View all 5 document parts
   - See submission details
   - Real-time typing indicators
   - Shows who's editing each field

2. **💬 Discussion**
   - Complete chat history
   - Timestamps for each message
   - See group communication

3. **👥 Members**
   - Table view of all students
   - Status, join time, last active
   - Current editing activity
   - Detailed timeline

---

## Student Status Meanings

| Status | Icon | Meaning | What to Look For |
|--------|------|---------|------------------|
| **Active** | 🟢 | Student is in room and working | Good! They're engaged |
| **Idle** | 🟡 | No activity for 2+ minutes | May need encouragement |
| **Away** | 🟠📱 | Switched to different browser tab | Possibly distracted |
| **Left** | 🔴🚪 | Closed the window or navigated away | Check on them |
| **Submitted** | 🟣✅ | Project submitted | Task complete |
| **Not Started** | ⚫ | Haven't joined their room yet | Need to join |

---

## Real-Time Features

### What Updates Automatically:
✅ Student status (every 5 seconds)  
✅ Typing indicators (every 3 seconds)  
✅ Chat messages (every 3 seconds)  
✅ Document content (every 4 seconds)  
✅ Statistics bar (every 5 seconds)  
✅ Progress bars (every 5 seconds)  

### What Happens Instantly:
⚡ Submission notifications  
⚡ Student joins room  
⚡ Tab visibility changes  
⚡ Chat messages sent  

---

## Common Scenarios

### 📝 During Class

**Scenario 1: Student isn't showing as active**
- Check if they entered their name correctly
- Verify they clicked the right room
- Look for "Left" or "Away" status
- Ask them to refresh their page

**Scenario 2: Work isn't appearing**
- Click 🔄 Refresh button
- Check "View Room" modal to see document
- Verify they're saving (should auto-save every 1.5s)
- Check typing indicators - are they actually typing?

**Scenario 3: Someone submitted too early**
- Check Activity Panel - shows who submitted
- Students can enable "Edit Mode" to continue
- Look for "🔓 Edit Mode enabled by [name]"
- Document stays editable after unlocking

---

### 📊 After Class

**Export Participation Report:**
1. Click "📥 Export CSV"
2. Open in Excel/Sheets
3. Review "Student Activity" section
4. Check join times and active duration
5. Grade based on participation

**Check Submissions:**
1. Look at each room card
2. Activity Panel shows submission status
3. Click "View Room" for full document
4. Export CSV for permanent record

**Review Chat Discussions:**
1. Click "View Room" for each group
2. Go to 💬 Discussion tab
3. Or export CSV for complete chat log
4. Assess group communication quality

---

## Tips for Effective Monitoring

### 🎯 Best Practices

1. **Keep Dashboard Open**
   - Auto-refreshes keep you updated
   - No need to constantly refresh manually
   - Watch typing indicators for engagement

2. **Check Activity Panels**
   - Shows who's actively working
   - Identifies idle students quickly
   - See submission status at a glance

3. **Use Status Colors**
   - 🟢 Green = good
   - 🟡 Yellow = check in
   - 🟠 Orange = gently redirect
   - 🔴 Red = needs attention

4. **Watch Tab Visibility**
   - 📱 Away status = they're distracted
   - Gentle reminder to stay focused
   - Common with younger students

5. **Monitor Progress Bars**
   - 0-25% = just started
   - 25-50% = making progress
   - 50-75% = good progress
   - 75-100% = almost done

---

## Troubleshooting

### Dashboard shows old data
**Solution:** Click 🔄 Refresh or click 📊 Data Info to check timestamps

### Export CSV button not working
**Solution:** Check browser pop-up blocker, try different browser

### Students can't edit after submission
**Solution:** Tell them to click "Enable Edit Mode" button

### Typing indicators not showing
**Solution:** Verify real-time updates are working (check live dot is pulsing)

---

## Privacy & Data

### What's Stored:
- Student names (as entered)
- Room assignments
- Document content
- Chat messages
- Activity timestamps
- Status changes

### What's NOT Stored:
- Passwords (there are none)
- Personal information
- Email addresses
- Other browsing activity

### Data Retention:
- Data persists across sessions
- Can be exported as CSV
- Can be cleared using Data Info button
- Stored in secure RESTful database

---

## Support

**For Technical Issues:**
- Try 🔄 Refresh button first
- Check 📊 Data Info for diagnostics
- Clear browser cache if needed
- Try incognito/private window

**For Student Issues:**
- Verify correct name entry
- Check room assignment
- Ensure stable internet connection
- Have them refresh their page

---

## Quick Actions Cheat Sheet

| Action | Button | Result |
|--------|--------|--------|
| See database info | 📊 Data Info | Shows all records and timestamps |
| Download report | 📥 Export CSV | Exports complete activity CSV |
| Update now | 🔄 Refresh | Manually refreshes dashboard |
| View room details | View Room | Opens modal with 3 tabs |
| Check document | 📄 Work Document | See all parts + typing |
| Read chat | 💬 Discussion | View all messages |
| See members | 👥 Members | Student table with status |

---

## Remember:

✅ Dashboard updates automatically every 5 seconds  
✅ Students' work auto-saves every 1.5 seconds  
✅ You can see exactly who's working in real-time  
✅ Export CSV anytime for permanent records  
✅ All student work is preserved in the database  
✅ View-only mode available for anonymous viewers  

---

**Last Updated:** 2026-04-08  
**Version:** Update 4 (3 rooms, 7 students)
