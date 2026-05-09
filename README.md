
# 🖱️ Custom Cursor – Smooth Animated Mouse Trailer

A lightweight, zero‑dependency JavaScript module that replaces the default cursor with a smooth, animated custom cursor. Features inertia‑based movement, automatic scaling on interactive elements, and a beautiful blurred circular design.

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Live Demo](#live-demo)
4. [Quick Start](#quick-start)
5. [How It Works](#how-it-works)
   - [Inertia Animation](#inertia-animation)
   - [Interactive Detection](#interactive-detection)
   - [Visibility Management](#visibility-management)
6. [Customization](#customization)
   - [Size & Appearance](#size--appearance)
   - [Animation Smoothness](#animation-smoothness)
   - [Interactive Elements](#interactive-elements)
7. [API Reference](#api-reference)
8. [Browser Support](#browser-support)
9. [Performance Optimizations](#performance-optimizations)
10. [Usage Examples](#usage-examples)
11. [Troubleshooting](#troubleshooting)
12. [Accessibility Considerations](#accessibility-considerations)

---

## Overview

The **Custom Cursor** script creates an elegant circular cursor that follows the mouse with a smooth, delayed motion (inertia effect). It automatically enlarges and changes color when hovering over clickable elements (links, buttons, inputs, etc.), providing satisfying visual feedback.

The script is fully self-contained, requires no external libraries, and respects devices without a precise pointing device (touch screens) by automatically disabling itself.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| **Smooth Inertia** | Cursor follows with natural, lag-free motion |
| **Interactive Detection** | Auto-detects `a`, `button`, `input`, and custom elements |
| **Visual Feedback** | Enlarges + changes color on hover |
| **Auto Disable** | Detects touch devices (`pointer:fine`) |
| **Clean Animation** | Uses `requestAnimationFrame` for 60fps performance |
| **Edge Handling** | Disappears when mouse leaves the window |
| **Zero Dependencies** | Pure vanilla JavaScript |
| **Customizable** | Easily tweak size, colors, smoothness |
| **RTL Compatible** | Works with any text direction |

---

## Live Demo

### Basic Interactive Elements

```html
<a href="#">Hover me (link)</a>
<button>Click me (button)</button>
<input type="submit" value="Submit" />
<div data-cursor-hover>Custom hover zone</div>
```

When hovering over any of these elements, the cursor:
- Grows from 50px → 70px
- Changes border color from black → red
- Slightly scales up (1.1x)

---

## 🚀 Quick Start

### 1. Include the Script

Copy the script into your HTML file or save as a separate `.js` file.

```html
<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Website</title>
</head>
<body>
  <a href="#">Home</a>
  <button>Click Me</button>

  <script src="custom-cursor.js"></script>
</body>
</html>
```

### 2. No Additional Configuration Needed

The cursor works immediately after page load.

---

## ⚙️ How It Works

### Inertia Animation

The cursor doesn't jump directly to the mouse position. Instead, it uses an **easing formula** to create smooth, fluid motion:

```javascript
const dx = targetX - currentX;
const dy = targetY - currentY;

currentX += dx * 0.25;  // Smoothing factor
currentY += dy * 0.25;
```

- **Smoothing factor** (0.25): Lower = more lag/smoother, higher = more responsive
- The animation loop runs at ~60fps using `requestAnimationFrame`
- Animation stops automatically when the cursor reaches its target

### Interactive Detection

The script detects interactive elements using two methods:

#### Method 1: `mousemove` with `elementFromPoint`

```javascript
const element = document.elementFromPoint(e.clientX, e.clientY);
const isLink = element?.closest('a, button, [role="button"], input, [data-cursor-hover]');
```

#### Method 2: `mouseover` / `mouseout` event delegation

```javascript
document.addEventListener("mouseover", (e) => {
  const isLink = e.target.closest?.(selectors);
  if (isLink && !isHoveringLink && isVisible) enlargeCursor();
});
```

**Detected elements by default:**
- `<a>` – Anchor links
- `<button>` – Button elements
- `[role="button"]` – ARIA buttons
- `<input>` – Input fields
- `[data-cursor-hover]` – Custom attribute for any element

### Visibility Management

| Event | Behavior |
|-------|----------|
| `mouseleave` document | Cursor hides (scale 0), animation stops |
| `mouseenter` document | Cursor reappears (scale 1) |
| Cursor moves | Becomes visible (scale 1) |

### Touch Device Detection

```javascript
if (!matchMedia("(any-pointer:fine)").matches) return;
```

- `any-pointer:fine` – Detects devices with precise pointing (mouse, stylus)
- Touch screens (`any-pointer:coarse`) – Script exits silently

---

## 🎨 Customization

### Size & Appearance

Modify the `cursor.style.cssText` block:

```javascript
cursor.style.cssText = `
  position: fixed;
  width: 50px;              /* ← Change default size */
  height: 50px;             /* ← Change default size */
  border: 3px solid #000;   /* ← Border color & thickness */
  border-radius: 50%;
  pointer-events: none;
  transform: scale(1) translate(0, 0);
  transition: transform 0.2s cubic-bezier(0.2, 0.9, 0.4, 1.1), width 0.3s ease, height 0.3s ease;
  left: -9999px;
  top: -9999px;
  z-index: 99999;
  will-change: transform, left, top;
  backdrop-filter: blur(2px);  /* ← Blur effect */
  background: rgba(0,0,0,0.05); /* ← Background transparency */
`;
```

### Hover State Customization

Modify `enlargeCursor()` and `resetCursor()` functions:

```javascript
function enlargeCursor() {
  isHoveringLink = true;
  cursor.style.width = "70px";        // Hover size
  cursor.style.height = "70px";
  cursor.style.transform = "scale(1.1)";
  cursor.style.borderColor = "#ff4444"; // Hover border color
  cursor.style.background = "rgba(255,68,68,0.1)";
  cursor.style.backdropFilter = "blur(4px)"; // Extra effect
}

function resetCursor() {
  isHoveringLink = false;
  cursor.style.width = originalWidth + "px";
  cursor.style.height = originalHeight + "px";
  cursor.style.transform = "scale(1)";
  cursor.style.borderColor = "#000";
  cursor.style.background = "rgba(0,0,0,0.05)";
}
```

### Animation Smoothness

Adjust the easing factor in the `animate()` function:

```javascript
currentX += dx * 0.15;  // Slower, smoother
currentX += dx * 0.35;  // Faster, more responsive
```

### Interactive Selectors

Modify the selector string to include more elements:

```javascript
const selectors = 'a, button, [role="button"], input, [data-cursor-hover], .clickable, [tabindex], summary, details';
```

---

## 📚 API Reference

### Global Functions

| Function | Description |
|----------|-------------|
| `window.cleanupCustomCursor()` | Removes the custom cursor and cleans up event listeners |

### Internal Functions (Not Exposed)

| Function | Purpose |
|----------|---------|
| `animate()` | RAF loop for smooth cursor movement |
| `scheduleUpdate(x, y)` | Sets target position and starts animation |
| `enlargeCursor()` | Changes cursor appearance on hover |
| `resetCursor()` | Restores cursor to default state |
| `onMouseMove(e)` | Handles mouse movement |
| `onMouseLeave()` | Hides cursor when mouse leaves window |
| `onMouseEnter()` | Shows cursor when mouse enters window |

### Event Listeners

| Event | Target | Behavior |
|-------|--------|----------|
| `mousemove` | `document` | Updates cursor position + detects interactives |
| `mouseleave` | `document` | Hides cursor + stops animation |
| `mouseenter` | `document` | Shows cursor |
| `mouseover` | `document` | Detects hover on interactive elements |
| `mouseout` | `document` | Detects leaving interactive elements |

---

## 🌐 Browser Support

| Browser | Minimum Version | Support |
|---------|----------------|---------|
| Chrome | 61+ | ✅ Full |
| Firefox | 60+ | ✅ Full |
| Safari | 13+ | ✅ Full |
| Edge | 79+ | ✅ Full |
| Opera | 48+ | ✅ Full |
| iOS Safari | 13+ | ⚠️ Auto‑disabled |
| Android Chrome | 80+ | ⚠️ Auto‑disabled |

**Required APIs:**
- `matchMedia()` with `any-pointer:fine`
- `requestAnimationFrame`
- `elementFromPoint()`
- `closest()` (supports shadow DOM)

### Touch Devices

The script automatically disables itself on devices that don't support a "fine" pointer (touch screens, stylus with coarse detection). Users will see the default cursor.

---

## ⚡ Performance Optimizations

| Optimization | Implementation |
|--------------|----------------|
| **Animation stop** | RAF stops when cursor reaches target |
| **Passive events** | Mouse events are passive by default |
| **No layout thrashing** | `will-change: transform` hints browser |
| **Minimal DOM updates** | Only updates `left`/`top`/`transform` |
| **Efficient targeting** | Uses `closest()` + `elementFromPoint` |
| **Debounced detection** | No unnecessary recalculations |

---

## 📝 Usage Examples

### Example 1: Basic Integration

```html
<!DOCTYPE html>
<html>
<body>
  <a href="#">Link</a>
  <button>Button</button>
  
  <script>
    // Copy the entire IIFE script here
  </script>
</body>
</html>
```

### Example 2: Custom Hover Elements

```html
<div data-cursor-hover class="card">
  Hover over this card to see cursor grow
</div>
```

### Example 3: Different Hover Colors for Different Elements

```javascript
// Add custom class detection
document.addEventListener("mouseover", (e) => {
  const isDanger = e.target.closest('.danger-btn');
  if (isDanger) {
    cursor.style.borderColor = "#ff0000";
    cursor.style.background = "rgba(255,0,0,0.2)";
  } else {
    cursor.style.borderColor = "#000";
    cursor.style.background = "rgba(0,0,0,0.05)";
  }
});
```

### Example 4: Disable on Specific Elements

```javascript
document.addEventListener("mouseover", (e) => {
  const isVideo = e.target.closest('video');
  if (isVideo) {
    cursor.style.opacity = "0"; // Hide cursor on video
  }
});

document.addEventListener("mouseout", (e) => {
  const isVideo = e.target.closest('video');
  if (isVideo) {
    cursor.style.opacity = "1";
  }
});
```

### Example 5: Cleanup on Dynamic Content Removal

```javascript
// Before removing the main content or navigating away
window.cleanupCustomCursor();

// Re-initialize later if needed
// (Re-run the IIFE code)
```

---

## 🔧 Troubleshooting

### Issue: Cursor doesn't appear

**Solutions:**
- Check if device supports `any-pointer:fine`
- Ensure script runs after DOM is ready
- Check console for errors
- Verify `document.body` exists

```javascript
// Wrap in DOMContentLoaded if needed
document.addEventListener("DOMContentLoaded", function() {
  // Your cursor script here
});
```

### Issue: Cursor lags too much

**Solution:** Increase the smoothing factor:

```javascript
currentX += dx * 0.35; // Higher = more responsive
```

### Issue: Cursor jumps or stutters

**Solution:** Reduce the smoothing factor or check for other animations:

```javascript
currentX += dx * 0.2; // Smoother but more lag
```

### Issue: Cursor not detecting custom elements

**Solution:** Add your custom selector:

```javascript
const selectors = 'a, button, [role="button"], input, [data-cursor-hover], .my-custom-class';
```

### Issue: Cursor visible on touch devices

**Solution:** The `matchMedia` check should auto-disable. If not, force check:

```javascript
if (!matchMedia("(any-pointer:fine)").matches) {
  console.log("Touch device detected, disabling custom cursor");
  return;
}
```

### Issue: Cursor disappears on iframes or shadow DOM

**Solution:** The script only tracks `document` events. For iframes, inject separately.

---

## ♿ Accessibility Considerations

| Consideration | Implementation |
|---------------|----------------|
| **Touch devices** | Script auto‑disables (default cursor visible) |
| **Pointer precision** | Requires `any-pointer:fine` |
| **Reduced motion** | Respects `prefers-reduced-motion` (can be added) |
| **Keyboard navigation** | Custom cursor doesn't interfere |
| **Screen readers** | No negative impact (visual only) |

### Add prefers-reduced-motion support

```javascript
const reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
const smoothing = reduceMotion ? 0.8 : 0.25; // Faster response for reduced motion
```

---

## 🧹 Cleanup

To remove the custom cursor and restore default behavior:

```javascript
window.cleanupCustomCursor();
```

This function:
- Removes all event listeners
- Removes the cursor DOM element
- Cancels any running animations

---

## 📄 License

MIT – Free for personal and commercial projects.

---

## 🙌 Credits

Built with pure JavaScript. Optimized for smooth 60fps animations and responsive hover detection.

---

## 📞 Support

For issues or questions:
1. Check browser console for errors
2. Verify the device has a mouse/stylus (not touch)
3. Ensure no CSS is interfering with `fixed` positioning
4. Test with default settings first

---

**Give your website a premium, smooth cursor experience! 🖱️✨**
```