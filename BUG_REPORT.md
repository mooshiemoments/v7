# Mooshie Moments - Bug Report

**Review Date:** January 30, 2026
**Reviewer:** Claude
**App Version:** 1.0.0

---

## Critical Bugs

### 1. **PLAY_PULSE_QUESTIONS Constant Conflict** ⚠️ HIGH PRIORITY
**Files:** `src/constants/index.js` (lines 225-246), `src/components/onboarding/PlayPulseScreen.jsx` (lines 24-45), `src/App.jsx` (lines 350-356)

**Issue:** `PLAY_PULSE_QUESTIONS` is defined in THREE different places with DIFFERENT structures:

1. **constants/index.js** exports questions with `{ id, pillar, pillarName, question }` structure
2. **PlayPulseScreen.jsx** defines its own version with `{ question, key }` structure
3. **App.jsx** (line 350-356) defines a THIRD version inside the render function that shadows the imported constant - this one only contains counts (`{ '6-12 months': 3, ... }`)

**Impact:** The PlayPulseScreen uses its own local definition and ignores the imported one from constants. The version in App.jsx shadows the imported constant but only stores counts, not questions.

**Fix:** Consolidate to a single definition in constants/index.js and update all usages.

---

### 2. **Birthday Month Value Comparison Bug** ⚠️ HIGH PRIORITY
**File:** `src/App.jsx` (line 203), `src/components/onboarding/NameDOBScreen.jsx` (line 66)

**Issue:** The month validation uses `onboardingMonth !== ''` to check if a month is selected. However, January is stored as value `0` (zero-indexed), which is falsy in JavaScript.

**Code:**
```javascript
// App.jsx line 203
birthday: onboardingDay && onboardingMonth !== '' && onboardingYear ? { ... } : null
```

**Impact:** If a user selects "January" (value 0), this condition could fail in some edge cases because `0 !== ''` evaluates to `true` (correct), but other parts of the code might compare `month` as truthy/falsy.

**Recommendation:** Use explicit checks like `month !== null && month !== undefined` or `typeof month === 'number'` for clarity.

---

### 3. **Module-Level Mutable State in useActivities.js** ⚠️ MEDIUM-HIGH
**File:** `src/hooks/useActivities.js` (lines 4-19)

**Issue:** Activity arrays are declared as module-level mutable variables (`let activitiesData = []`). This is a React anti-pattern that can cause:
- Stale closure bugs
- Race conditions if multiple components call `loadActivitiesFromJSON()` simultaneously
- State not being properly isolated between component instances

**Code:**
```javascript
let activitiesData = [];
let toysActivities = [];
// ... more mutable module-level state
```

**Impact:** Could cause unpredictable behavior, especially with React's Strict Mode double-rendering.

**Fix:** Move state inside the hook using `useState` or use a proper state management solution.

---

## Medium Priority Bugs

### 4. **ConfettiSimple Renders with Random Values Each Time**
**File:** `src/components/common/index.jsx` (lines 104-122)

**Issue:** `ConfettiSimple` calls `Math.random()` directly during render without memoization:
```javascript
style={{
  left: `${Math.random() * 100}%`,  // Called every render!
  ...
}}
```

**Impact:** Confetti particles will reposition randomly on every re-render, causing a janky visual experience.

**Note:** The `Confetti` component (lines 68-101) correctly uses `useMemo` to fix this. `ConfettiSimple` should be updated or deprecated.

---

### 5. **FeedbackModal Missing `profile` Prop Handling**
**File:** `src/components/modals/FeedbackModal.jsx` (line 16)

**Issue:** The component destructures `profile` but the parent in `App.jsx` (line 679-684) doesn't pass it:
```javascript
{showFeedbackModal && (
  <FeedbackModal
    activity={selectedActivity}
    onSubmit={(feedback) => {...}}
    onClose={() => setShowFeedbackModal(false)}
  />  // Missing: profile={profile}
)}
```

**Impact:** The modal will show "Your little one" instead of the child's actual name.

---

### 6. **Unused Imports and Dead Code**
**Files:** Multiple

**Examples:**
- `HomeScreen.jsx`: Many imported icons are unused (`Menu`, `Settings`, etc.)
- `DiscoverScreen.jsx`: Sample data is hardcoded and never uses the `allActivities` prop for "New This Month"

---

### 7. **PlayScreen Uses Hardcoded Child Profile**
**File:** `src/components/screens/PlayScreen.jsx` (lines 104-107, 320-321)

**Issue:** The component defines a hardcoded `CHILD_PROFILE` constant and ignores the `profile` prop passed from the parent:
```javascript
const CHILD_PROFILE = {
  name: 'Emma',
  age: '18mo',
};
// Later in render:
Picked for {CHILD_PROFILE.name}, {CHILD_PROFILE.age}  // Always shows "Emma, 18mo"
```

**Impact:** Shows "Emma" instead of the actual child's name.

---

### 8. **HomeScreen Always Shows Hardcoded Activity Count**
**File:** `src/components/screens/HomeScreen.jsx` (line 334)

**Issue:** The header always says "4 activities picked just for you" regardless of actual count.

---

## Low Priority / Code Quality Issues

### 9. **Duplicate Color Constants**
**Issue:** `COLORS` is defined separately in almost every component file instead of importing from constants. This makes it hard to maintain brand consistency and causes file bloat.

**Affected Files:**
- HomeScreen.jsx (lines 38-49)
- DiscoverScreen.jsx (lines 31-43)
- PlayScreen.jsx (lines 26-38)
- ActivityDetail.jsx (lines 31-42)
- NameDOBScreen.jsx (lines 4-16)
- PlayPulseScreen.jsx (lines 8-19)

---

### 10. **Missing Error Boundaries**
**File:** `src/App.jsx`, `src/main.jsx`

**Issue:** No React error boundaries are implemented. If any component throws an error, the entire app will crash.

---

### 11. **No Loading State for Images**
**Files:** Multiple screen components

**Issue:** Images load with no skeleton/placeholder, causing layout shift.

---

### 12. **localStorage Operations Not Wrapped in Try-Catch**
**File:** `src/App.jsx` (lines 154-171)

**Issue:** localStorage operations could throw in private browsing mode or when storage is full. The init function has try-catch, but the save effects (lines 183-193) don't.

---

## Recommendations Summary

1. **Immediately fix** the PLAY_PULSE_QUESTIONS conflict - this is likely causing onboarding bugs
2. **Consolidate** COLORS to a single import source
3. **Pass `profile` prop** to FeedbackModal in App.jsx
4. **Replace hardcoded** CHILD_PROFILE in PlayScreen with actual profile data
5. **Deprecate** ConfettiSimple or fix it to use useMemo
6. **Add error boundaries** around the main app
7. **Refactor useActivities.js** to avoid module-level mutable state
