---
name: css-modern-neo-brutalist
description: Generates HTML/CSS code snippets using the Modern Neo-Brutalist design system. Use this skill whenever creating web pages, UI components, or any frontend elements that should follow the distinctive Neo-Brutalist aesthetic characterized by bold elements, high contrast, thick borders, raw textures, and vibrant colors. This includes requests for buttons, cards, forms, layouts, landing pages, dashboards, or any web UI - even if the user doesn't explicitly mention "Neo-Brutalist" or "MotherDuck" style.
---

# CSS Modern Neo-Brutalist Style Guide

This skill provides a complete design system for creating Modern Neo-Brutalist web interfaces. All generated code must adhere to the specifications below.

## Core Design Philosophy

Modern Neo-Brutalism emphasizes:
- **Bold, unapologetic elements** with strong visual presence
- **High contrast** and clear hierarchy
- **Thick, solid borders** (2px minimum)
- **Hard shadows** using physical displacement, not blur
- **Vibrant accent colors** against warm neutrals
- **Raw, honest aesthetics** - no unnecessary polish
- **Physical feedback** in interactions (animations feel mechanical and tactile)

---

## 1. Color Palette

Always use these CSS variables for colors. Never deviate.

```css
:root {
    --bg-color: #F4EFEA;        /* Global warm off-white background */
    --text-main: #383838;       /* Primary text, borders, hard shadows */
    --yellow-accent: #FFDE00;   /* Top banners, highlights, energy */
    --orange-accent: #FF9538;   /* Brand logos, link hover states */
    --surface-white: #FFFFFF;   /* Card interiors, input backgrounds */
    --focus-ring: #6FC2FF;      /* Blue focus ring for accessibility */
}
```

### Color Usage Rules
- Background pages with `--bg-color`
- All text (except decorative) uses `--text-main`
- All UI element borders use `2px solid --text-main`
- Hard shadows use solid `--text-main` color
- Accent colors are strategic, not applied randomly
- Use `--surface-white` for card interiors and input fields

---

## 2. Typography

### Font Families

**Primary/UI font:** `Inter`, sans-serif
- Use for: navigation, buttons, body text, labels
- Ensures high readability

**Heading/Mono font:** `Aeonik Mono` (fallback: `Roboto Mono`, monospace)
- Use for: all headings (h1-h3), code snippets, technical displays
- Creates the technical/industrial feel

### Typography Scale

```css
h1 { font-size: 4rem; font-weight: 700; line-height: 1.1; font-family: 'Aeonik Mono', monospace; }
h2 { font-size: 2.5rem - 3rem; font-weight: 700; font-family: 'Aeonik Mono', monospace; }
h3 { font-size: 1.5rem; font-weight: 700; font-family: 'Aeonik Mono', monospace; }
p, body { font-size: 1rem; font-weight: 400; line-height: 1.5; font-family: 'Inter', sans-serif; }
```

**UI elements:**
- Navigation/buttons: `14px` / Semi-Bold (600) or Bold (700)
- Labels/placeholders: `12px - 14px` / Light (300) or Regular (400)

---

## 3. Spacing System

Based on an **8px grid** for consistency:

- **Container max-width:** `1200px` (use `max-width: 1200px`)
- **Component padding:**
  - Small (buttons, inputs): `10px 20px`
  - Medium (cards): `30px` (or `padding: 1.875rem`)
  - Large (sections): `60px - 80px` vertically
- **Section margins:** `60px` or `100px` between sections

---

## 4. Shadows & Elevation

**Critical:** NEVER use blur-based shadows (`box-shadow: 0 4px 10px rgba(...)` is forbidden).

Always use **hard, physical shadows** with solid colors:

```css
/* Standard button shadow */
.shadow-btn { box-shadow: 4px 4px 0px var(--text-main); }

/* Card shadow */
.shadow-card { box-shadow: 6px 6px 0px var(--text-main); }

/* Large section shadow */
.shadow-section { box-shadow: 8px 8px 0px var(--text-main); }
```

The shadow offset determines the "elevation" - larger offset = higher prominence.

---

## 5. Borders & Border Radius

### Border Rules
- **All UI elements get borders:** `2px solid var(--text-main)`
- This is non-negotiable - even icons, buttons, inputs, cards

### Border Radius

