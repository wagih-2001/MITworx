# MITworx – Corporate Website

A responsive multi-page corporate website developed for MITworx, a technology solutions company. The website presents the company's profile, services, enterprise solutions, career information, and contact details through a structured and interactive user interface.

Built with Next.js, React, Tailwind CSS, and modern UI libraries, focusing on reusable components, responsive layouts, animations, and clear navigation.

## Features

### Corporate Website

- Responsive multi-page website
- Home page with an automatic hero image slider
- About Us page introducing the company, mission, and background
- Services overview with navigation to detailed pages
- Dedicated pages for enterprise solutions
- Career page displaying hiring information
- Contact page with company contact details and an embedded map

---

### Services & Solutions Presentation

- Business Consulting page
- Enterprise Content Management (ECM)
- Managed Print Services (MPS)
- Intelligent Content Capture
- Educational Technology
- Structured service cards and dedicated solution pages
- Tabbed content sections for presenting solution details

---

### Interactive UI

- Responsive navigation bar
- Dropdown navigation menus
- Mobile navigation menu
- Animated page sections and transitions
- Hero carousel with automatic and manual slide controls
- Swiper-powered testimonial and content sliders
- Interactive tab components
- Scroll-to-top button
- Floating WhatsApp contact button

---

### Reusable Components

The interface is organized into reusable components to maintain consistency and simplify page development.

Examples include:

- Navbar and Footer
- Page Hero with optional subtitle and breadcrumbs
- Information sections with image and text layouts
- Tabbed content sections
- Home page sections for services, team, testimonials, and company highlights

---

## Technologies

- Next.js 16
- React 19
- JavaScript (ES6+)
- Tailwind CSS 4
- Framer Motion
- Swiper.js
- React Icons
- Heroicons
- ESLint

---

## Project Structure

```text
MITworx/
├── app/
│   ├── about/
│   ├── career/
│   ├── contact/
│   ├── services/
│   │   └── consulting/
│   ├── solutions/
│   │   ├── capture/
│   │   ├── ecm/
│   │   ├── educations/
│   │   └── mps/
│   ├── layout.jsx
│   └── page.jsx
├── components/
│   ├── Home/
│   ├── layout/
│   ├── InfoSection.jsx
│   ├── PageHero.jsx
│   └── TabsSection.jsx
├── public/
│   └── images/
├── styles/
│   └── globals.css
├── next.config.mjs
├── tailwind.config.mjs
└── package.json
```

---

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

1. Clone the repository:

```bash
git clone https://github.com/wagih-2001/MITworx.git
```

2. Navigate to the project directory:

```bash
cd MITworx
```

3. Install dependencies:

```bash
npm install
```

4. Start the development server:

```bash
npm run dev
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Command | Description |
| ------- | ----------- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |

---

## Project Type

**Frontend – Static Corporate Website**

This repository contains the frontend implementation and presentation layer. It does not include a custom backend API or database integration.

---

## Author

**Wagih Ahmed**

- GitHub: [wagih-2001](https://github.com/wagih-2001)
- LinkedIn: [Wagih Ahmed](https://www.linkedin.com/in/wagih-ahmed12/)
