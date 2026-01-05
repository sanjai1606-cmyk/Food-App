# Copilot Instructions for Food Munch Website

## Project Overview
This is a **responsive food delivery website** (Food Munch) built as a single-page HTML application with Bootstrap 4, jQuery, and Font Awesome icons. The site showcases a modern food ordering platform with multiple sections highlighting services, menu items, delivery options, and customer engagement.

## Architecture & Structure

### Single-File Design
- **food.html** is the only file in the project - a complete, self-contained website
- All styling is embedded in `<style>` tags within the HTML head
- External dependencies are loaded via CDN (Bootstrap, jQuery, Popper.js, Font Awesome)

### Key Sections (in order of appearance)
1. **Navigation Bar** - Fixed navbar with logo and internal navigation links
2. **Banner Section** - Hero section with call-to-action buttons
3. **Why Choose Us (WCU)** - Three-card section highlighting service benefits
4. **Explore Menu** - 9-grid menu item cards showcasing food categories
5. **Healthy Food Section** - Left image + right content layout
6. **Delivery & Payment** - Right image + left content layout with payment icons
7. **Thank You Section** - Customer appreciation section with gift redemption
8. **Follow Us** - Social media icons (Twitter, Instagram, Facebook)
9. **Footer** - Contact and address information

## Design Patterns & Conventions

### Color Scheme
- **Primary Brand Color**: `#d0b200` (gold/yellow) - used for buttons, links, accents
- **Dark Text**: `#323f4b` (dark blue-gray) - body text
- **Heading Color**: `#183b56` (darker blue) - section headings
- **Light Gray**: `#5a7184` - descriptive text
- **Background Alternates**: White and `#f9fbfe` (very light blue)

### CSS Class Naming Convention
Classes follow a descriptive, semantic naming pattern:
- `.{section-name}-section` - container divs (e.g., `.wcu-section`, `.explore-menu-section`)
- `.{section-name}-{element}-{property}` - specific styled elements (e.g., `.wcu-card-title`, `.menu-item-image`)
- Examples: `.banner-heading`, `.footer-section-mail-id`, `.payment-card-img`

### Responsive Grid System
- Uses Bootstrap 4's grid system exclusively
- **Breakpoints**:
  - `col-12` - full width (mobile/all sizes)
  - `col-md-*` - medium screens and up (tablet)
  - `col-lg-*` - large screens and up (desktop)
- Menu section uses `col-lg-3` for 4-column grid on desktop

### Button Styles
- **Primary Button** (`.custom-button`): Solid gold background, white text
- **Outline Button** (`.custom-outline-button`): Transparent background, gold border and text
- Both have fixed width (130px) and height (45px)

### Card Hover Effects
- `.menu-item-card:hover` applies `transform: scale(1.1)` and shadow effect
- This creates a subtle lift animation on menu items

### Typography
- **Font**: Roboto (imported via CDN link in Bootstrap)
- **Heading sizes**: 28px (main sections), 22px (card titles), 18px (menu titles)
- **Font weights**: 300 (light/banner), 500 (medium/card titles), 700 (bold/headings)

## Interactive Elements

### Navigation Links
- Internal page navigation using anchor links (`id` attributes):
  - `#wcuSection` → Why Choose Us
  - `#exploreMenuSection` → Explore Menu
  - `#deliveryPaymentSection` → Delivery & Payment
  - `#followUsSection` → Follow Us

### Button Interactions
- "Menu" button (banner) calls JavaScript: `display(exploreMenuSection)`
  - **Note**: This function is referenced but not defined in the file - likely needs implementation or stub
- Other buttons are placeholder links (no href or functionality implemented)

### Responsive Navigation Collapse
- Uses Bootstrap navbar toggle for mobile menu collapse
- `data-toggle="collapse"` and `data-target="#navbarNavAltMarkup"`

## Known Issues & Incomplete Features
- `display()` JavaScript function is called but not defined - needs implementation
- Button links are empty href="#" placeholders
- No form submission or backend integration
- Images are external CDN resources (cloudfront.net) - may fail if external service is down

## Styling Implementation Tips
- Use consistent spacing: Bootstrap padding classes (`p-3`, `mb-3`, `pt-5`, `pb-5`)
- Apply background color classes to section containers, not individual elements
- Use `d-flex`, `justify-content-*`, and `align-items-*` for layout flexibility
- Use `.text-center` for center alignment where needed
- Use `order-1`, `order-md-2` for reordering content on different screen sizes

## Common Edits
When modifying this file:
1. **Adding sections**: Follow the section div pattern with `id`, class, and grid layout
2. **Changing colors**: Update relevant CSS variables (the gold color appears throughout)
3. **Updating content**: Maintain the HTML structure exactly to preserve Bootstrap styling
4. **Adding images**: Ensure responsive image classes (`w-100`, `.menu-item-image`, etc.)
5. **Form integration**: Will require adding `<form>` elements and backend connectivity