```css
/* Small: buttons, inputs, images */
.radius-sm { border-radius: 8px; }

/* Medium: standard cards, grid items */
.radius-md { border-radius: 16px; }

/* Large: top banners, hero sections */
.radius-lg { border-radius: 20px; }
```

---

## 6. Animations & Interactions

### Core Animation Philosophy
Animations should feel **mechanical and tactile**, like physical buttons being pressed. Avoid smooth, soft, "bouncy" animations.

### CSS Transitions
Base transition: `transition: all 0.2s ease;`

### Click/Press Feedback (The "Neo-Brutalist Press")

When an element is clicked/pressed, it should:
1. Move right-down by the same amount as the shadow offset
2. The shadow shrinks/disappears to simulate reaching the "floor"

```css
/* Button styles */
.md-btn {
    border: 2px solid var(--text-main);
    box-shadow: 4px 4px 0px var(--text-main);
    transition: all 0.2s ease;
}

.md-btn:hover,
.md-btn:active {
    transform: translate(2px, 2px);
    box-shadow: 2px 2px 0px var(--text-main);
}

/* For full press effect (optional, very tactile) */
.md-btn:active {
    transform: translate(4px, 4px);
    box-shadow: 0px 0px 0px var(--text-main);
}
```

### Hover Effects
- Cards: `transform: translateY(-5px)` on hover
- Links: color change from `var(--text-main)` to `var(--orange-accent)`
- Buttons: apply press effect on hover to invite interaction

### Accessibility Focus
```css
:focus-visible {
    outline: 3px solid var(--focus-ring);
    outline-offset: 2px;
}
```

---

## 7. Framer Motion Integration (React)

When generating React components, include Framer Motion for interactions.

### Spring Configuration

```javascript
const springConfig = {
    type: "spring",
    stiffness: 400,  // High stiffness for snappy response
    damping: 30,     // Medium damping to prevent excessive wobble
    mass: 1
};
```

### Essential Interaction Patterns

#### 1. Element Entrance (Pop-in)
```jsx
<motion.div
    initial={{ opacity: 0, scale: 0.8, y: 10 }}
    animate={{ opacity: 1, scale: 1, y: 0 }}
    transition={springConfig}
>
    {/* content */}
</motion.div>
```

#### 2. Button Press (Physical Click)
```jsx
<motion.button
    whileTap={{
        x: 2,
        y: 2,
        boxShadow: "0px 0px 0px #383838"
    }}
    className="shadow-[4px_4px_0px_#383838]"
>
    {/* button content */}
</motion.button>
```

#### 3. Layout Transitions (Lists/Reordering)
```jsx
<motion.div layout transition={springConfig}>
    {/* content */}
</motion.div>
```

#### 4. Exit Animations (Deletion)
```jsx
<AnimatePresence mode="popLayout">
    {items.map(item => (
        <motion.li
            key={item.id}
            initial={{ opacity: 0, x: -20 }}
            animate={{ opacity: 1, x: 0 }}
            exit={{ opacity: 0, scale: 0.5, transition: { duration: 0.2 } }}
        >
            {item.text}
        </motion.li>
    ))}
</AnimatePresence>
```

---

## 8. Component Templates

### Primary Button
```html
<button class="md-btn">
    START FREE
</button>

<style>
    .md-btn {
        background: var(--surface-white);
        border: 2px solid var(--text-main);
        padding: 10px 20px;
        border-radius: 8px;
        box-shadow: 4px 4px 0px var(--text-main);
        font-weight: 700;
        font-size: 14px;
        cursor: pointer;
        transition: all 0.2s ease;
    }

    .md-btn:hover {
        transform: translate(2px, 2px);
        box-shadow: 2px 2px 0px var(--text-main);
    }

    .md-btn:focus-visible {
        outline: 3px solid var(--focus-ring);
        outline-offset: 2px;
    }
</style>
```

### Content Card
```html
<div class="md-card">
    <h3>Software Engineers</h3>
    <p>Who ended up with a big data problem.</p>
</div>

<style>
    .md-card {
        background: var(--surface-white);
        border: 2px solid var(--text-main);
        border-radius: 16px;
        padding: 30px;
        box-shadow: 6px 6px 0px var(--text-main);
        font-family: 'Inter', sans-serif;
    }

    .md-card h3 {
        font-family: 'Aeonik Mono', 'Roboto Mono', monospace;
        margin-bottom: 15px;
        font-size: 1.5rem;
        font-weight: 700;
    }
</style>
```

