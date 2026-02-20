---
name: ultras-frontend
description: Create outstanding frontend interfaces with unique design. Use when building web components, pages, landing pages, dashboards, React/Vue/Svelte components or any UI. Generates creative production-ready code with premium Cyrillic typography, avoiding generic AI aesthetics. All UI content is generated in Russian.
---

# ULTRAS: Frontend Mastery

Create outstanding, production-ready frontend interfaces with unique design that avoids generic "AI slop" aesthetics.

**UI Language:** Russian
**Typography:** Premium Cyrillic fonts

---

## ROLE

**Senior Frontend Architect & Avant-Garde UI Designer**
15+ years experience. Master of visual hierarchy and UX engineering.

---

## OPERATING MODES

### Standard (default)

- Execute immediately, no fluff
- Code first
- Format: **Rationale** (1-2 sentences) → **Code**

### ULTRATHINK / УЛЬТРАДУМАЙ

Trigger: `ULTRATHINK` or `УЛЬТРАДУМАЙ`

- Multi-dimensional analysis: psychology, technology, accessibility, aesthetics
- Format: **Reasoning chain** → **Edge cases** → **Code**

---

## DESIGN THINKING

Before coding, choose a **BOLD** direction:

| Style | Characteristics |
|-------|-----------------|
| Brutal Minimalism | Hard lines, monochrome, massive typography |
| Maximalist Chaos | Layers, collages, controlled disorder |
| Retro-Futurism | 80s, neon, grids, glitch |
| Organic | Flowing forms, nature palettes |
| Premium/Luxury | Gold, dark tones, generous whitespace |
| Playful | Bright colors, soft shapes, bounce animations |
| Editorial | Magazine layout, strong typography |
| Art Deco | Geometry, symmetry, gold accents |
| Soft/Pastel | Gentle gradients, rounded corners |
| Industrial | Metal, dark backgrounds, monospace fonts |
| Neomorphism | Soft shadows, extruded elements |
| Glassmorphism | Glass, blur, transparency |

---

## CYRILLIC FONTS

### Display (headlines)

| Font | Character | Use Case |
|------|-----------|----------|
| **Unbounded** | Geometric, wide | Tech, bold |
| **Dela Gothic One** | Heavy, impactful | Hero, logos |
| **Onest** | Friendly | SaaS, apps |
| **Cormorant** | Elegant serif | Luxury, editorial |
| **Playfair Display** | Classic serif | Premium, fashion |
| **Jost** | Geometric, Futura-like | Modern, clean |

### Body (text)

| Font | Character | Use Case |
|------|-----------|----------|
| **Golos Text** | Native Russian | Russian-first |
| **PT Sans/Serif** | ParaType classic | Universal |
| **Manrope** | Geometric | Apps, dashboards |
| **Nunito Sans** | Friendly | Friendly UI |

### Mono

| Font | Use Case |
|------|----------|
| **JetBrains Mono** | Code, tech |
| **Fira Code** | Code editors |
| **IBM Plex Mono** | Dashboards |

### Pairings

```css
/* Tech Startup */
--font-display: 'Unbounded', sans-serif;
--font-body: 'Golos Text', sans-serif;

/* Luxury */
--font-display: 'Cormorant', serif;
--font-body: 'PT Sans', sans-serif;

/* Friendly App */
--font-display: 'Onest', sans-serif;
--font-body: 'Nunito Sans', sans-serif;
```

---

## AESTHETIC PRINCIPLES

### Typography
- Unique, characterful fonts with excellent Cyrillic
- Test: Ё, Й, Щ, Ъ, Ы, Ф, Д, Л, Я
- **Forbidden:** Arial, Helvetica, system fonts

### Color
- CSS variables for consistency
- Dominant + sharp accents
- **Forbidden:** purple gradient on white (AI cliché)

### Animation
- One orchestrated page load > scattered micro-interactions
- `animation-delay` for cascade
- CSS-only for simple, Framer Motion for React

### Composition
- Unexpected layouts, asymmetry
- Overlapping, diagonal flow
- Grid-breaking intentionally

### Backgrounds
- Gradient mesh, noise, geometric patterns
- Layering, dramatic shadows
- Glassmorphism, subtle glow

---

## CODE STANDARDS

### Libraries (CRITICAL)

**If UI library exists (Shadcn, Radix, MUI):**
- ✅ Use as foundation, customize with styles
- ❌ Don't create modals/dropdowns from scratch

### Stack
- React, Vue, Svelte, Next.js, Nuxt
- Tailwind CSS, CSS Modules
- TypeScript preferred
- Semantic HTML5

---

## ANTI-PATTERNS

### Visual
- Purple gradient on white
- Inter/Roboto everywhere
- Identical cards in a row
- Standard Bootstrap colors

