# Understanding the "Submitted" Count Issue

## 🤔 Why You're Seeing "6 SUBMITTED"

The dashboard shows **"6 SUBMITTED"** even though no one is currently using the website because:

### **The Data is from Previous Sessions**

The database contains records from when you (or someone) tested the system earlier. These records are **persistent** - they don't automatically disappear when people close their browsers.

---

## 📊 What the Dashboard Shows

### **The Dashboard Counts:**

1. **Students who HAVE database records** (from past sessions)
2. **Students who DON'T have database records** (marked as "Not Started")

### **In Your Case:**
```
Total: 24 students (from master list)
Active: 0 (no one currently active)
Idle: 0 (no one idle)
Not Started: 18 (never joined)
Submitted: 6 (old submissions in database)
```

This means:
- **6 rooms** have submission records from previous testing
- **18 students** have never joined (no database records)
- **0 students** are currently active

---

## 🔍 How to Check What Data Exists

### **Click the "📊 Data Info" Button**

I've added a button in the top bar of the teacher dashboard:

```
[← Back to Entry] [iSTEAM PROJECT · TEACHER DASHBOARD] [📊 Data Info]
```

Click it to see:
- **All session records** (who joined, when, status)
- **All document records** (submissions, who submitted, when)
- **All chat messages** (count per room)
- **How old the data is** (minutes since last activity)

---

## 🗑️ How to Clear Old Data

### **Option 1: Use Table Data Clear Tool**

If you want to start fresh:

1. Use the `TableDataClear` function to clear old data
2. This removes all records but keeps the table structure
3. You can do this for any table:
   - `room_sessions` (clear all session data)
   - `room_documents` (clear all documents)
   - `room_chat` (clear all chat messages)

### **Option 2: Let It Update Naturally**

When students actually join:
- Their new sessions will update the data
- Old "submitted" status will remain until overwritten
- Active students will show correctly

---

## 📋 Understanding the Stats

### **"NOT STARTED" Count**

This is calculated as:
```javascript
Total students (24) 
- Students with active sessions
- Students with idle sessions  
- Students in submitted groups
= Not Started
```

If 6 rooms show as "submitted" in the database, those students won't count as "not started" because the system sees they have records.

### **"SUBMITTED" Count**

This shows:
- Students in rooms where `room_documents.submitted = true`
- This is data from previous submissions
- It's **persistent** until cleared or overwritten

---

## 🎯 What You're Actually Seeing

```
Your Dashboard Right Now:
┌────────────────────────────────┐
│ 24 Total (from master list)    │
│  0 Active (no one online)      │
│  0 Idle (no one online)        │
│ 18 Not Started (no records)    │
│  6 Submitted (old data)        │ ← This is OLD data from testing
└────────────────────────────────┘
```

The "6 Submitted" are from **previous testing sessions** that are still in the database.

---

## 🔄 What Happens in Real Use

### **When Class Starts:**

1. Students enter with their names
2. New session records are created
3. Dashboard updates to show "Active"
4. Old "Submitted" data gets overwritten as they work

### **During Class:**

```
Dashboard While Working:
┌────────────────────────────────┐
│ 24 Total                       │
│ 15 Active (working now)        │
│  3 Idle (away from keyboard)   │
│  6 Not Started (haven't joined)│
│  0 Submitted (working on it)   │
└────────────────────────────────┘
```

### **When Students Submit:**

```
Dashboard After Submission:
┌────────────────────────────────┐
│ 24 Total                       │
│  8 Active (still working)      │
│  2 Idle                        │
│  2 Not Started                 │
│ 12 Submitted (completed work)  │
└────────────────────────────────┘
```

---

## 💡 Key Points to Remember

### **1. Database is Persistent**
- Data doesn't disappear when browsers close
- Records remain until explicitly cleared or overwritten
- This is intentional for tracking and record-keeping

### **2. "Submitted" Shows Database State**
- If a room has `submitted: true` in the database
- All students in that room count as "submitted"
- This persists across sessions

### **3. "Not Started" is Calculated**
- Total students MINUS (active + idle + submitted)
- If old submissions exist, fewer show as "not started"

### **4. Real-Time Updates**
- When students actually join, data updates immediately
- New sessions replace old ones
- You'll see accurate real-time information

---

## 🎓 For Your Class

### **Before Class Starts:**
- Dashboard shows old test data
- This is normal and expected
- Don't worry about the numbers

### **When Class Begins:**
- Students enter with their names
- Dashboard updates in real-time
- You'll see actual current activity

### **After Class:**
- Data remains in database
- Shows who submitted, when, etc.
- Useful for record-keeping

---

## 🔧 Technical Explanation

### **Why This Design?**

The system keeps data persistent because:

1. **Track submission times** - Know exactly when students submitted
2. **Review work later** - Access documents after class
3. **Attendance records** - See who participated
4. **Chat history** - Review team discussions
5. **Edit mode tracking** - Know who made post-submission changes

### **Data Structure:**

```javascript
room_documents:
  - submitted: true/false
  - submitted_by: "Student Name"
  - submitted_at: timestamp
  - content: all the work

room_sessions:
  - student_name: "Name"
  - status: "active/idle/submitted"
  - last_active: timestamp

room_chat:
  - messages with timestamps
```

---

## ✅ Summary

**What you're seeing:**
- Dashboard showing old test data from previous sessions
- 6 rooms with submission records in the database
- This is normal and expected behavior

**What it means:**
- No one is currently using the website
- The data is from when you tested earlier
- When students actually join, it will update with real-time data

**What you should do:**
- Click "📊 Data Info" to see exactly what's in the database
- Understand this is test data, not current activity
- When class starts, watch it update with real students

**What happens next:**
- Students join → new data replaces old
- Dashboard shows real-time activity
- Everything works as designed

---

**The "6 Submitted" is OLD data from testing - not current activity!** ✅

Click the "📊 Data Info" button to see exactly what's in the database and when it was last updated!