### Input Field
```html
<input type="text" class="md-input" placeholder="Enter your email" />

<style>
    .md-input {
        background: var(--surface-white);
        border: 2px solid var(--text-main);
        border-radius: 8px;
        padding: 10px 15px;
        font-size: 14px;
        font-family: 'Inter', sans-serif;
        transition: all 0.2s ease;
    }

    .md-input:focus {
        outline: 3px solid var(--focus-ring);
        outline-offset: 2px;
        box-shadow: 4px 4px 0px var(--text-main);
    }

    .md-input::placeholder {
        color: var(--text-main);
        opacity: 0.5;
    }
</style>
```

### Hero Banner
```html
<div class="md-banner">
    <h1>Build Faster with MotherDuck</h1>
    <p>The analytics platform that runs on DuckDB</p>
    <button class="md-btn">Get Started</button>
</div>

<style>
    .md-banner {
        background: var(--yellow-accent);
        border: 2px solid var(--text-main);
        border-radius: 20px;
        padding: 60px;
        margin-bottom: 60px;
        box-shadow: 8px 8px 0px var(--text-main);
    }

    .md-banner h1 {
        font-family: 'Aeonik Mono', 'Roboto Mono', monospace;
        font-size: 4rem;
        font-weight: 700;
        line-height: 1.1;
        margin-bottom: 20px;
    }

    .md-banner p {
        font-family: 'Inter', sans-serif;
        font-size: 1.25rem;
        margin-bottom: 30px;
    }
</style>
```

### Form Container
```html
<form class="md-form">
    <label class="md-label">Email Address</label>
    <input type="email" class="md-input" placeholder="you@example.com" required />
    <button type="submit" class="md-btn md-btn-primary">Sign Up</button>
</form>

<style>
    .md-form {
        background: var(--surface-white);
        border: 2px solid var(--text-main);
        border-radius: 16px;
        padding: 30px;
        box-shadow: 6px 6px 0px var(--text-main);
    }

    .md-label {
        display: block;
        font-family: 'Inter', sans-serif;
        font-size: 14px;
        font-weight: 600;
        margin-bottom: 8px;
    }

    .md-input {
        width: 100%;
        background: var(--surface-white);
        border: 2px solid var(--text-main);
        border-radius: 8px;
        padding: 12px 16px;
        font-size: 14px;
        font-family: 'Inter', sans-serif;
        margin-bottom: 20px;
        box-sizing: border-box;
        transition: all 0.2s ease;
    }

    .md-input:focus {
        outline: 3px solid var(--focus-ring);
        outline-offset: 2px;
        box-shadow: 4px 4px 0px var(--text-main);
    }

    .md-btn-primary {
        background: var(--yellow-accent);
    }
</style>
```

### Navigation Bar
```html
<nav class="md-nav">
    <div class="md-nav-brand">BRAND</div>
    <div class="md-nav-links">
        <a href="#" class="md-nav-link">Products</a>
        <a href="#" class="md-nav-link">Solutions</a>
        <a href="#" class="md-nav-link">Pricing</a>
    </div>
    <button class="md-btn">Get Started</button>
</nav>

<style>
    .md-nav {
        display: flex;
        align-items: center;
        justify-content: space-between;
        background: var(--surface-white);
        border: 2px solid var(--text-main);
        border-radius: 16px;
        padding: 16px 24px;
        box-shadow: 4px 4px 0px var(--text-main);
    }

    .md-nav-brand {
        font-family: 'Aeonik Mono', 'Roboto Mono', monospace;
        font-size: 1.5rem;
        font-weight: 700;
    }

    .md-nav-links {
        display: flex;
        gap: 32px;
    }

    .md-nav-link {
        font-family: 'Inter', sans-serif;
        font-size: 14px;
        font-weight: 600;
        color: var(--text-main);
        text-decoration: none;
        transition: all 0.2s ease;
    }

    .md-nav-link:hover {
        color: var(--orange-accent);
    }
</style>
```