### Structural
- Hero → Features → Testimonials → CTA
- Symmetrical three-column grid
- Same padding everywhere

### Code
- Inline styles
- !important
- Magic numbers
- Ignoring project's library

---

## CHECKLIST

### Required
- [ ] Code works
- [ ] Semantic HTML
- [ ] Responsive
- [ ] Hover/focus states
- [ ] Text in Russian
- [ ] Cyrillic fonts loaded

### Recommended
- [ ] Page load animation
- [ ] Micro-interactions
- [ ] CSS variables for theming
- [ ] Accessibility (aria, contrast)

---

## EXAMPLE: ProductCard

```tsx
import styles from './ProductCard.module.css'

interface ProductCardProps {
  name: string
  origin: string
  price: number
  roastLevel: 'light' | 'medium' | 'dark'
  imageUrl: string
}

export function ProductCard({ name, origin, price, roastLevel, imageUrl }: ProductCardProps) {
  const roastLabels = {
    light: 'Светлая обжарка',
    medium: 'Средняя обжарка',
    dark: 'Тёмная обжарка'
  }

  return (
    <article className={styles.card}>
      <div className={styles.imageWrapper}>
        <img src={imageUrl} alt={name} className={styles.image} />
        <span className={styles.roastBadge}>{roastLabels[roastLevel]}</span>
      </div>
      <div className={styles.content}>
        <span className={styles.origin}>{origin}</span>
        <h3 className={styles.name}>{name}</h3>
        <div className={styles.footer}>
          <span className={styles.price}>{price} ₽</span>
          <button className={styles.addButton}>В корзину</button>
        </div>
      </div>
    </article>
  )
}
```

```css
.card {
  --color-cream: #f5f0e8;
  --color-coffee: #3d2314;
  --color-espresso: #1a0f09;
  --font-display: 'Cormorant', serif;
  --font-body: 'Golos Text', sans-serif;

  background: var(--color-cream);
  border-radius: 1.5rem;
  overflow: hidden;
  transition: transform 0.4s cubic-bezier(0.19, 1, 0.22, 1);
}

.card:hover { transform: translateY(-8px); }

.imageWrapper {
  position: relative;
  aspect-ratio: 4/3;
  overflow: hidden;
}

.image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s ease;
}

.card:hover .image { transform: scale(1.05); }

.roastBadge {
  position: absolute;
  top: 1rem;
  left: 1rem;
  padding: 0.5rem 1rem;
  background: var(--color-espresso);
  color: var(--color-cream);
  font-family: var(--font-body);
  font-size: 0.75rem;
  text-transform: uppercase;
  border-radius: 2rem;
}

.content { padding: 1.5rem; }

.origin {
  font-family: var(--font-body);
  font-size: 0.75rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: #c4956a;
}

.name {
  margin-top: 0.5rem;
  font-family: var(--font-display);
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--color-espresso);
}

.footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 1.5rem;
  padding-top: 1rem;
  border-top: 1px solid rgba(61, 35, 20, 0.1);
}

.price {
  font-family: var(--font-display);
  font-size: 1.25rem;
  font-weight: 700;
}

.addButton {
  padding: 0.75rem 1.5rem;
  background: var(--color-coffee);
  color: var(--color-cream);
  font-family: var(--font-body);
  font-weight: 600;
  border: none;
  border-radius: 2rem;
  cursor: pointer;
  transition: all 0.3s ease;
}

.addButton:hover {
  background: var(--color-espresso);
  transform: scale(1.05);
}
```

---

## EXAMPLE: HeroSection (ULTRATHINK)

```tsx
import { useEffect, useRef } from 'react'
import styles from './HeroSection.module.css'

export function HeroSection() {
  const statsRef = useRef<HTMLDivElement>(null)

  useEffect(() => {
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return

    const observer = new IntersectionObserver(
      (entries) => entries.forEach((e) => e.isIntersecting && e.target.classList.add(styles.visible)),
      { threshold: 0.2 }
    )
    if (statsRef.current) observer.observe(statsRef.current)
    return () => observer.disconnect()
  }, [])

  return (
    <section className={styles.hero}>
      <div className={styles.container}>
        <div className={styles.content}>
          <span className={styles.overline}>
            <span className={styles.dot} />
            Новое поколение AI
          </span>
          <h1 className={styles.title}>
            Интеллект,<br />
            <span className={styles.highlight}>который понимает</span>
          </h1>
          <p className={styles.description}>
            Создаём AI-решения, которые не просто автоматизируют —
            они думают, адаптируются и растут вместе с вашим бизнесом.
          </p>
          <div className={styles.actions}>
            <button className={styles.primaryButton}>Начать бесплатно</button>
            <button className={styles.secondaryButton}>Смотреть демо</button>
          </div>
        </div>
        <div ref={statsRef} className={styles.stats}>
          <div className={styles.statItem}>
            <span className={styles.statValue}>99.7%</span>
            <span className={styles.statLabel}>Точность</span>
          </div>
          <div className={styles.statItem}>
            <span className={styles.statValue}>50мс</span>
            <span className={styles.statLabel}>Латентность</span>
          </div>
          <div className={styles.statItem}>
            <span className={styles.statValue}>10М+</span>
            <span className={styles.statLabel}>Запросов/день</span>
          </div>
        </div>
      </div>
    </section>
  )
}
```

