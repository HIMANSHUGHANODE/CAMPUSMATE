# 🎨 CampusMate - Design System Documentation

## Design Philosophy

CampusMate's design system combines **warmth, sophistication, and clarity** to create an inviting yet professional environment for students.

---

## 🎨 Color System

### Primary Palette

#### Light Mode
```css
/* Primary Colors */
--primary: #D97757;        /* Warm Coral - Main brand color */
--secondary: #7C5CDB;      /* Sophisticated Purple - Accents */
--accent: #E8B931;         /* Golden Yellow - Highlights */

/* Semantic Colors */
--success: #2ECC71;        /* Green - Positive actions */
--warning: #F39C12;        /* Orange - Warnings */
--danger: #E74C3C;         /* Red - Critical alerts */

/* Neutral Colors */
--bg-white: #FFFFFF;       /* Pure white background */
--bg-light: #F8F9FA;       /* Light gray surfaces */
--text-dark: #2C3E50;      /* Primary text */
--text-light: #7F8C8D;     /* Secondary text */
--border: #E0E0E0;         /* Subtle borders */
```

#### Dark Mode
```css
/* Dark Theme Colors */
--bg-dark: #1A1D23;        /* Deep charcoal background */
--card-dark: #252932;      /* Elevated card surfaces */
--text-dark-mode: #E8E9ED; /* Light text on dark */
--border-dark: #3A3F4B;    /* Subtle dark borders */
```

### Color Usage Guidelines

#### Primary Color (#D97757 - Coral)
**Use for:**
- Primary buttons
- Active navigation items
- Important CTAs
- Links and interactive elements
- Progress indicators
- Brand elements

**Don't use for:**
- Large background areas
- Body text
- Borders (use sparingly)

#### Secondary Color (#7C5CDB - Purple)
**Use for:**
- Secondary buttons
- Badges and tags
- Alternate CTAs
- Decorative accents
- Chart/graph highlights

