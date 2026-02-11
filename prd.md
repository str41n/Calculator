# Calculator - Product Requirements Document

## Overview
A clean, responsive basic calculator built as a single HTML page with embedded CSS and JS. Supports mathematical operator precedence (PEMDAS), parentheses, and a modern dark/light UI with blue accents.

---

## Features

### Core Arithmetic
- Addition, subtraction, multiplication, division
- Decimal point support
- Percentage calculation
- Sign toggle (+/-)
- Parentheses for grouping: `(` and `)`
- Mathematical operator precedence (PEMDAS): `2 + 3 * 4 = 14`

### Display
- **Primary display**: Current input / result, auto-shrinking font to fit any number length
- **Secondary display**: Current expression being built (e.g., `12 + (5 * 3)`)
- Thousand separator with commas (e.g., `1,234,567`)
- Auto-fit precision: show max digits that fit, switch to scientific notation for very large/small numbers
- Floating-point fix: round to eliminate artifacts (e.g., `0.1 + 0.2 = 0.3`, not `0.30000000000000004`)
- Click/tap on display to copy result to clipboard (with brief tooltip confirmation)

### Button Layout

| Row | Col 1 | Col 2 | Col 3 | Col 4 |
|-----|-------|-------|-------|-------|
| 1   | (     | )     | Backspace | (empty or merge) |
| 2   | AC    | +/-   | %     | /     |
| 3   | 7     | 8     | 9     | x     |
| 4   | 4     | 5     | 6     | -     |
| 5   | 1     | 2     | 3     | +     |
| 6   | 0 (span 2) | .  | =     |       |

### Button Styling
- **Number buttons**: Dark gray
- **Operator buttons (+, -, x, /, %)**: Lighter/outlined style
- **= button**: Solid blue (filled accent), visually distinct
- **Utility row ((, ), backspace)**: Lighter gray
- **AC, +/-**: Top row style
- **Shape**: Fully rounded / pill-shaped
- **0 button**: Spans 2 columns

### Behavior
- **Operator precedence**: Full PEMDAS evaluation when `=` is pressed
- **Expression building**: User builds expression visually (e.g., `5 + 3 * (2 - 1)`) then presses `=`
- **Operator replacement**: Pressing a new operator replaces the last one if no digit was entered
- **Repeated =**: Re-applies the last operation on the result
- **AC**: Clears all state (expression, result, operator)
- **Backspace**: Deletes the last character/token from the expression
- **Division by zero**: Shows "Error"
- **After = with new operator**: Continues from the result

### Keyboard Support
- Digits `0-9` input numbers
- Operators `+`, `-`, `*`, `/` insert operators
- `Enter` = evaluate (`=`)
- `Escape` = clear all (`AC`)
- `Backspace` = delete last character
- `(` and `)` for parentheses
- `.` for decimal
- `%` for percentage
- **Visual feedback**: Pressing a key highlights the corresponding on-screen button

### Copy to Clipboard
- Click/tap on the result display to copy the current value
- Brief tooltip or flash animation confirms the copy

---

## Visual Design

### Theme
- **Default**: Dark theme
- **Toggle**: Sun/moon icon button to switch between dark and light themes
- **Dark**: Deep navy background (`#1a1a2e`), calculator body (`#16213e`)
- **Light**: Soft white/gray background, lighter button colors

### Accent Color
- **Blue** for operator highlights and the `=` button (solid fill)

### Typography
- Monospace font for display (numbers)
- Sans-serif for button labels

### Animations
- Subtle hover glow on buttons
- Gentle press feedback (slight scale/brightness shift)
- Smooth theme transition

### Responsiveness
- Full responsive: fills available space up to a `max-width`
- Scales with viewport on both desktop and mobile
- CSS Grid for button layout

---

## Mobile Experience
- App-like behavior: `viewport` meta tag to prevent zoom, fill screen height, no scroll
- Touch-friendly button sizing
- Visual-only feedback (no sound or haptic)

---

## Branding
- Page title: "Calculator"
- Favicon: Calculator emoji (inline SVG/data URI, no extra files)

---

## Technical Details
- **Single file**: `index.html` containing all HTML, CSS, and JS
- **No dependencies**: Pure vanilla HTML/CSS/JS
- **Floating-point handling**: Round results to eliminate precision artifacts
- **Expression parsing**: Build expression string, evaluate with proper PEMDAS (custom parser or safe `Function` evaluation)
- **Thousand separators**: Format display numbers with commas via `toLocaleString` or custom formatter
- **Font scaling**: Dynamically shrink font size when number exceeds display width
- **Browser support**: All modern browsers (Chrome, Firefox, Safari, Edge)

---

## Out of Scope
- Scientific functions (sin, cos, log, etc.)
- Memory functions (M+, M-, MR, MC)
- Calculation history panel
- Drag-and-drop or resizable window
- Backend, storage, or PWA features
- Sound or haptic feedback