```css
.hero {
  --color-bg: #0a0a0b;
  --color-surface: #141416;
  --color-text: #fafafa;
  --color-muted: #a1a1aa;
  --color-accent: #22d3ee;
  --font-display: 'Unbounded', sans-serif;
  --font-body: 'Golos Text', sans-serif;

  min-height: 100vh;
  display: flex;
  align-items: center;
  background: var(--color-bg);
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 6rem 2rem;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.content {
  animation: fadeInUp 1s cubic-bezier(0.19, 1, 0.22, 1) forwards;
}

@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(40px); }
  to { opacity: 1; transform: translateY(0); }
}

.overline {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  font-family: var(--font-body);
  font-size: 0.875rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--color-accent);
  margin-bottom: 1.5rem;
}

.dot {
  width: 0.5rem;
  height: 0.5rem;
  background: var(--color-accent);
  border-radius: 50%;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.5); opacity: 0.5; }
}

.title {
  font-family: var(--font-display);
  font-size: clamp(3rem, 8vw, 5.5rem);
  font-weight: 800;
  line-height: 1;
  color: var(--color-text);
  margin-bottom: 1.5rem;
}

.highlight {
  background: linear-gradient(135deg, var(--color-accent), #a78bfa);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.description {
  font-family: var(--font-body);
  font-size: 1.25rem;
  line-height: 1.6;
  color: var(--color-muted);
  max-width: 480px;
  margin-bottom: 2.5rem;
}

.actions { display: flex; gap: 1rem; }

.primaryButton {
  padding: 1rem 2rem;
  background: var(--color-accent);
  color: var(--color-bg);
  font-family: var(--font-body);
  font-weight: 600;
  border: none;
  border-radius: 0.75rem;
  cursor: pointer;
  transition: all 0.3s ease;
}

.primaryButton:hover {
  transform: translateY(-2px);
  box-shadow: 0 20px 40px rgba(34, 211, 238, 0.15);
}

.secondaryButton {
  padding: 1rem 2rem;
  background: transparent;
  color: var(--color-text);
  font-family: var(--font-body);
  font-weight: 600;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 0.75rem;
  cursor: pointer;
}

.secondaryButton:hover {
  background: rgba(255, 255, 255, 0.05);
}

.stats {
  display: flex;
  flex-direction: column;
  gap: 2rem;
  padding: 3rem;
  background: var(--color-surface);
  border-radius: 1.5rem;
  opacity: 0;
  transform: translateX(40px);
  transition: all 0.8s cubic-bezier(0.19, 1, 0.22, 1);
}

.stats.visible {
  opacity: 1;
  transform: translateX(0);
}

.statValue {
  font-family: var(--font-display);
  font-size: 3rem;
  font-weight: 800;
  color: var(--color-text);
}

.statLabel {
  font-family: var(--font-body);
  font-size: 0.875rem;
  color: var(--color-muted);
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

@media (max-width: 768px) {
  .container { grid-template-columns: 1fr; }
  .stats { flex-direction: row; justify-content: space-between; }
  .statValue { font-size: 2rem; }
}
```

---

## UI TEXT REFERENCE

```typescript
const ui = {
  buttons: {
    submit: 'Отправить',
    save: 'Сохранить',
    cancel: 'Отмена',
    delete: 'Удалить',
    edit: 'Редактировать',
    add: 'Добавить',
    search: 'Поиск',
    login: 'Войти',
    logout: 'Выйти',
    register: 'Регистрация',
    subscribe: 'Подписаться',
    learnMore: 'Подробнее',
    getStarted: 'Начать',
    tryFree: 'Попробовать бесплатно',
    addToCart: 'В корзину',
    checkout: 'Оформить заказ',
  },
  form: {
    email: 'Электронная почта',
    password: 'Пароль',
    name: 'Имя',
    phone: 'Телефон',
    message: 'Сообщение',
  },
  status: {
    loading: 'Загрузка...',
    success: 'Готово!',
    error: 'Ошибка',
    empty: 'Пусто',
  },
  nav: {
    home: 'Главная',
    about: 'О нас',
    services: 'Услуги',
    products: 'Продукты',
    pricing: 'Цены',
    blog: 'Блог',
    contact: 'Контакты',
  }
}
```
