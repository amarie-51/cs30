# Computer Science Bachelor's Degree Website

## Overview
A comprehensive, responsive marketing website for a Bachelor's in Computer Science program targeting prospective students. The site features detailed program information, faculty profiles, admissions requirements, and contact functionality.

## Project Structure

### Pages
- **Home** (`/`): Hero section with program overview, highlights, and student testimonials
- **About Program** (`/about`): Detailed curriculum, learning outcomes, career opportunities
- **Faculty** (`/faculty`): Faculty profiles with photos, bios, and research interests
- **Admissions** (`/admissions`): Requirements, deadlines, application process
- **Contact** (`/contact`): Contact form with validation and campus information

### Key Features
- Responsive navigation with mobile hamburger menu
- Application modal with form validation
- Sticky header with smooth scrolling
- Consistent footer across all pages
- Image gallery with generated assets
- Form validation using Zod schemas
- Toast notifications for user feedback

### Technology Stack
- **Frontend**: React, TypeScript, Tailwind CSS, Wouter (routing)
- **UI Components**: Shadcn UI (Cards, Buttons, Forms, Dialog, Accordion)
- **Forms**: React Hook Form with Zod validation
- **State Management**: TanStack Query
- **Backend**: Express.js with in-memory storage
- **Design**: Custom design system following academic/university aesthetics

### Design System
- **Colors**: Professional blue primary (#217BB8), clean neutrals
- **Typography**: Inter for body, DM Sans for headings
- **Spacing**: Consistent 16/24/32px section padding
- **Components**: Shadcn UI components with custom styling

### Data Models
- **ContactSubmission**: Stores contact form submissions (name, email, message)

## Recent Changes
- **2025-11-20**: Production-ready release completed and approved
  - Fixed mobile navigation z-index layering for reliable toggle button accessibility
  - Refactored backdrop positioning to prevent pointer event blocking
  - Passed comprehensive E2E testing across all pages and responsive breakpoints
  - Application modal and contact form validated with proper error handling
  - All 10 generated images integrated and optimized
- Generated 10 professional images for hero, testimonials, program visuals, and faculty
- Built complete frontend with 5 pages and reusable components
- Implemented responsive navigation with mobile hamburger menu
- Created application modal with comprehensive form validation
- Set up backend contact form API with Zod validation
- Configured design tokens in tailwind.config.ts following design_guidelines.md

## Architecture Decisions
- Using in-memory storage for contact submissions (can be upgraded to database later)
- Form validation on both client and server side for security
- Mobile navigation uses fragment wrapper to separate header and overlay z-index layers
- Backdrop positioned below header (top-[73px]) to keep toggle button accessible
- Modular component structure for easy maintenance
- @assets alias for importing generated images
- Sticky header with z-50 ensures navigation always accessible