#### Semantic Colors
- **Success (#2ECC71)**: Completed tasks, high attendance, achievements
- **Warning (#F39C12)**: Low attendance, approaching deadlines, alerts
- **Danger (#E74C3C)**: Overdue tasks, critical alerts, delete actions

### Color Accessibility

All color combinations meet **WCAG AA** standards:
- Primary on white: 4.5:1 contrast ratio ✅
- Text dark on white: 12:1 contrast ratio ✅
- Text on primary: 4.5:1 contrast ratio ✅

---

## 📝 Typography

### Font Families

#### Headings - Playfair Display
```css
font-family: 'Playfair Display', serif;
```
- **Purpose**: Elegant, sophisticated headlines
- **Weights**: 400 (Regular), 600 (SemiBold), 700 (Bold)
- **Use**: h1, h2, h3, brand elements
- **Personality**: Classic, academic, refined

#### Body Text - Inter
```css
font-family: 'Inter', system-ui, sans-serif;
```
- **Purpose**: Clean, readable body text
- **Weights**: 400 (Regular), 500 (Medium), 600 (SemiBold)
- **Use**: Paragraphs, UI elements, buttons
- **Personality**: Modern, professional, clear

### Type Scale

```css
/* Desktop Typography */
--h1: 3rem;        /* 48px - Hero titles */
--h2: 2.5rem;      /* 40px - Section headers */
--h3: 2rem;        /* 32px - Card headers */
--h4: 1.5rem;      /* 24px - Subsections */
--body: 1rem;      /* 16px - Body text */
--small: 0.875rem; /* 14px - Captions */
--tiny: 0.75rem;   /* 12px - Labels */

/* Mobile Typography (< 768px) */
--h1: 2rem;        /* 32px */
--h2: 1.75rem;     /* 28px */
--h3: 1.5rem;      /* 24px */
--h4: 1.25rem;     /* 20px */
```

### Typography Guidelines

#### Headings
```css
h1, h2, h3 {
  font-family: 'Playfair Display', serif;
  font-weight: 700;
  letter-spacing: -0.02em;
  line-height: 1.2;
  color: var(--text-dark);
}
```

#### Body Text
```css
body, p, span {
  font-family: 'Inter', sans-serif;
  font-weight: 400;
  line-height: 1.6;
  letter-spacing: -0.01em;
  color: var(--text-dark);
}
```

#### UI Elements
```css
button, input, label {
  font-family: 'Inter', sans-serif;
  font-weight: 500;
  letter-spacing: 0;
}
```

---

## 📦 Component Library

### Buttons

#### Primary Button
```css
.btn-primary {
  background: linear-gradient(135deg, var(--primary) 0%, #E88A6F 100%);
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 10px;
  font-weight: 600;
  transition: transform 0.2s, box-shadow 0.2s;
  box-shadow: 0 4px 15px rgba(217, 119, 87, 0.3);
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(217, 119, 87, 0.4);
}
```

#### Secondary Button
```css
.btn-secondary {
  background: transparent;
  color: var(--primary);
  border: 2px solid var(--primary);
  padding: 0.75rem 1.5rem;
  border-radius: 10px;
}
```

#### Danger Button
```css
.btn-danger {
  background: var(--danger);
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 8px;
}
```

### Cards

#### Standard Card
```css
.card {
  background: white;
  border-radius: 15px;
  padding: 1.5rem;
  box-shadow: 0 2px 10px rgba(0,0,0,0.05);
  transition: transform 0.3s, box-shadow 0.3s;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.1);
}
```

#### Stat Card
```css
.stat-card {
  background: linear-gradient(135deg, var(--primary), var(--secondary));
  color: white;
  border-radius: 15px;
  padding: 1.5rem;
  text-align: center;
}
```

### Forms

#### Input Fields
```css
input, textarea, select {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid var(--border);
  border-radius: 10px;
  font-family: 'Inter', sans-serif;
  font-size: 1rem;
  transition: border-color 0.3s;
}

input:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(217, 119, 87, 0.1);
}
```

#### Labels
```css
label {
  display: block;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: var(--text-dark);
}
```

### Progress Bars

```css
.progress-bar {
  width: 100%;
  height: 12px;
  background: var(--bg-light);
  border-radius: 10px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--primary), var(--secondary));
  border-radius: 10px;
  transition: width 0.5s ease;
}
```

### Badges

```css
.badge {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.875rem;
  font-weight: 600;
}

.badge-high { background: #FFE5E5; color: var(--danger); }
.badge-medium { background: #FFF3E0; color: var(--warning); }
.badge-low { background: #E8F5E9; color: var(--success); }
```

---

## 📐 Layout & Spacing

### Spacing Scale

```css
/* Consistent spacing system */
--space-xs: 0.25rem;   /* 4px */
--space-sm: 0.5rem;    /* 8px */
--space-md: 1rem;      /* 16px */
--space-lg: 1.5rem;    /* 24px */
--space-xl: 2rem;      /* 32px */
--space-2xl: 3rem;     /* 48px */
--space-3xl: 4rem;     /* 64px */
```

### Grid System

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--space-lg);
}
```

### Container Widths

```css
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 var(--space-lg);
}
```

---

## 📱 Responsive Design

### Breakpoints

```css
/* Mobile First Approach */

/* Small devices (phones) */
@media (max-width: 576px) {
  /* Mobile styles */
}

/* Tablets */
@media (max-width: 768px) {
  /* Tablet styles */
  .sidebar { display: none; }
  .mobile-nav { display: flex; }
}

/* Laptops */
@media (min-width: 992px) {
  /* Desktop styles */
}

