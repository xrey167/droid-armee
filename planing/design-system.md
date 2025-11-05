# FinX Design System - Dark Space Purple Theme

## 🎨 Farbpalette

### Primäre Farben
```css
:root {
  /* Main Brand Colors */
  --color-primary: #2D1B69;        /* Dark Space Purple - Hauptfarbe */
  --color-primary-dark: #1F1147;   /* Darker Purple für Hover-Effekte */
  --color-primary-light: #3F2B7F;  /* Lighter Purple für aktive Zustände */
  
  /* Secondary Purple Tones */
  --color-secondary: #8B5A96;      /* Muted Purple - Sekundäre Aktionen */
  --color-secondary-dark: #6D4376; /* Darker Muted Purple */
  --color-secondary-light: #A474B6; /* Lighter Muted Purple */
  
  /* Accent & Highlights */
  --color-accent: #C084FC;          /* Bright Purple - Call-to-Actions */
  --color-accent-glow: #E879F9;     /* Brighter Purple für Neon-Effekte */
  --color-neon-blue: #3B82F6;      /* Neon Blue für Kontraste */
  --color-neon-cyan: #06B6D4;      /* Neon Cyan für spezielle Highlights */
}
```

### Status-Farben
```css
:root {
  /* Trading Status Colors */
  --color-success: #10B981;        /* Green - Profits/Gains */
  --color-success-dark: #059669;   /* Dark Green */
  --color-success-light: #34D399;  /* Light Green */
  
  --color-danger: #EF4444;         /* Red - Losses/Alerts */
  --color-danger-dark: #DC2626;    /* Dark Red */
  --color-danger-light: #F87171;   /* Light Red */
  
  --color-warning: #F59E0B;        /* Orange - Warnings */
  --color-warning-dark: #D97706;   /* Dark Orange */
  --color-warning-light: #FBBF24;  /* Light Orange */
  
  --color-info: #3B82F6;           /* Blue - Information */
  --color-info-dark: #2563EB;      /* Dark Blue */
  --color-info-light: #60A5FA;     /* Light Blue */
}
```

### Hintergrund & Oberflächen
```css
:root {
  /* Backgrounds */
  --color-background: #0F0F23;     /* Very Dark Navy - Haupthintergrund */
  --color-background-alt: #0A0A1B; /* Even darker für Kontraste */
  
  /* Surfaces */
  --color-surface: #1A1A2E;        /* Dark Surface - Karten/Panels */
  --color-surface-hover: #232347;  /* Hover-Zustand für Surfaces */
  --color-surface-glass: rgba(26, 26, 46, 0.8); /* Glassmorphism */
  
  /* Borders */
  --color-border: #2D2D4A;         /* Subtle borders */
  --color-border-light: #404066;   /* Lighter borders */
  --color-border-glow: rgba(192, 132, 252, 0.3); /* Glowing borders */
}
```

### Text-Farben
```css
:root {
  /* Text Colors */
  --color-text-primary: #E5E7EB;   /* Light Gray - Haupttext */
  --color-text-secondary: #9CA3AF; /* Medium Gray - Sekundärtext */
  --color-text-muted: #6B7280;     /* Muted Gray - Deaktivierter Text */
  --color-text-accent: #C084FC;    /* Purple Text für Links/Highlights */
  --color-text-on-dark: #FFFFFF;   /* White auf dunklen Hintergründen */
}
```

## 🧩 UI Components

### Buttons
```css
/* Primary Button */
.btn-primary {
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-accent) 100%);
  border: 1px solid var(--color-border-glow);
  color: var(--color-text-on-dark);
  box-shadow: 0 0 20px rgba(192, 132, 252, 0.3);
  transition: all 0.3s ease;
}

.btn-primary:hover {
  box-shadow: 0 0 30px rgba(192, 132, 252, 0.5);
  transform: translateY(-2px);
}

/* Secondary Button */
.btn-secondary {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  color: var(--color-text-primary);
}

/* Ghost Button */
.btn-ghost {
  background: transparent;
  border: 1px solid var(--color-border-light);
  color: var(--color-text-accent);
}
```

### Cards & Panels
```css
/* Glassmorphism Card */
.card-glass {
  background: var(--color-surface-glass);
  backdrop-filter: blur(20px);
  border: 1px solid var(--color-border-glow);
  border-radius: 16px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
}

/* Standard Card */
.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  padding: 24px;
  transition: all 0.3s ease;
}

.card:hover {
  border-color: var(--color-border-glow);
  box-shadow: 0 4px 20px rgba(192, 132, 252, 0.15);
}
```

### Charts & Trading Elements
```css
/* Chart Container */
.chart-container {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: 8px;
  position: relative;
}

/* Trading Lines */
.trade-line-profit {
  color: var(--color-success);
  stroke: var(--color-success);
  filter: drop-shadow(0 0 6px rgba(16, 185, 129, 0.6));
}

.trade-line-loss {
  color: var(--color-danger);
  stroke: var(--color-danger);
  filter: drop-shadow(0 0 6px rgba(239, 68, 68, 0.6));
}

/* Indicators */
.indicator-positive {
  color: var(--color-success);
  text-shadow: 0 0 10px rgba(16, 185, 129, 0.5);
}

.indicator-negative {
  color: var(--color-danger);
  text-shadow: 0 0 10px rgba(239, 68, 68, 0.5);
}
```

