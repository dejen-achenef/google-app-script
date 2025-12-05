# Evening Window Test - Slot and Form Data

## Test Slot Configuration

Use this slot to test evening window functionality (similar to morning test):

### Slot Details for January 5, 2026:
- **Date**: January 5, 2026 (Monday)
- **Start Time**: 4:00 PM (16:00)
- **End Time**: 10:00 PM (22:00)
- **Status**: Available
- **Duration**: 6 hours (360 minutes)

**IMPORTANT**: Make sure the date matches exactly what you enter in the form!

**Why this works**: 
- Evening window is 5:00 PM - 8:00 PM (17:00 - 20:00)
- Slot 4:00 PM - 10:00 PM overlaps with evening window
- Slot starts before window but extends into and beyond it
- This tests the same logic we fixed for morning windows

---

## Form Submission Test Data

### Test 1: First Meeting (45 minutes)
Submit a form with:
- **Name**: Test User 1
- **Email**: test1@example.com
- **Preferred Date**: January 5, 2026
- **Preferred Time Window**: Evening
- **Meeting Duration**: 45 minutes
- **Phone**: (optional)
- **Profile**: (optional)
- **Notes**: (optional)

**Expected Result**: ✅ Confirmed
- Meeting should start at 5:00 PM (beginning of evening window)
- Meeting ends at 5:45 PM
- Remaining time: 315 minutes

---

### Test 2: Second Meeting (30 minutes)
Submit another form with:
- **Name**: Test User 2
- **Email**: test2@example.com
- **Preferred Date**: January 5, 2026
- **Preferred Time Window**: Evening
- **Meeting Duration**: 30 minutes
- **Phone**: (optional)
- **Profile**: (optional)
- **Notes**: (optional)

**Expected Result**: ✅ Confirmed
- Meeting should start at 5:45 PM + 5 min gap = 5:50 PM (after first meeting)
- Meeting ends at 6:20 PM
- Remaining time: 285 minutes

---

### Test 3: Third Meeting (30 minutes)
Submit another form with:
- **Name**: Test User 3
- **Email**: test3@example.com
- **Preferred Date**: January 5, 2026
- **Preferred Time Window**: Evening
- **Meeting Duration**: 30 minutes
- **Phone**: (optional)
- **Profile**: (optional)
- **Notes**: (optional)

**Expected Result**: ✅ Confirmed
- Meeting should start at 6:20 PM + 5 min gap = 6:25 PM (after second meeting)
- Meeting ends at 6:55 PM
- Remaining time: 255 minutes

---

### Test 4: Fourth Meeting (30 minutes)
Submit another form with:
- **Name**: Test User 4
- **Email**: test4@example.com
- **Preferred Date**: January 5, 2026
- **Preferred Time Window**: Evening
- **Meeting Duration**: 30 minutes
- **Phone**: (optional)
- **Profile**: (optional)
- **Notes**: (optional)

**Expected Result**: ✅ Confirmed
- Meeting should start at 6:55 PM + 5 min gap = 7:00 PM (after third meeting)
- Meeting ends at 7:30 PM
- Note: Meeting extends beyond evening window end (8:00 PM) - this is CORRECT behavior
- Window only constrains START time, not end time

---

## Alternative Test Slot (Starts Within Window)

If you want to test a slot that starts within the evening window:

### Slot Details:
- **Date**: December 29, 2025
- **Start Time**: 6:00 PM (18:00)
- **End Time**: 11:00 PM (23:00)
- **Status**: Available
- **Duration**: 5 hours (300 minutes)

**Why this works**:
- Slot starts at 6:00 PM (within evening window 5:00 PM - 8:00 PM)
- Slot extends beyond window end (to 11:00 PM)
- Tests that meetings can extend beyond window end

---

## What to Verify

1. ✅ Slot 4:00 PM - 10:00 PM is accepted for evening preference
2. ✅ First meeting starts at 5:00 PM (window start)
3. ✅ Subsequent meetings schedule sequentially after previous ones
4. ✅ Meetings can extend beyond 8:00 PM (window end)
5. ✅ Multiple bookings work correctly (no false rejections)
6. ✅ Free range calculation works correctly

---

## Notes

- Buffer time: 15 minutes (added to each meeting end)
- Sequential gap: 5 minutes (between consecutive bookings)
- Window constraint: Only START time must be within 5:00 PM - 8:00 PM
- End time: Can extend beyond 8:00 PM (up to slot end)
