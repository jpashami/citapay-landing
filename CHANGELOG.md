# Changelog - Citapay Landing Page

## [2.0.0] - 2025-10-21

### Major Content Restructure
- Complete overhaul of landing page content based on new messaging strategy
- Changed focus from general crypto payments to non-custodial remittance platform
- Updated tagline: "Send Money Without Borders, Without Custody"
- New subtitle: "Own your money. Move it anywhere. Instantly."

### Hero Section Changes
- Added hero tagline with uppercase styling
- Replaced hero stats with three key feature highlights (keys, fees, instant settlement)
- Updated hero title and description to emphasize non-custodial remittance
- Changed CTA buttons from "Start Building" to "Join the Beta"

### Section Updates
- **How It Works**: Changed from 3 steps to 4 steps
  - Step 1: Create or Connect Your Wallet
  - Step 2: Choose Your Corridor (CAD to IRR, PHP, INR, etc.)
  - Step 3: Transfer Instantly
  - Step 4: Receiver Gets Local Currency
  - Added "No banks. No custodians. No waiting." tagline

- **Why Citapay**: Replaced features grid with comparison table
  - Side-by-side comparison: Traditional Remittance vs Citapay
  - Covers: Custody, Speed, Fees, Transparency, Accessibility

- **Our Promise**: New section replacing old benefits
  - Non-Custodial by Design
  - Transparent Compliance
  - Community-Driven Growth
  - Hybrid Settlement Rails

- **Who It's For**: New section targeting specific audiences
  - Immigrants & Families
  - SMEs & Freelancers
  - Merchants

- **Mission**: New section with company mission statement

### CTA Section
- Changed title from "Ready to Transform Your Payment System?" to "Join the Movement"
- Updated subtitle to focus on beta launch and trustless finance
- Changed primary button from "Get Started Now" to "Join the Beta Waitlist"
- Changed secondary button to "Contact Us" with email link
- Added email display: hello@citapay.com

### Navigation Updates
- Changed nav items from Features/Benefits to How It Works/Why Citapay/Who It's For
- Updated "Get Started" button to "Join Beta"

### CSS Additions
- Added styling for hero-tagline and hero-features
- Added comparison-table styling with gradient header
- Added promise-grid and promise-card styling
- Added audience-grid and audience-card styling
- Added mission section styling
- Added cta-email styling
- Updated responsive styles for all new sections
- Mobile-optimized comparison table (stacks vertically)

### JavaScript Updates
- Added animation support for new sections (promise-card, audience-card, comparison-row)

### Footer Updates
- Updated footer description to match new messaging
- Updated footer navigation links to match new structure

## [1.1.0] - 2025-10-21

### Changed
- Replaced Bitcoin symbol (₿) with actual Citapay logo image (citapay_logo.png)
- Updated navbar logo to use citapay_logo.png
- Updated footer logo to use citapay_logo.png with white filter
- Added favicon using citapay_logo.png

### Technical Details
- Modified index.html to include favicon link in head section
- Changed logo-icon from span to img element in navbar and footer
- Updated CSS for .logo-icon to style image (height: 40px) instead of text
- Added filter to footer logo for white color effect on dark background
- Logo maintains aspect ratio with auto width

## [1.0.0] - 2025-10-21

### Added
- Initial project setup
- Created version.json to track project version (v1.0.0)
- Created CHANGELOG.md to track all code changes
- Created index.html with modern, responsive landing page
- Created styles.css with modern UI/UX design
- Created script.js for interactive animations and smooth scrolling
- Implemented hero section with CTA buttons
- Added features section highlighting trustless payment benefits
- Added "How It Works" section with step-by-step process
- Added benefits section with key value propositions
- Added footer with social links and contact information
- Implemented responsive design for mobile, tablet, and desktop
- Added smooth scroll animations and interactive effects
- Integrated version display in footer

### Technical Details
- Used modern CSS Grid and Flexbox for layout
- Implemented CSS animations and transitions
- Added Intersection Observer API for scroll animations
- Responsive breakpoints: 768px (tablet), 480px (mobile)
- Color scheme: Blue gradient theme (#667eea to #764ba2)

