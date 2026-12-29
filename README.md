# Student Directory Viewer (IT 313 – Laboratory 6)

A React Native (Expo) screen built to demonstrate React Native's core components (`View`, `Text`, `Image`, `ScrollView`, `TextInput`, and `Pressable`) in a practical academic advising app.

## Problem Overview

The IT 313 registrar provided a list of students who need academic advising this term. This application lets an adviser:

- Browse a scrollable list of student cards displaying each student's photo, full name, and year level.
- Search students in real time (case-insensitive filtering by name).
- Flag or unflag individual students for academic advising with clear pressed and toggled visual feedback.

## Component Structure

```text
lab6/
├── App.js                        # Root entry component that renders StudentDirectory
├── components/
│   ├── StudentDirectory.js       # Parent container managing state, search, and list rendering
│   └── StudentCard.js            # Reusable child component rendering one student row
└── README.md
```

### `StudentDirectory` (`components/StudentDirectory.js`)
- **State ownership:** Holds the `students` array (initialized with `flagged: false` for each student) and the `query` search string in React state using `useState`.
- **Search (`TextInput`):** Renders a controlled `TextInput` above the list bound to `query` via `value` and `onChangeText`, filtering students case-insensitively by name.
- **Scrollable list (`ScrollView`):** Renders one `StudentCard` per matching student using `.map()` with a stable `key={student.id}`.
- **State updates:** Passes `handleToggleFlag` down to each card so pressing a card's flag button immutably toggles that student's `flagged` boolean in parent state.

### `StudentCard` (`components/StudentCard.js`)
- **Props:** Receives `id`, `name`, `year`, `photoUrl`, `flagged`, and `onToggleFlag`.
- **Layout (`View`, `Image`, `Text`):** Uses Flexbox (`flexDirection: 'row'`, `alignItems: 'center'`) to align the student's circular avatar (`Image` with explicit `width: 52`, `height: 52`, `borderRadius: 26`), name/year `Text` elements, and the flag button side by side.
- **Interaction (`Pressable`):** Implements a "Flag for Advising" button whose `style` prop is a function `({ pressed }) => [...]` that reflects both active press feedback (`pressed`) and the student's `flagged` state.

## How to Run the App

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the Expo development server:**
   ```bash
   npx expo start
   ```

3. **Open the app:**
   - Scan the QR code with the **Expo Go** app on your phone (Android or iOS), **or**
   - Press `a` for Android emulator, `i` for iOS simulator, or `w` to preview in a web browser.
