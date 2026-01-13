# Design Guidelines: Computer Science Bachelor's Degree Website

## Design Approach
**Reference-Based Approach** drawing inspiration from modern university websites (MIT OpenCourseWare, Stanford Online, Georgia Tech) combined with contemporary SaaS clarity. This educational platform requires both credibility and inspiration to convert prospective students.

## Typography System

**Font Stack**: 
- Primary: Inter or DM Sans (headings, navigation)
- Secondary: System UI stack (body text, forms)

**Hierarchy**:
- H1: text-5xl md:text-6xl lg:text-7xl, font-bold, tracking-tight
- H2: text-4xl md:text-5xl, font-bold
- H3: text-2xl md:text-3xl, font-semibold
- H4: text-xl md:text-2xl, font-semibold
- Body: text-base md:text-lg, leading-relaxed
- Small: text-sm md:text-base

## Layout System

**Spacing Primitives**: Use Tailwind units 4, 6, 8, 12, 16, 20, 24 consistently
- Section padding: py-16 md:py-24 lg:py-32
- Component gaps: gap-8 md:gap-12
- Card padding: p-6 md:p-8
- Container: max-w-7xl mx-auto px-6 md:px-8

**Grid Patterns**:
- Student testimonials: grid-cols-1 md:grid-cols-3 gap-8
- Faculty profiles: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8
- Program highlights: grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6
- Key info grid: grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-4

## Component Library

**Navigation**:
- Sticky header with backdrop blur effect
- Desktop: horizontal flex layout with logo left, nav center/right, CTA button
- Mobile: hamburger menu (Heroicons menu/x icons) with slide-in drawer
- Links: uppercase text-sm tracking-wide with subtle underline on hover

**Hero Section** (Home page):
- Full-width with large background image
- Overlay gradient for text readability
- Centered content: H1 + supporting text + dual CTAs (primary "Apply Now", secondary "Explore Program")
- Height: min-h-screen or min-h-[600px] md:min-h-[700px]
- Buttons with backdrop-blur-sm bg-opacity backgrounds

**Cards**:
- Student testimonials: Rounded-lg shadow-lg with white background
  - Profile photo: w-24 h-24 rounded-full mx-auto
  - Quote in quotes with italic styling
  - Name + class year below
- Faculty cards: Similar rounded-lg with photo, name, title, truncated bio with "Read More" expansion
- Highlight cards: Icon at top, bold title, description, minimal shadow

**Forms**:
- Contact form: Single column layout, max-w-2xl
- Input fields: Rounded-md borders, focus:ring states, p-4 spacing
- Labels: text-sm font-medium above inputs
- Submit button: w-full on mobile, w-auto on desktop
- Modal application form: Centered overlay with backdrop blur, max-w-2xl, scrollable content

**Curriculum Display**:
- Accordion pattern for year-by-year breakdown (Heroicons chevron-down)
- Each year: Bold header with course count, expandable course list
- Course cards: Grid of 2-3 columns with course code + title

**Footer**:
- 4-column grid on desktop (Program Links, Quick Links, Contact, Social)
- Stack on mobile
- Social icons: w-6 h-6 from Heroicons (github, linkedin, twitter, facebook)
- Copyright and links at bottom

**Modals**:
- Full-screen overlay with rgba backdrop
- Centered card with close button (X icon)
- Smooth fade-in animation
- Trap focus within modal when open

## Images

**Hero Image** (Home):
- Full-width background image showing diverse students collaborating on laptops/coding
- Modern campus or tech lab environment
- High contrast for text overlay readability

**Student Testimonials** (Home - 3 photos):
- Professional headshots of current students
- Diverse representation
- Round cropping (aspect-square then rounded-full)
- 320x320px minimum resolution

**Program Visuals** (About Program - 3-4 photos):
- Students in computer labs working on projects
- Classroom/lecture hall scene
- Students collaborating in study groups
- Campus outdoor shot with students

**Faculty Photos** (Faculty page - 6-8 photos):
- Professional headshots on neutral backgrounds
- Consistent sizing: aspect-square, 400x400px minimum
- Formal academic attire

**Placement Strategy**:
- Hero: Full viewport width, fixed background attachment
- Testimonials/Faculty: Within cards, top placement
- About Program: Interspersed between content sections, some full-width, some 2-column with text

## Accessibility & Interactions

- All images with descriptive alt text
- Form inputs with associated labels and ARIA attributes
- Keyboard navigation for modals (ESC to close, TAB trapping)
- Focus visible states on all interactive elements
- Minimum touch target: 44x44px on mobile
- Skip to main content link for screen readers

## Page-Specific Layouts

**Home**: Hero → Program Overview (2-column) → Highlights (4-column grid) → Student Stories (3-column testimonial cards)

**About Program**: Intro section → Key Info Grid (5-column stats) → Learning Outcomes (2-column with icons) → Curriculum Accordion → Career Opportunities (grid cards with icons) → Why Choose (feature list with images)

**Faculty**: Page header → Faculty grid (3 columns) with expandable bio interactions

**Admissions**: Requirements checklist → Timeline (horizontal on desktop, vertical mobile) → Application Steps (numbered cards) → CTA with modal trigger

**Contact**: 2-column split (form left, info right on desktop) → Map placeholder → Social links row