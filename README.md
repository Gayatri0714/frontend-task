# TaskFlow — Responsive Landing Page

A fully responsive SaaS landing page built with HTML5, CSS3, and JavaScript (ES6).  
Created as part of the O2H Front-End Developer Assessment.

---

## 🚀 Live Demo

> Add your Netlify or Vercel link here after deployment  
> Example: https://taskflow-yourname.netlify.app

---

## 📁 Folder Structure

```
frontend-task/
├── index.html          # Main HTML file
├── css/
│   ├── style.css       # Main styles (desktop layout, components)
│   └── responsive.css  # Media queries (tablet + mobile)
├── js/
│   └── app.js          # All JavaScript functionality
├── images/             # Image assets (if any)
├── README.md           # This file
└── .gitignore          # Files Git should ignore
```

---

## ✅ Features

### Layout (40 marks)
- Navigation bar with logo, links, dark mode toggle, CTA button
- Hero section with heading, subheading, CTA buttons, and dashboard illustration
- Features section with 6 cards (icon, title, description)
- Pricing section with 3 plans (Starter, Professional highlighted, Enterprise)
- Contact form with Name, Email, Message fields and validation
- Blog section loaded from API

### Responsive Design (20 marks)
- Mobile (`< 768px`): hamburger menu, single-column layout
- Tablet (`768px – 1024px`): two-column layout
- Desktop (`> 1024px`): full layout
- Built with Flexbox, CSS Grid, and Media Queries

### JavaScript (15 marks)
- Hamburger menu toggle with keyboard support (Escape to close)
- Form validation — required fields, email format, error messages
- Dark mode toggle — persists with `localStorage`

### Accessibility (10 marks)
- Semantic HTML5 tags (`header`, `nav`, `main`, `section`, `article`, `footer`)
- ARIA labels and roles throughout
- Keyboard navigation support
- `prefers-reduced-motion` media query respected
- Proper color contrast

### Performance (10 marks)
- Google Fonts loaded with `preconnect`
- Images use `lazy` loading attribute
- Efficient DOM manipulation (cards built once, appended once)
- CSS transitions only on interactive elements

### Bonus — API Integration (10 marks)
- Fetches 6 posts from `https://jsonplaceholder.typicode.com/posts`
- Shows loading spinner while fetching
- Shows error message + retry button if fetch fails
- Cards animate in with staggered effect

---

## 🛠️ Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, Custom Properties)
- JavaScript ES6 (async/await, fetch, localStorage)
- Font Awesome 6 (icons)
- Google Fonts — Syne + Inter

---

## 🖥️ How to Run Locally

1. Download or clone this repository
2. Open the `frontend-task/` folder in VS Code
3. Install the **Live Server** extension in VS Code
4. Right-click `index.html` → click **"Open with Live Server"**
5. The website opens at `http://127.0.0.1:5500`

---

## 📱 How to Test Responsiveness

1. Open the site in Chrome
2. Press `F12` to open DevTools
3. Click the **phone/tablet icon** (Toggle Device Toolbar)
4. Select different screen sizes (iPhone, iPad, etc.)

---

## 🌐 How to Deploy (Netlify)

1. Go to [https://netlify.com](https://netlify.com)
2. Sign up for free
3. Drag and drop your `frontend-task/` folder onto the Netlify dashboard
4. Your site is live instantly — copy the link!

---

## 📝 Git Commit History

```
git commit -m "Initial layout setup"
git commit -m "Responsive navbar completed"
git commit -m "Feature section added"
git commit -m "Form validation implemented"
git commit -m "Final optimization and cleanup"
```

---

## 👤 Author

Your Name Here  
Assessment for: O2H Technology  
Date: 2025