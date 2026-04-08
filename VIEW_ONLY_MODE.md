# Anonymous/Guest View-Only Mode

**Date**: April 8, 2026  
**Feature**: Read-Only Mode for Anonymous Users

---

## ✅ What Was Implemented

### **Anonymous Users Can Now Only VIEW Content**

When someone accesses a room without entering their name (anonymous/guest), they are automatically put into **View-Only Mode**.

---

## 🔒 Restrictions for Anonymous Users

### **Cannot Edit Documents**
- ❌ All text fields are **disabled**
- ❌ Grayed out with reduced opacity
- ❌ Placeholder shows: "View only - Please enter with your name to edit"
- ❌ Cursor shows "not-allowed" icon

### **Cannot Chat**
- ❌ Chat input field is **disabled**
- ❌ Placeholder shows: "View only - Enter with your name to chat"
- ❌ Send button is disabled and grayed out
- ❌ Attempting to send shows alert message

### **Cannot Submit**
- ❌ Submit button is **hidden** completely
- ❌ Attempting to submit shows alert message
- ❌ Cannot enable Edit Mode after submission

### **Cannot Enable Edit Mode**
- ❌ Attempting to click "Enable Edit Mode" shows alert
- ❌ Alert explains they need to enter with their name

---

## ✅ What Anonymous Users CAN Do

### **View Everything**
- ✅ See all document content
- ✅ Read all chat messages
- ✅ See team roster and status
- ✅ View submission status
- ✅ See who's typing
- ✅ Monitor room activity

---

## 🎨 Visual Indicators

### **View-Only Banner**
```
┌────────────────────────────────────────────────────────┐
│ 👁️ VIEW ONLY MODE - You are viewing as a guest.       │
│    Enter with your name to edit, chat, and submit.    │
│    [Go Back & Enter]                                   │
└────────────────────────────────────────────────────────┘
```
- Orange/yellow color scheme
- Prominent at top of work area
- Has button to go back to entry page

### **User Badge**
```
🟠 Viewing (Read-Only) 👁️
```
- Changes from green to orange dot
- Text shows "Viewing (Read-Only) 👁️"
- Orange text color

### **Disabled Fields**
- Grayed out appearance (70% opacity)
- "Not-allowed" cursor
- Helpful placeholder text

---

## 📋 Alert Messages

### **When Trying to Chat**
```
❌ View Only Mode

You must enter the room with your name to send messages.

Please go back and enter with your name.
```

### **When Trying to Submit**
```
❌ View Only Mode

You must enter the room with your name to submit the project.

Please go back and enter with your name.
```

### **When Trying to Enable Edit Mode**
```
❌ View Only Mode

You must enter the room with your name to enable Edit Mode.

Please go back and enter with your name.
```

---

## 🔧 Technical Implementation

### **Detection**
```javascript
const myName = decodeURIComponent(params.get('name') || '');

if (!myName) {
  // Anonymous user detected
  setReadOnlyMode();
}
```

### **Read-Only Function**
```javascript
function setReadOnlyMode() {
  // Show banner
  document.getElementById('viewOnlyBanner').classList.add('show');
  
  // Disable all fields
  fields.forEach(f => {
    const el = document.getElementById('f-'+f);
    el.disabled = true;
    el.style.cursor = 'not-allowed';
    el.style.opacity = '0.7';
  });
  
  // Disable chat
  chatInput.disabled = true;
  chatSend.disabled = true;
  
  // Hide submit button
  submitBtn.style.display = 'none';
  
  // Update UI indicators
  userBadge.innerHTML = 'Viewing (Read-Only) 👁️';
  liveDot.style.background = '#f59e0b';
}
```

### **Blocking Functions**
All action functions check for `myName`:
```javascript
async function sendMessage() {
  if (!myName) {
    alert('❌ View Only Mode\n\nYou must enter...');
    return;
  }
  // ... rest of function
}
```

---

## 🎓 Use Cases

### **Teacher Monitoring**
Teacher can open rooms without entering a name to:
- ✅ Monitor student work
- ✅ Review progress
- ✅ Check chat history
- ❌ Without interfering with student work

### **Parent/Guardian Access**
Parents can view without disrupting:
- ✅ See their child's project
- ✅ Read team discussions
- ✅ Understand the work
- ❌ Without accidentally editing or submitting

### **Guest Observation**
Administrators or visitors can:
- ✅ Observe classroom activity
- ✅ Review project quality
- ✅ See collaboration
- ❌ Without disrupting students

---

## ✨ Benefits

### **Prevents Accidents**
- No accidental edits from guests
- No anonymous chat spam
- No unauthorized submissions
- Protected student work

### **Clear Communication**
- Orange indicators show view-only status
- Alert messages explain why actions are blocked
- Banner provides clear instructions
- Users know exactly what they can/cannot do

### **Preserves Integrity**
- Only registered students can contribute
- All edits are attributed
- Chat messages have real names
- Submissions are properly tracked

---

## 📊 Visual Comparison

### **Student View (With Name)**
```
┌──────────────────────────────────────┐
│ 🟢 Mohammad (Active)                 │
│                                      │
│ [Editable text fields]              │
│ [Active chat input]                 │
│ [Submit button visible]             │
└──────────────────────────────────────┘
```

### **Anonymous View (No Name)**
```
┌──────────────────────────────────────┐
│ 🟠 Viewing (Read-Only) 👁️            │
│                                      │
│ 👁️ VIEW ONLY MODE - Enter to edit   │
│                                      │
│ [Disabled grayed text fields]       │
│ [Disabled chat input]               │
│ [No submit button]                  │
└──────────────────────────────────────┘
```

---

## 🧪 Testing Checklist

✅ Anonymous user sees view-only banner  
✅ All text fields are disabled  
✅ Chat input is disabled  
✅ Submit button is hidden  
✅ Alerts show when trying to interact  
✅ Banner has working "Go Back" button  
✅ User badge shows read-only status  
✅ Live dot is orange (not green)  
✅ Can still view all content  
✅ Can see team roster and chat  

---

## 🎯 Summary

**Before:**
- Anonymous users could edit, chat, and submit
- No restrictions on guest access
- Potential for vandalism or accidents

**After:**
- Anonymous users can **only view**
- Clear visual indicators everywhere
- Helpful alerts guide users
- All actions properly blocked
- Protected student work

---

**Result**: Complete view-only mode for anonymous users with clear UI indicators and helpful guidance! 🎉
