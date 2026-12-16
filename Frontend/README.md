# Bank — Minimal Banking Landing Page

A truly minimal, elegant banking landing page built with React and Vite. Focus on simplicity, whitespace, and refined typography.

## Features

- ✨ **Minimalist Design** — Elegant UI with refined typography and ample whitespace
- 📱 **Responsive** — Optimized for both mobile and desktop devices
- ⚡ **Fast** — Built with Vite for instant page loads
- 🧩 **Reusable Components** — Header and layout components
- 🎯 **Understated** — No gradients, minimal color, maximum clarity
- 🛣️ **Routing** — Three pages with React Router

## Project Structure

```
bank-app/
├── src/
│   ├── components/
│   │   └── Header.jsx              # Reusable header component
│   ├── pages/
│   │   ├── Landing.jsx             # Home page
│   │   ├── Login.jsx               # Login page
│   │   └── CreateAccount.jsx       # Account creation page
│   ├── styles/
│   │   ├── Landing.css             # Landing page styles
│   │   ├── Auth.css                # Login & signup styles
│   │   └── Header.css              # Header component styles
│   ├── App.jsx                     # Main app with routing
│   ├── App.css                     # App-level styles
│   ├── index.css                   # Global styles
│   └── main.jsx                    # React entry point
├── index.html                      # HTML template
├── vite.config.js                  # Vite configuration
├── package.json                    # Dependencies
├── .gitignore                      # Git ignore rules
└── README.md                       # This file
```

## Getting Started

### Prerequisites

- Node.js 16+ installed on your system

### Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd bank-app
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```

   The app will be available at `http://localhost:5173`

### Building for Production

```bash
npm run build
```

This creates an optimized build in the `dist/` folder.

### Preview Production Build

```bash
npm run preview
```

## Pages & Routes

- **`/`** — Landing page with welcome headline and CTA buttons
- **`/login`** — Login form with email and password fields
- **`/create-account`** — Account creation form with validation

## Design Highlights

### Color Scheme
- **Primary**: Pure black (`#000`)
- **Secondary**: Light gray (`#666`, `#999`)
- **Background**: Clean white (`#ffffff`)
- **Borders**: Subtle gray (`#f0f0f0`, `#e0e0e0`)

### Typography
- **Headlines**: Light weight (300), generous letter spacing
- **Body Text**: Inter or system fonts, regular weight (400)
- **Labels**: Small uppercase, letter-spaced for clarity
- **Responsive**: Scales gracefully from mobile to desktop

### Design Elements
- **No gradients** — Pure, flat design
- **Minimal borders** — Subtle underlines instead of boxes
- **Generous whitespace** — Breathing room throughout
- **Small, monochrome logo** — Refined and sophisticated
- **Subtle interactions** — Smooth opacity changes instead of transforms

### Components

#### Header
- Sticky header with minimal logo and text
- Returns to home on click
- Present on login and signup pages
- Understated, almost invisible

#### Landing Page
- Tiny monochrome logo and "Bank" text
- Large, light headline (56px, 300 weight)
- Concise description
- Two minimal buttons with borders

#### Forms
- Underline input fields (no boxes)
- Uppercase labels with letter spacing
- Clean focus states
- Form validation on submit

## Styling Approach

This project uses **plain CSS** for maximum simplicity and zero dependencies. All styles are organized into modular CSS files:

- `index.css` — Global reset and base styles
- `App.css` — Layout container styles
- Component-specific CSS files in `src/styles/`

## Responsive Design

The layout adapts to all screen sizes:
- **Desktop** (800px+): Full-width with centered content
- **Tablet** (640px - 799px): Adjusted padding and font sizes
- **Mobile** (<640px): Stacked buttons, smaller fonts, optimized spacing

## Dependencies

- **react** (^18.2.0) — UI library
- **react-dom** (^18.2.0) — React DOM renderer
- **react-router-dom** (^6.20.0) — Client-side routing

## Development Dependencies

- **vite** (^5.0.8) — Build tool
- **@vitejs/plugin-react** (^4.2.1) — React support for Vite
- **@types/react** (^18.2.43) — TypeScript types for React
- **@types/react-dom** (^18.2.17) — TypeScript types for React DOM

## Tips for Customization

### Change Bank Name
Edit the bank name in `src/pages/Landing.jsx` and `src/components/Header.jsx`

### Update Colors
Modify the color values in:
- `src/styles/Landing.css` (primary button colors)
- `src/styles/Header.css` (logo gradient)
- `src/index.css` (background gradient)

### Add Logo Image
Replace the SVG logo in `Header.jsx` and `Landing.jsx` with an image:
```jsx
<img src="/logo.png" alt="Logo" className="logo" />
```

### Extend Forms
Add new form fields by following the pattern in `Login.jsx` and `CreateAccount.jsx`

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

Open source for educational and commercial use.

---

Built with ⚡ Vite and React