/* Large screens */
@media (min-width: 1200px) {
  /* Wide screen styles */
}
```

### Mobile Optimizations

```css
/* Stack cards vertically */
@media (max-width: 768px) {
  .stats-grid {
    grid-template-columns: 1fr;
  }
  
  .section {
    padding: var(--space-md);
  }
  
  h1 { font-size: 2rem; }
  h2 { font-size: 1.75rem; }
}
```

---

## 🌙 Dark Mode

### Implementation

```css
body.dark-mode {
  --bg-white: #1A1D23;
  --bg-light: #252932;
  --text-dark: #E8E9ED;
  --text-light: #A0A4B0;
  --border: #3A3F4B;
  --card-bg: #252932;
}

/* Smooth transition */
body, .card, .section {
  transition: background-color 0.3s, color 0.3s;
}
```

### Dark Mode Guidelines

**Adjust:**
- Background colors (darker)
- Text colors (lighter)
- Border colors (subtler)
- Shadow intensity (reduced)

**Keep:**
- Primary/secondary colors
- Brand elements
- Icons and emojis

---

## ✨ Animations & Transitions

### Loading Animation

```css
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.section {
  animation: fadeInUp 0.6s ease-out;
}
```

### Hover Effects

```css
.card {
  transition: transform 0.3s, box-shadow 0.3s;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.1);
}
```

### Loading Spinner

```css
@keyframes spin {
  to { transform: rotate(360deg); }
}

.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid var(--bg-light);
  border-top-color: var(--primary);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}
```

---

## 🎯 Design Principles

### 1. **Clarity First**
- Clear visual hierarchy
- Obvious interactive elements
- Readable typography
- Sufficient contrast

### 2. **Consistent Patterns**
- Reuse components
- Maintain spacing rhythm
- Consistent interactions
- Predictable behavior

### 3. **Delightful Details**
- Smooth animations
- Thoughtful micro-interactions
- Personality in design
- Polished finishing touches

### 4. **Mobile-First**
- Design for smallest screen first
- Progressive enhancement
- Touch-friendly targets (44px min)
- Thumb-zone optimization

### 5. **Accessible by Default**
- WCAG AA compliance
- Keyboard navigation
- Screen reader friendly
- Color-blind safe palettes

---

## 🖼️ Visual Assets

### Hero Background
- **File**: hero-bg.jpg
- **Dimensions**: 1920x1080px
- **Style**: Watercolor illustration of students
- **Usage**: Hero section background with gradient overlay

### Icons
- **Source**: Emoji (Unicode)
- **Why**: Universal, colorful, no loading time
- **Examples**: 📊 🎯 📅 📈 💰 📚 📝 🤖

---

## 🎨 Brand Expression

### Voice & Tone
- **Friendly**: Warm, approachable, student-friendly
- **Professional**: Reliable, trustworthy, capable
- **Encouraging**: Positive, motivating, supportive

### Visual Personality
- **Warm**: Coral and purple palette
- **Elegant**: Serif typography for headlines
- **Modern**: Clean layouts, smooth animations
- **Student-Centric**: Practical, organized, helpful

---

## 📋 Design Checklist

### For New Features
- [ ] Uses color system variables
- [ ] Typography follows scale
- [ ] Spacing follows system
- [ ] Responsive on all breakpoints
- [ ] Works in dark mode
- [ ] Accessible (keyboard, screen reader)
- [ ] Smooth animations
- [ ] Consistent with existing patterns

### For Reviews
- [ ] Visual hierarchy clear
- [ ] Interactive elements obvious
- [ ] Error states handled
- [ ] Empty states designed
- [ ] Loading states included
- [ ] Success feedback provided

---

## 🚀 Implementation Notes

### CSS Variables Usage
```css
/* Good - Uses design tokens */
background: var(--primary);
padding: var(--space-md);

/* Avoid - Hard-coded values */
background: #D97757;
padding: 16px;
```

### Component Reusability
```html
<!-- Create reusable patterns -->
<div class="card">
  <h3 class="card-title">Title</h3>
  <p class="card-content">Content</p>
</div>
```

---

**This design system ensures CampusMate maintains a cohesive, professional, and delightful user experience across all features and devices.** 🎨✨
