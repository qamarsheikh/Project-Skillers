# Skillers (Xirfadlayasha) - Website Specification

## 1. Project Overview
- **Project Name:** Skillers (Xirfadlayasha)
- **Project Type:** Multi-page educational website
- **Core Functionality:** Help people learn new skills, find learning resources, and grow professionally
- **Target Users:** Youth, students, professionals seeking skill development

## 2. UI/UX Specification

### Layout Structure
- **Pages:** index.html, about.html, contact.html
- **Grid:** CSS Grid + Flexbox hybrid
- **Responsive Breakpoints:**
  - Mobile: < 768px
  - Tablet: 768px - 1024px
  - Desktop: > 1024px

### Visual Design

#### Color Palette
- **Primary:** #2563EB (Blue)
- **Primary Dark:** #1D4ED8
- **Primary Light:** #DBEAFE
- **Secondary:** #0F172A (Dark slate)
- **Accent:** #10B981 (Emerald green)
- **Background:** #F8FAFC (Light gray)
- **Card Background:** #FFFFFF
- **Text Primary:** #1E293B
- **Text Secondary:** #64748B
- **Border:** #E2E8F0

#### Typography
- **Font Family:** 'Inter', sans-serif (Google Fonts)
- **Headings:** 
  - H1: 3rem/48px, font-weight 700
  - H2: 2.25rem/36px, font-weight 600
  - H3: 1.5rem/24px, font-weight 600
- **Body:** 1rem/16px, font-weight 400
- **Small:** 0.875rem/14px

#### Spacing System
- **Base unit:** 8px
- **Section padding:** 80px vertical, 24px horizontal
- **Card padding:** 24px
- **Element gaps:** 16px, 24px, 32px

#### Visual Effects
- **Border radius:** 12px (cards), 8px (buttons), 50% (avatars)
- **Shadows:** 
  - Card: 0 4px 6px -1px rgba(0,0,0,0.1)
  - Button hover: 0 10px 15px -3px rgba(0,0,0,0.1)
- **Transitions:** 0.3s ease for all interactive elements

### Components

#### Navigation Bar
- Fixed top, white background with subtle shadow
- Logo (left), nav links (center), search bar (right on desktop)
- Mobile: hamburger menu
- Links: Home, Courses, Resources, About, Contact

#### Hero Section
- Full-width gradient background (blue to dark)
- Left-aligned text with headline, subtext, CTAs
- Abstract geometric shapes decoration

#### Buttons
- Primary: Blue background, white text
- Secondary: White/light background, blue text
- Hover: Scale 1.02, shadow, color darken

#### Cards
- White background, subtle shadow
- Rounded corners, padding 24px
- Icon/image on top, content below

#### Search Bar
- Rounded input with search icon
- Live filtering on course listings

#### Testimonials
- Avatar, quote, name, role
- Carousel style with dots

#### Forms
- Modern input fields with labels
- Focus states with blue border
- Validation styling

## 3. Functionality Specification

### Core Features

#### Homepage (index.html)
1. **Navigation** - Fixed header with logo, links, search
2. **Hero Section**
   - Title: "Build Your Skills, Build Your Future"
   - Subtitle: "Unlock your potential with expert-led courses and resources"
   - CTAs: "Start Learning", "Explore Courses"
3. **Skills Categories Grid**
   - Web Development
   - Graphic Design
   - Programming (C++, Python, etc.)
   - English Language
   - Technology & AI
   - Each with icon, title, course count
4. **Learning Resources Section**
   - Two columns: Free & Paid platforms
   - Free: Coursera, edX, Khan Academy, freeCodeCamp, YouTube
   - Paid: Udemy, Skillshare, LinkedIn Learning, Pluralsight
5. **Featured Courses Section**
   - Course cards with title, description, price, level, duration
6. **Special Enrollment Section**
   - "Enroll Now: Graphic Design Course"
   - Course description, duration, price, enroll button
7. **Search Bar** - Filters courses in real-time
8. **Testimonials Section** - User quotes carousel

#### About Page (about.html)
- Mission statement explaining Skillers' purpose
- Vision for helping youth gain skills and opportunities

#### Contact Page (contact.html)
- Contact form: Name, Email, Message
- Submit functionality (visual only)

### User Interactions
- Smooth scroll to sections
- Mobile menu toggle
- Search filtering on course cards
- Button hover effects
- Card hover lift effect

## 4. Acceptance Criteria

### Visual Checkpoints
- [x] Soft blue/white color scheme applied consistently
- [x] Modern card-based layout with shadows
- [x] Responsive on mobile, tablet, desktop
- [x] Typography hierarchy clear
- [x] All buttons have hover states

### Functionality Checkpoints
- [x] Navigation works on all pages
- [x] Search filters course cards correctly
- [x] Mobile menu opens/closes
- [x] Forms have required field attributes
- [x] All sections present per spec

### Content Checkpoints
- [x] Hero title: "Build Your Skills, Build Your Future"
- [x] Hero CTAs: "Start Learning", "Explore Courses"
- [x] All 5 skill categories listed
- [x] Free resources (5 platforms)
- [x] Paid resources (4 platforms)
- [x] Special graphic design enrollment section
- [x] About page with mission
- [x] Contact form with Name, Email, Message