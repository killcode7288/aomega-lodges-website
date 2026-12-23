# Aomega Lodges

A complete, responsive, and modern website for Aomega Lodges - a senior living and assisted living organization based in Calgary, Alberta.

## Project Overview

This website is built with a mobile-first approach, focusing on accessibility, performance, and user experience. It features a clean, professional healthcare-inspired design that conveys trust, compassion, and excellence in senior care.

## Tech Stack

- **HTML5** - Semantic, accessible markup
- **CSS3** - Custom styles with CSS variables for theming
- **Bootstrap 5.3** - Responsive grid system and components
- **Vanilla JavaScript** - All interactive features without external dependencies
- **Bootstrap Icons** - Professional iconography

## Project Structure

```
aomega-lodges/
│
├── index.html          # Home page with hero, services, testimonials, CTA
├── about.html          # Company history, mission, vision, team, timeline
├── locations.html      # All locations with maps and facility details
├── gallery.html        # Filterable photo gallery with lightbox
├── contact.html        # Contact form, map, FAQ, emergency info
│
├── assets/
│   ├── css/
│   │   └── style.css   # Complete custom stylesheet
│   │
│   └── js/
│       └── main.js     # All JavaScript functionality
│
└── README.md           # Project documentation
```

## Design System

### Colors
- **Primary:** `#7A0019` - Deep burgundy conveying trust and warmth
- **Secondary:** `#C9A64B` - Gold accent for elegance
- **Accent:** `#F7F4EE` - Warm off-white for backgrounds
- **Dark:** `#1F2937` - Dark gray for text
- **Light:** `#FFFFFF` - White

### Typography
- **Headings:** Poppins (weights: 400, 500, 600, 700, 800)
- **Body:** Inter (weights: 300, 400, 500, 600, 700)

### Design Features
- Border radius: 16px (cards), 8px (small elements), 24px (large elements)
- Soft, subtle shadows for depth
- Generous white space throughout
- Glassmorphism cards with backdrop blur
- Micro-interactions and smooth hover transitions

## Pages

### Home (index.html)
- Full-viewport hero with parallax background
- Trust section with animated counters
- About preview with image and content
- Services section with 6 service cards
- Locations preview with 3 location cards
- Gallery preview with lightbox
- Why Choose Us with 6 feature cards
- Testimonials carousel with star ratings
- Full-width CTA banner
- Four-column footer

### About (about.html)
- Company history and founding story
- Mission and Vision cards
- 6 Core Values cards
- Interactive timeline with scroll animations
- Leadership team with social links

### Locations (locations.html)
- 3 detailed location pages with images
- Facility feature lists
- Embedded Google Maps (lazy-loaded)
- Location comparison table
- Individual contact buttons per location

### Gallery (gallery.html)
- Category filters: All, Facilities, Residents, Activities, Events
- 24 gallery items with hover effects
- Full lightbox with keyboard navigation
- Previous/Next navigation in lightbox

### Contact (contact.html)
- Contact form with validation
- 4 contact info cards (Phone, Email, Address, Emergency)
- Embedded Google Map
- Office hours display
- 24/7 Emergency support section
- FAQ accordion with 5 common questions

## JavaScript Features

### Core Functionality
- **Sticky Navbar** - Transparent on top, solid on scroll with blur
- **Scroll Animations** - Intersection Observer for fade-in effects
- **Counter Animation** - Animated number counting for statistics
- **Gallery Filter** - Dynamic filtering with smooth transitions
- **Lightbox** - Full-screen image viewer with keyboard controls
- **Testimonial Carousel** - Bootstrap carousel with auto-play
- **Smooth Scroll** - Smooth scrolling for anchor links
- **Back-to-Top Button** - Appears after scrolling 500px

### Extra Features
- **Dark Mode Toggle** - Full dark mode with localStorage persistence
- **Loading Screen** - Animated loader on page load
- **Parallax Hero** - Subtle parallax effect on hero background
- **Form Validation** - Client-side validation with visual feedback
- **Phone Formatting** - Auto-format phone numbers as (XXX) XXX-XXXX
- **Ripple Effect** - Click ripple animation on buttons
- **Lazy Loading** - Images and maps load when scrolled into view
- **Active Nav State** - Current section highlighting in navbar

## Accessibility

- Semantic HTML5 structure
- ARIA labels and roles throughout
- Keyboard navigation support
- Focus-visible outlines
- Screen reader friendly
- Reduced motion support (`prefers-reduced-motion`)
- Color contrast compliance
- Skip links and proper heading hierarchy

## Performance

- Lazy loading for images and iframes
- Compressed and optimized assets
- Efficient CSS with custom properties
- Minimal JavaScript footprint
- SEO-friendly meta tags and Open Graph
- Print styles for better printing experience

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Getting Started

1. Clone or download the repository
2. Open `index.html` in any modern web browser
3. No build process or server required - fully static site

## Contact

**Aomega Lodges**
- Phone: 403-383-2644
- Email: info@aomegalodges.ca
- Address: 1234 Memorial Drive NW, Calgary, AB T2N 0A1

---

Built with care for seniors and their families.

*Client project, published with the client's permission. Live site: https://www.aomegalodges.com/*