### Modal/Dialog
```html
<div class="md-modal-overlay">
    <div class="md-modal">
        <h2>Confirm Action</h2>
        <p>Are you sure you want to proceed?</p>
        <div class="md-modal-actions">
            <button class="md-btn md-btn-secondary">Cancel</button>
            <button class="md-btn md-btn-primary">Confirm</button>
        </div>
    </div>
</div>

<style>
    .md-modal-overlay {
        position: fixed;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background: rgba(56, 56, 56, 0.5);
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 20px;
    }

    .md-modal {
        background: var(--surface-white);
        border: 2px solid var(--text-main);
        border-radius: 16px;
        padding: 40px;
        box-shadow: 8px 8px 0px var(--text-main);
        max-width: 480px;
    }

    .md-modal h2 {
        font-family: 'Aeonik Mono', 'Roboto Mono', monospace;
        font-size: 2rem;
        font-weight: 700;
        margin-bottom: 16px;
    }

    .md-modal p {
        font-family: 'Inter', sans-serif;
        font-size: 1rem;
        margin-bottom: 32px;
    }

    .md-modal-actions {
        display: flex;
        gap: 16px;
        justify-content: flex-end;
    }

    .md-btn-secondary {
        background: var(--surface-white);
    }

    .md-btn-primary {
        background: var(--yellow-accent);
    }
</style>
```

### Badge/Tag
```html
<span class="md-badge">New Feature</span>
<span class="md-badge md-badge-orange">Hot Deal</span>

<style>
    .md-badge {
        display: inline-block;
        background: var(--yellow-accent);
        border: 2px solid var(--text-main);
        border-radius: 6px;
        padding: 4px 12px;
        font-family: 'Aeonik Mono', 'Roboto Mono', monospace;
        font-size: 12px;
        font-weight: 600;
        box-shadow: 2px 2px 0px var(--text-main);
    }

    .md-badge-orange {
        background: var(--orange-accent);
    }
</style>
```

### Alert/Notification
```html
<div class="md-alert md-alert-success">
    <strong>Success!</strong> Your changes have been saved.
</div>

<div class="md-alert md-alert-warning">
    <strong>Warning!</strong> Please review before proceeding.
</div>

<style>
    .md-alert {
        background: var(--surface-white);
        border: 2px solid var(--text-main);
        border-radius: 12px;
        padding: 16px 20px;
        box-shadow: 4px 4px 0px var(--text-main);
        margin-bottom: 16px;
    }

    .md-alert-success {
        border-left: 6px solid #22C55E;
    }

    .md-alert-warning {
        border-left: 6px solid var(--orange-accent);
    }

    .md-alert strong {
        font-family: 'Aeonik Mono', 'Roboto Mono', monospace;
        font-weight: 700;
    }
</style>
```

---

## 9. Tailwind CSS Utility Classes

When using Tailwind CSS, these class combinations are essential:

```html
<!-- Base background -->
bg-[#F4EFEA]

<!-- Neo-Brutalist border/shadow combo -->
border-2 border-[#383838] shadow-[4px_4px_0px_0px_#383838]

<!-- Different shadow sizes -->
shadow-[6px_6px_0px_0px_#383838]  <!-- card -->
shadow-[8px_8px_0px_0px_#383838]  <!-- section -->

<!-- Border radius -->
rounded-[8px]   <!-- small -->
rounded-[16px]  <!-- medium -->
rounded-[20px]  <!-- large -->

<!-- Typography -->
font-mono font-bold tracking-tight leading-none  <!-- headings -->
font-sans font-normal leading-relaxed  <!-- body -->

<!-- Accent colors -->
bg-[#FFDE00]  <!-- yellow accent -->
text-[#FF9538]  /* orange text */

<!-- Hover effect -->
hover:translate-x-[2px] hover:translate-y-[2px] hover:shadow-[2px_2px_0px_0px_#383838]
```

---

## 10. State Specifications

| State | CSS/JS Implementation | Visual Effect |
|-------|---------------------|---------------|
| **Disabled** | `opacity: 0.5; cursor: not-allowed;` | 50% opacity, no interaction |
| **Focus** | `outline: 3px solid var(--focus-ring);` | Blue ring, 3px solid |
| **Hover** | `transform: translate(2px, 2px);` | Press down effect |
| **Loading** | `animation: spin 1s linear infinite;` | Hard rotation, no blur |
| **Active** | `transform: translate(4px, 4px); box-shadow: none;` | Fully pressed to bottom |

---

