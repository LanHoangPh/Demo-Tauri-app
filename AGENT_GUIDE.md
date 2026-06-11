# Developer & AI Agent Guide - Ebolt Tauri Project

This document serves as the official guide for developers and AI Coding Agents who work on this codebase in the future. It explains the project architecture, tech stack, directory structure, coding rules, and styling patterns used to build the application.

---

## 🚀 Project Overview

* **Frontend Framework**: React 19 + TypeScript + Vite.
* **Desktop Wrapper**: Tauri v2 (Rust backend).
* **Styling**: Tailwind CSS v4 (CSS-first configuration, zero JavaScript config files).
* **UI Component Primitive**: shadcn/ui (configured for Tailwind v4 and React 19).
* **Animations**: Framer Motion (v12).
* **Icon Library**: Lucide React.

---

## 📁 Directory Structure

Key directories and files in the frontend workspace:

```text
tauri-app/
├── components.json             # shadcn/ui configuration file (configured for Tailwind v4 CSS paths)
├── tsconfig.json               # TypeScript configuration (includes path alias @/* -> ./src/*)
├── vite.config.ts              # Vite config (includes path resolution alias and tailwindcss plugins)
└── src/
    ├── main.tsx                # React entrypoint (wraps app in ThemeProvider)
    ├── App.tsx                 # Core App controller (manages views: login, register, calculator)
    ├── globals.css             # Tailwind v4 directives, custom theme variables, and semantic auth classes
    ├── App.css                 # Custom local styling (kept clean to avoid Tailwind overrides)
    ├── lib/
    │   └── utils.ts            # Utility helper functions (e.g., classname merger `cn`)
    └── components/
        ├── calculator.tsx      # Neumorphic Calculator core component (math logic, history, keyboard)
        ├── theme-provider.tsx  # Theme manager context (light, dark, system theme toggles)
        ├── ui/                 # shadcn/ui component primitives (Button, Card, Input, Separator, etc.)
        └── auth/               # SaaS login/register view components
            ├── AuthBackground.tsx  # Layer 1: sky gradients, decorative SVG arcs, radial cloud effect
            ├── Logo.tsx            # Layer 2: Ebolt brand logo with dark square icon
            ├── AuthCard.tsx        # Layer 3: Glassmorphism login card
            ├── RegisterCard.tsx    # Layer 3: Glassmorphism register card
            ├── PasswordInput.tsx   # Reusable password input with lock icon and eye toggler
            └── SocialLoginButtons.tsx # 3-column social buttons grid (Google, Facebook, Apple)
```

---

## 📐 Styling Rules & Best Practices

All developers and AI agents must strictly adhere to the following rules:

### 1. No Inline CSS Styles
* All styling must be written using Tailwind CSS classes. 
* Do not use standard HTML `style={{ ... }}` attributes.

### 2. Semantic CSS Class Architecture via `@apply`
* To prevent HTML bloat and hardcoded style repetition, custom layouts (especially for authentication screens) must use semantic CSS class names defined in [globals.css](file:///D:/Tauri/demo/tauri-app/src/globals.css) using the `@apply` directive.
* **Mandatory Classes**:
  * `.auth-page`: Root page container (flex-centering, viewport-size).
  * `.auth-background`: Fixed sky-to-slate gradient background.
  * `.auth-clouds`: Bottom clouds effect using CSS radial-gradient (no image files).
  * `.auth-arcs`: Decorative background SVG line wrappers.
  * `.auth-logo`: Branding wrapper.
  * `.auth-card`: Glassmorphism card container.
  * `.auth-icon`: Square bo góc (`52x52`) header icon.
  * `.auth-input-wrapper`: Input absolute icon container wrapper.
  * `.auth-input`: Customized text input fields.
  * `.auth-forgot-button`: Forgot password links.
  * `.auth-primary-button`: Primary action buttons.
  * `.auth-divider`: Separators with center-aligned text.
  * `.social-login-grid` / `.social-login-button`: Social buttons.
* When modifying or adding new forms, reuse these classes instead of writing custom Tailwind utility sets.

### 3. Responsive Layout Adjustments
* The interface must scale gracefully from mobile (`w-[90vw]`) to desktop (`w-[400px]`).
* Hardcoded margins or padding must be responsive (e.g. `p-6 sm:p-8` for `.auth-card` and `left-6 sm:left-[60px]` for `.auth-logo`).
* Use `w-full` instead of `w-screen` for screen wrappers to prevent horizontal scrollbars on desktop browsers with a scroll gutter.

---

## 🛠️ Tailwind CSS v4 & Theme Customization

Tailwind CSS v4 is **CSS-first**.
* There is no `tailwind.config.js`.
* All customizations must be done using CSS variables within the `@theme` or `@theme inline` block inside `src/globals.css`.
* Light and Dark modes are handled via CSS variables mapped inside `:root` and `.dark` selectors.
* Example customization for a brand color:
  ```css
  @theme {
    --color-brand-primary: #3b82f6;
  }
  ```

---

## ⚙️ TypeScript & Code Quality Guidelines

### 1. Prevent Compilation Errors on Strict Rules
* The project has strict TypeScript rules (`noUnusedLocals: true`, `noUnusedParameters: true`).
* **Do not import React globally (`import * as React from "react"`) in components that do not read the `React` namespace.** Unused React imports will fail the `pnpm build` compilation. Use direct hooks imports (e.g., `import { useState, useEffect } from "react"`).

### 2. Path Aliases
* Always use `@/` for imports to avoid brittle relative paths:
  * Good: `import { Button } from "@/components/ui/button";`
  * Bad: `import { Button } from "../ui/button";`
* Alias configurations are maintained in `tsconfig.json` and resolved in `vite.config.ts`.

---

## 🎬 Navigation, Flow & Animations

### 1. View Switching
* React views toggle between the Login screen, Register screen, and Calculator screen.
* State is managed at the top-level inside `App.tsx` (`isLoggedIn` and `authView`).

### 2. Framer Motion Transitions
* Always wrap screen transitions in `<AnimatePresence mode="wait">` from `framer-motion` to keep animations synchronized and avoid layout shifts.
* Use lightweight motion wrapper animations (`opacity`, `y`, `scale`) to maintain the lightweight, fast, and premium product aesthetic.

---

## ♿ Accessibility (a11y)
* All inputs must have explicit and descriptive `aria-label` attributes (e.g. `aria-label="Password"`).
* Interactive buttons or toggles without text labels (like the theme toggle or password visibility eye icon) must include descriptive `aria-label` or `title` properties.
* Support semantic form elements (`<form>` with `<button type="submit">`) to enable native form submission on hitting `Enter`.
