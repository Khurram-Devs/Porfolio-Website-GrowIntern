# Khurram Iqbal - Portfolio Website

A professional, responsive portfolio website showcasing the work, skills, and services of Khurram Iqbal, a web designer and developer from Pakistan. Built as a single-page application with smooth scrolling, animated elements, and interactive features.

## Table of Contents

1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [Technologies & Dependencies](#technologies--dependencies)
4. [Installation & Setup](#installation--setup)
5. [Usage](#usage)
6. [Features](#features)
7. [Responsive Design](#responsive-design)
8. [Browser Compatibility](#browser-compatibility)
9. [Credits](#credits)

---

## Overview

This repository contains the source code for a personal portfolio website featuring:

- **Header/Navigation** with smooth mobile menu toggle
- **Services** section with interactive card grid
- **Portfolio** gallery with isotope filtering
- **About** section with skills progress bars and counters
- **Records** counter animation section
- **Blog** showcase with card layout
- **Testimonials** carousel (Swiper)
- **Contact** form and information
- **Hire Me** section
- **Footer** with social links and copyright

The design features custom shapes, layered overlays, animated progress bars, counter animations, and a responsive layout that adapts from 320px to 1920px+.

---

## Project Structure

```
Porfolio-Website-GrowIntern/
├── index.html          # Main HTML document
├── cv.pdf              # Curriculum Vitae download
├── css/
│   └── style.css       # All custom styles
├── img/
│   ├── shapes/         # Decorative SVG/PNG shapes
│   ├── portfolio/      # Portfolio project images
│   ├── blog/           # Blog post thumbnail images
│   └── assets/         # Icons, person photo, etc.
└── js/
    ├── app.js          # Interactive functionality
    └── isotope.pkgd.min.js # Isotope grid filtering
```

### Key HTML Sections

| Section | ID | Description |
|---------|-----|-------------|
| Header | `#header` | Navigation, hero with profile image |
| Services | `#services` | Feature cards with UI/UX, Web Dev, App Responsive |
| Portfolio | `#portfolio` | Filterable gallery grid |
| About | `#about` | Skills progress bars, personal info |
| Records | `#records` | Counter animations (projects, clients, hours, awards) |
| Blog | `#blog` | Latest posts carousel |
| Testimonials | `#testimonials` | Client reviews (Swiper slider) |
| Contact | `#contact` | Contact form and info |
| Hire Me | `#hireme` | Call-to-action |
| Footer | `.footer` | Links, social, copyright |

---

## Technologies & Dependencies

### Frontend

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, animations, responsive design
- **JavaScript** (Vanilla) - Interactivity
- **jQuery 3.5.1** - For Isotope filtering (`<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.5.1/jquery.min.js">`)
- **Swiper 7.x** - Testimonials carousel (`<script src="https://unpkg.com/swiper/swiper-bundle.min.js">`)
- **Font Awesome 5.15.1** - Icons (`<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.1/css/all.min.css">`)

### Assets

- **Custom Font**: "TT Interphases Pro Mono Trial Regular" (`css/style.css` references `TT Interphases Pro Mono Trial Regular.ttf`)
- **Images**: 40+ PNG/SVG images in `img/` and `img/portfolio/`

### No Build Step

This is a **static website** with no build process, package manager, or compilation required. All dependencies are loaded via CDN.

---

## Installation & Setup

Since this is a static portfolio website, there is no installation or build process. To run locally:

1. **Clone or download** the repository
2. **Open `index.html`** in any modern web browser

```bash
# Option 1: Using git
git clone <repository-url>
cd Porfolio-Website-GrowIntern
open index.html  # macOS
# or: start index.html  # Windows
# or: xdg-open index.html  # Linux

# Option 2: Simply download and double-click index.html
```

**No dependencies need to be installed.** All CSS, JavaScript, and fonts are loaded from CDN links in the HTML file.

### Local Development

- Use any code editor (VS Code, Sublime Text, etc.)
- Open `index.html` directly or use the Live Server extension for automatic reloading
- No npm scripts, no task runners, no environment configuration required

---

## Usage

### Opening the Site

Simply open `index.html` in a browser. The page is a single-page application with smooth scroll navigation.

### Navigation

- Click top-level navigation links to scroll to sections
- On mobile, click the hamburger menu (`.hamburger-menu`) to toggle the navigation
- Close the mobile menu by clicking any navigation link

### Portfolio Filtering

Click filter buttons (All, UI/UX, Web Dev, App Dev, Logo Design) to filter the portfolio grid. Uses Isotope for filtered masonry layout.

### Skills Progress Bars

Scroll down to the "About" section. Skills progress bars animate to their respective percentages when they enter the viewport.

### Counter Animation

The "Records" section contains animated counters that count up when the section scrolls into view.

### Testimonials Slider

The testimonial section features a Swiper-based auto-rotating carousel with navigation arrows. 3-second autoplay delay.

### Contact Form

The contact form includes fields for:
- First Name
- Last Name
- Phone
- Email
- Message

Form fields have focus/blur styling but do not submit to a backend (this is a static frontend showcase).

---

## Features

| Feature | Description |
|---------|-------------|
| **Responsive Design** | Fully responsive from 320px to 1920px+ with breakpoints at 1280px and 850px |
| **Smooth Scroll** | `scroll-behavior: smooth` on `html`; smooth navigation between sections |
| **Mobile Menu** | Hamburger menu toggles mobile navigation with overlay |
| **Isotope Filtering** | Portfolio gallery with category filtering |
| **Skills Animation** | Progress bars animate on scroll into view |
| **Counter Animation** | Numbers count up when Records section enters viewport |
| **Testimonials Carousel** | Swiper-based auto-rotating slider with prev/next navigation |
| **Custom Shapes** | Layered decorative shapes throughout the design |
| **CSS Variables** | Centralized color variables in `:root` for easy theming |
| **Font Awesome Icons** | Comprehensive icon set for navigation, features, contact |
| **Cross-Browser** | Tested on modern browsers |

---

## Responsive Design

The layout responds to three primary breakpoints:

| Breakpoint | Max Width | Changes |
|------------|-----------|---------|
| **Large** | 1280px | Reduced font sizes, smaller shapes, compact grids |
| **Medium** | 850px | Single-column layout, hamburger menu visible, stacked grids |
| **Small** | 320px+ | Fully stacked, touch-friendly sizes |

### Key Responsive Behaviors

- **Navigation**: Collapses to hamburger menu below 850px; off-canvas slide-in on mobile
- **Grid Layouts**: Services cards, portfolio items, and about info stack vertically
- **Image Sizes**: Hero image, portfolio images, and about images scale proportionally
- **Typography**: Font sizes progressively scale down from desktop to mobile
- **Testimonial Swiper**: Adapts navigation and slide settings

---

## Browser Compatibility

Tested and functional on:

- **Chrome** 80+
- **Firefox** 75+
- **Safari** 13+
- **Edge** 80+
- **Opera** 65+

### Known Dependencies

- **jQuery 3.5.1** - Required for Isotope initialization
- **Swiper Bundle** - Required for testimonials carousel
- **Font Awesome 5.15.1** - Required for icons
- **Custom TTF Font** - "TT Interphases Pro Mono Trial Regular" for UI text

---

## Credits

### Design & Development

- **Khurram Iqbal** - Designer & Developer
  - Email: ikurram765@gmail.com
  - Location: Karachi, Pakistan
  - Phone: +92-312-2965579

### External Resources

- **Font Awesome** - Icon library (`https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.1/css/all.min.css`)
- **Swiper** - Modern touch slider (`https://unpkg.com/swiper/swiper-bundle.min.js`)
- **jQuery** - Fast JS library (`https://cdnjs.cloudflare.com/ajax/libs/jquery/3.5.1/jquery.min.js`)
- **Google Fonts / Custom TTF** - Typography assets

### Images

All images are stored in the `img/` directory and `img/portfolio/` subdirectory. Includes profile photos, project screenshots, blog thumbnails, and decorative shapes.

---

## Customization

### Colors

Color variables are defined in `css/style.css` at the `:root` level:

```css
:root {
  --dark-one: #333;
  --dark-two: #7a7a7a;
  --main-color: #f57500;
  --light-one: #fff;
  --light-two: #f9fafb;
  --light-three: #f6f7fb;
}
```

Main accent color: `#f57500` (orange). Change this variable to update the primary color throughout the site.

### Font

The custom font "TT Interphases Pro Mono Trial Regular" is referenced in `css/style.css`:

```css
@font-face {
  font-family: interphases;
  src: url(TT\ Interphases\ Pro\ Mono\ Trial\ Regular.ttf);
}
```

Place the TTF file in the `css/` directory or update the `src` URL to point to a web-hosted font.

### Content

Edit `index.html` to modify:

- Navigation links and labels
- Service card titles and descriptions
- Portfolio items (images, categories, descriptions)
- Skills progress percentages
- Counter numbers in the Records section
- Blog post dates and titles
- Testimonial text and author info
- Contact information (email, phone, address)
- Footer copyright year and links

### Shapes & Overlays

Positional coordinates for decorative shapes are CSS-customized per section (e.g., `header .points1`, `.portfolio .circle`, `.records .wave1`). Adjust `top`, `left`, `right`, `bottom`, `width`, and `opacity` properties as needed.

---