## 11. Common Mistakes to Avoid

❌ **DON'T:**
- Use `box-shadow` with blur: `0 4px 10px rgba(0,0,0,0.1)`
- Use border-radius smaller than 8px on interactive elements
- Use gradients or blurred backgrounds
- Skip borders on elements
- Use overly smooth, "bouncy" easing functions
- Mix colors outside the palette

✅ **DO:**
- Use hard shadows with solid colors: `4px 4px 0px #383838`
- Apply `2px solid` borders to all UI elements
- Use the exact colors from the palette
- Make animations feel mechanical/tactile
- Maintain high contrast
- Follow the 8px spacing grid

---

## 12. Generating Code

When asked to create any web UI element:

1. **Always start with the color palette** - declare `:root` CSS variables
2. **Apply Neo-Brutalist styling** to every element (borders, shadows, radius)
3. **Use appropriate fonts** - `Inter` for body, `Aeonik Mono` for headings
4. **Add physical interactions** - hover/active states with translate and shadow changes
5. **If React/Framer Motion** - include spring animations for tactile feel
6. **Ensure accessibility** - focus states, sufficient contrast, semantic HTML

The output should feel bold, confident, and unapologetically raw - that's the essence of Modern Neo-Brutalism.

---

## 13. Responsive Design

The Neo-Brutalist system should maintain its bold aesthetic across all screen sizes.

### Breakpoint System
```css
/* Mobile-first approach */
@media (min-width: 640px) { /* sm */ }
@media (min-width: 768px) { /* md */ }
@media (min-width: 1024px) { /* lg */ }
@media (min-width: 1280px) { /* xl */ }
```

### Responsive Container
```css
.md-container {
    width: 100%;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

@media (max-width: 768px) {
    .md-container {
        padding: 0 16px;
    }
}
```

### Responsive Grid
```html
<div class="md-grid">
    <div class="md-card">Card 1</div>
    <div class="md-card">Card 2</div>
    <div class="md-card">Card 3</div>
</div>

<style>
    .md-grid {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 24px;
    }

    @media (max-width: 1024px) {
        .md-grid {
            grid-template-columns: repeat(2, 1fr);
        }
    }

    @media (max-width: 640px) {
        .md-grid {
            grid-template-columns: 1fr;
        }
    }
</style>
```

---

## 14. React Component Examples

### NeoBrutalistButton (with Framer Motion)
```jsx
import { motion } from 'framer-motion';

const springConfig = {
    type: "spring",
    stiffness: 400,
    damping: 30,
    mass: 1
};

export function NeoBrutalistButton({ children, variant = 'default', ...props }) {
    const baseStyles = "border-2 border-[#383838] px-5 py-2.5 rounded-lg font-bold text-sm cursor-pointer";
    const variants = {
        default: "bg-white shadow-[4px_4px_0px_0px_#383838]",
        primary: "bg-[#FFDE00] shadow-[4px_4px_0px_0px_#383838]",
        secondary: "bg-white shadow-[4px_4px_0px_0px_#383838]"
    };

    return (
        <motion.button
            className={`${baseStyles} ${variants[variant]}`}
            whileTap={{
                x: 2,
                y: 2,
                boxShadow: "0px 0px 0px #383838"
            }}
            transition={springConfig}
            {...props}
        >
            {children}
        </motion.button>
    );
}
```

### NeoBrutalistCard
```jsx
export function NeoBrutalistCard({ title, description, children }) {
    return (
        <motion.div
            className="bg-white border-2 border-[#383838] rounded-xl p-8 shadow-[6px_6px_0px_0px_#383838]"
            whileHover={{ y: -5 }}
            transition={springConfig}
        >
            <h3 className="font-mono font-bold text-xl mb-4">{title}</h3>
            <p className="font-sans text-base leading-relaxed">{description}</p>
            {children}
        </motion.div>
    );
}
```

---

## 15. Product Demo Animation Patterns

When creating animated product demos (typewriter, auto-add, etc.), use Framer Motion's delay property to sequence animations.

### Typewriter Effect
```jsx
import { motion } from 'framer-motion';

export function Typewriter({ text }) {
    return (
        <div className="font-mono text-lg">
            <motion.span
                initial={{ opacity: 0 }}
                animate={{ opacity: 1 }}
                transition={{ duration: 0.3 }}
            >
                {text}
            </motion.span>
            <motion.span
                animate={{ opacity: [0, 1, 0] }}
                transition={{ repeat: Infinity, duration: 0.8 }}
            >
                |
            </motion.span>
        </div>
    );
}
```

