# January 6, 2026 - Evening Window Test Example

## Slot to Create in Available Slots Sheet

### Slot Configuration:
- **Date**: January 6, 2026 (Tuesday)
- **Start Time**: 4:00 PM (16:00)
- **End Time**: 10:00 PM (22:00)
- **Status**: Available
- **Duration**: 6 hours (360 minutes)
- **Notes**: (optional - can leave empty)

**Why this slot works for Evening window:**
- Evening window is 5:00 PM - 8:00 PM (17:00 - 20:00)
- Slot 4:00 PM - 10:00 PM overlaps with evening window
- Slot starts before window (4pm) but extends into it (5pm-8pm) and beyond (to 10pm)
- This allows scheduling meetings that START within 5pm-8pm window

---

## Form Submission Data

### Form Submission 1: First Meeting (45 minutes)

**Form Fields:**
- **Name**: John Doe
- **Email**: john.doe@example.com
- **Phone**: (optional - can leave empty)
- **Profile Link**: (optional - can leave empty)
- **Notes**: (optional - can leave empty)
- **Preferred Date**: January 6, 2026
- **Preferred Time Window**: Evening
- **Meeting Duration**: 45 minutes

**Expected Result**: ✅ Confirmed
- Meeting scheduled at: **5:00 PM** (start of evening window)
- Meeting ends at: **5:45 PM**
- Remaining slot time: 315 minutes

---

### Form Submission 2: Second Meeting (30 minutes)

**Form Fields:**
- **Name**: Jane Smith
- **Email**: jane.smith@example.com
- **Phone**: (optional)
- **Profile Link**: (optional)
- **Notes**: (optional)
- **Preferred Date**: January 6, 2026
- **Preferred Time Window**: Evening
- **Meeting Duration**: 30 minutes

**Expected Result**: ✅ Confirmed
- Meeting scheduled at: **5:50 PM** (after first meeting + 5 min gap)
- Meeting ends at: **6:20 PM**
- Remaining slot time: 285 minutes

---

### Form Submission 3: Third Meeting (30 minutes)

**Form Fields:**
- **Name**: Bob Johnson
- **Email**: bob.johnson@example.com
- **Phone**: (optional)
- **Profile Link**: (optional)
- **Notes**: (optional)
- **Preferred Date**: January 6, 2026
- **Preferred Time Window**: Evening
- **Meeting Duration**: 30 minutes

**Expected Result**: ✅ Confirmed
- Meeting scheduled at: **6:25 PM** (after second meeting + 5 min gap)
- Meeting ends at: **6:55 PM**
- Remaining slot time: 255 minutes

---

### Form Submission 4: Fourth Meeting (30 minutes)

**Form Fields:**
- **Name**: Alice Brown
- **Email**: alice.brown@example.com
- **Phone**: (optional)
- **Profile Link**: (optional)
- **Notes**: (optional)
- **Preferred Date**: January 6, 2026
- **Preferred Time Window**: Evening
- **Meeting Duration**: 30 minutes

**Expected Result**: ✅ Confirmed
- Meeting scheduled at: **7:00 PM** (after third meeting + 5 min gap)
- Meeting ends at: **7:30 PM**
- **Note**: Meeting extends beyond evening window end (8:00 PM) - this is CORRECT
- Window only constrains START time, not end time
- Remaining slot time: 225 minutes

---

## Quick Reference

### Slot Details:
```
Date: January 6, 2026
Start Time: 4:00 PM
End Time: 10:00 PM
Status: Available
```

### Form Data Template:
```
Name: [Your Name]
Email: [Your Email]
Preferred Date: January 6, 2026
Preferred Time Window: Evening
Meeting Duration: [45 or 30 minutes]
```

---

## What This Tests

1. ✅ Slot overlap detection (4pm slot with 5pm-8pm evening window)
2. ✅ Sequential scheduling (meetings scheduled one after another)
3. ✅ Window start constraint (meetings start within 5pm-8pm)
4. ✅ Window end flexibility (meetings can extend beyond 8pm)
5. ✅ Multiple bookings (no false rejections)

---

## Important Notes

- **Buffer time**: 15 minutes (automatically added to each meeting end)
- **Sequential gap**: 5 minutes (between consecutive bookings)
- **Window constraint**: Only START time must be within 5:00 PM - 8:00 PM
- **End time**: Can extend beyond 8:00 PM (up to slot end at 10:00 PM)
- **Date must match exactly**: January 6, 2026 in both slot and form

---

## Alternative Slot (Starts Within Window)

If you prefer a slot that starts within the evening window:

### Slot Configuration:
- **Date**: January 6, 2026
- **Start Time**: 6:00 PM (18:00)
- **End Time**: 11:00 PM (23:00)
- **Status**: Available
- **Duration**: 5 hours (300 minutes)

This also works because:
- Slot starts at 6:00 PM (within evening window 5:00 PM - 8:00 PM)
- Slot extends beyond window end (to 11:00 PM)
- Meetings can start anywhere from 6:00 PM to 8:00 PM