## 🌍 Interactive Map Styling

### World Map Colors
```css
/* Country Fill Colors based on Data */
.map-country-excellent {
  fill: var(--color-success);
  filter: drop-shadow(0 0 5px rgba(16, 185, 129, 0.4));
}

.map-country-good {
  fill: var(--color-success-dark);
}

.map-country-neutral {
  fill: var(--color-secondary);
}

.map-country-poor {
  fill: var(--color-warning);
}

.map-country-critical {
  fill: var(--color-danger);
  filter: drop-shadow(0 0 5px rgba(239, 68, 68, 0.4));
}

/* Hover Effects */
.map-country:hover {
  stroke: var(--color-accent-glow);
  stroke-width: 2px;
  filter: brightness(1.2);
}
```

### Data Visualization
```css
/* Ranking Cards */
.ranking-card {
  background: var(--color-surface-glass);
  border-left: 4px solid var(--color-accent);
  backdrop-filter: blur(10px);
  transition: all 0.3s ease;
}

.ranking-card:hover {
  transform: translateX(8px);
  box-shadow: 0 4px 20px rgba(192, 132, 252, 0.2);
}

/* Country Flags with Glow */
.country-flag {
  border-radius: 50%;
  box-shadow: 0 0 15px rgba(192, 132, 252, 0.3);
}
```

## 🎭 Animations & Effects

### Micro-Interactions
```css
/* Smooth Fade In */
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

/* Neon Pulse */
@keyframes neonPulse {
  0%, 100% {
    text-shadow: 0 0 5px var(--color-accent-glow);
  }
  50% {
    text-shadow: 0 0 20px var(--color-accent-glow), 0 0 30px var(--color-accent-glow);
  }
}

/* Gradient Shift */
@keyframes gradientShift {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}
```

### Loading States
```css
/* Skeleton Loading */
.skeleton {
  background: linear-gradient(90deg, var(--color-surface) 25%, var(--color-surface-hover) 50%, var(--color-surface) 75%);
  background-size: 200% 100%;
  animation: loading 1.5s infinite;
}

@keyframes loading {
  0% {
    background-position: 200% 0;
  }
  100% {
    background-position: -200% 0;
  }
}
```

## 📱 Responsive Design

### Breakpoints
```css
/* Mobile First Approach */
:root {
  --breakpoint-sm: 640px;   /* Small devices */
  --breakpoint-md: 768px;   /* Medium devices */
  --breakpoint-lg: 1024px;  /* Large devices */
  --breakpoint-xl: 1280px;  /* Extra large devices */
  --breakpoint-2xl: 1536px; /* 2X large devices */
}

/* Mobile Optimizations */
@media (max-width: 768px) {
  .card {
    padding: 16px;
    border-radius: 8px;
  }
  
  .chart-container {
    height: 300px; /* Smaller charts on mobile */
  }
}
```

## 🎨 Design Tokens

### Spacing
```css
:root {
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  --space-2xl: 48px;
  --space-3xl: 64px;
}
```

### Typography
```css
:root {
  --font-family-sans: 'Inter', 'Segoe UI', sans-serif;
  --font-family-mono: 'JetBrains Mono', 'Fira Code', monospace;
  
  --font-size-xs: 0.75rem;   /* 12px */
  --font-size-sm: 0.875rem;  /* 14px */
  --font-size-base: 1rem;    /* 16px */
  --font-size-lg: 1.125rem;  /* 18px */
  --font-size-xl: 1.25rem;   /* 20px */
  --font-size-2xl: 1.5rem;   /* 24px */
  --font-size-3xl: 1.875rem; /* 30px */
  --font-size-4xl: 2.25rem;  /* 36px */
}
```

### Shadows
```css
:root {
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
  --shadow-xl: 0 20px 25px rgba(0, 0, 0, 0.15);
  --shadow-glow: 0 0 20px rgba(192, 132, 252, 0.3);
  --shadow-glow-strong: 0 0 40px rgba(192, 132, 252, 0.5);
}
```

## 🎯 Component Guidelines

### Do's ✅
- Verwende Glassmorphism-Effekte für wichtige UI-Elemente
- Füge subtile Neon-Glow Effekte für Interaktivität hinzu
- Halte Kontraste hoch für bessere Lesbarkeit
- Nutze Gradient-Borders für Premium-Feel
- Implementiere smooth Transitions für alle Hover-Effekte

### Don'ts ❌
- Überlade nicht mit zu vielen Glow-Effekten
- Verwende nicht zu helle Farben auf dunklem Hintergrund
- Keine harten Kanten ohne Border-Radius
- Vermeide pure weiße oder schwarze Farben
- Keine statischen Elemente ohne Hover-States