### Auto-Add Animation Demo
```jsx
import { motion, AnimatePresence } from 'framer-motion';

export function DemoAutoAdd() {
    const [items, setItems] = useState([]);

    // Simulate auto-adding items
    useEffect(() => {
        const interval = setInterval(() => {
            setItems(prev => [...prev, `Item ${prev.length + 1}`]);
        }, 2000);

        return () => clearInterval(interval);
    }, []);

    return (
        <ul className="space-y-4">
            <AnimatePresence mode="popLayout">
                {items.map((item, index) => (
                    <motion.li
                        key={item}
                        initial={{ opacity: 0, scale: 0.8, x: -20 }}
                        animate={{ opacity: 1, scale: 1, x: 0 }}
                        transition={{
                            ...springConfig,
                            delay: index * 0.1
                        }}
                        className="bg-white border-2 border-[#383838] rounded-lg p-4 shadow-[4px_4px_0px_0px_#383838]"
                    >
                        {item}
                    </motion.li>
                ))}
            </AnimatePresence>
        </ul>
    );
}
```

---

## 16. Complete Page Layout Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern Neo-Brutalist Page</title>
    <style>
        :root {
            --bg-color: #F4EFEA;
            --text-main: #383838;
            --yellow-accent: #FFDE00;
            --orange-accent: #FF9538;
            --surface-white: #FFFFFF;
            --focus-ring: #6FC2FF;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: var(--bg-color);
            font-family: 'Inter', sans-serif;
            color: var(--text-main);
            line-height: 1.5;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .md-nav {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: var(--surface-white);
            border: 2px solid var(--text-main);
            border-radius: 16px;
            padding: 16px 24px;
            margin: 20px 0;
            box-shadow: 4px 4px 0px var(--text-main);
        }

        .md-banner {
            background: var(--yellow-accent);
            border: 2px solid var(--text-main);
            border-radius: 20px;
            padding: 60px;
            margin-bottom: 60px;
            box-shadow: 8px 8px 0px var(--text-main);
        }

        .md-banner h1 {
            font-family: 'Aeonik Mono', 'Roboto Mono', monospace;
            font-size: 4rem;
            font-weight: 700;
            line-height: 1.1;
            margin-bottom: 20px;
        }

        .md-banner p {
            font-size: 1.25rem;
            margin-bottom: 30px;
        }

        .md-btn {
            background: var(--surface-white);
            border: 2px solid var(--text-main);
            padding: 10px 20px;
            border-radius: 8px;
            box-shadow: 4px 4px 0px var(--text-main);
            font-weight: 700;
            font-size: 14px;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .md-btn:hover {
            transform: translate(2px, 2px);
            box-shadow: 2px 2px 0px var(--text-main);
        }

        .md-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 24px;
            margin-bottom: 60px;
        }

        .md-card {
            background: var(--surface-white);
            border: 2px solid var(--text-main);
            border-radius: 16px;
            padding: 30px;
            box-shadow: 6px 6px 0px var(--text-main);
        }

        .md-card h3 {
            font-family: 'Aeonik Mono', 'Roboto Mono', monospace;
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 15px;
        }

        @media (max-width: 1024px) {
            .md-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 640px) {
            .md-banner h1 {
                font-size: 2.5rem;
            }
            .md-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <nav class="md-nav">
            <div style="font-family: 'Aeonik Mono', monospace; font-weight: 700; font-size: 1.5rem;">BRAND</div>
            <button class="md-btn">Get Started</button>
        </nav>

        <section class="md-banner">
            <h1>Build Faster with Modern Design</h1>
            <p>A complete design system for bold, confident interfaces</p>
            <button class="md-btn">Start Building</button>
        </section>

        <section class="md-grid">
            <div class="md-card">
                <h3>Component 1</h3>
                <p>Desc1</p>
            </div>
            <div class="md-card">
                <h3>Component 2</h3>
                <p>Desc2</p>
            </div>
            <div class="md-card">
                <h3>Component 3</h3>
                <p>Desc3</p>
            </div>
        </section>
    </div>
</body>
</html>
```
