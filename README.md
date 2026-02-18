# AutoPro - Car Sales Landing Page

A modern, professional landing page for a car sales advisor business. This fully responsive website showcases vehicle inventory, services, and provides an easy way for potential customers to get in touch.

## Features

### 🎯 Key Sections
- **Navigation Bar** - Sticky navigation with smooth scrolling links
- **Hero Section** - Eye-catching banner with call-to-action button
- **About Section** - Highlights key benefits (Wide Selection, Best Prices, Full Transparency, Warranty Support)
- **Services Section** - Details of 6 core services offered
- **Featured Vehicles** - Showcase of 3 premium vehicles with pricing
- **Testimonials** - Customer reviews and ratings
- **Contact Section** - Contact form and business information
- **Footer** - Quick links and company information

### ✨ Interactive Features
- Mobile-responsive hamburger menu
- Smooth scroll navigation
- Contact form validation
- Toast notifications for user feedback
- Scroll-to-top button
- Animated cards on scroll
- Hover effects throughout
- Form submission handling

### 🎨 Design Highlights
- Modern gradient color scheme
- Professional typography
- Responsive grid layouts
- Smooth animations and transitions
- Mobile-first design approach
- Accessible form inputs

## File Structure

```
peahwebsite/
├── index.html          # Main HTML structure
├── styles.css          # All styling and responsive design
├── script.js           # Interactive functionality
└── README.md          # This file
```

## Getting Started

### Quick Start
1. Open `index.html` in your web browser
2. No build process or dependencies required - pure HTML, CSS, and JavaScript

### Customization

#### Change Company Information
Edit the following sections in `index.html`:
- **Company Name**: Update `<h1>AutoPro</h1>` in the navbar
- **Contact Details**: Update phone, email, and address in the contact section
- **Hours**: Modify the business hours in the contact info
- **Featured Vehicles**: Edit vehicle names, prices, and details

#### Modify Colors
Edit the CSS variables in `styles.css` (lines 6-14):
```css
:root {
    --primary-color: #2c3e50;      /* Main dark color */
    --secondary-color: #e74c3c;    /* Accent red color */
    --accent-color: #3498db;       /* Blue accent */
    --light-bg: #ecf0f1;           /* Light background */
    /* ... other variables ... */
}
```

#### Add More Vehicles
Duplicate a `.vehicle-card` div and update:
- Background gradient color
- Vehicle name
- Price
- Mileage and year

#### Update Services
Modify the service cards in the Services section to match your offerings

## Responsive Breakpoints

- **Desktop**: 1200px+ (full layout)
- **Tablet**: 768px - 1199px (adjusted spacing)
- **Mobile**: Below 768px (single column, hamburger menu)
- **Small Mobile**: Below 480px (compact sizes)

## Form Handling

The contact form currently:
- ✅ Validates required fields
- ✅ Validates email format
- ✅ Shows success notification
- ✅ Resets form after submission

**To integrate with backend:**
1. Update the form's `action` attribute to point to your server
2. Use `method="POST"` for server-side handling
3. Or, modify `script.js` to send form data via fetch/axios

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Tips

- All CSS is in a single file for quick loading
- No external dependencies
- Optimized animations using CSS keyframes
- Images use gradients instead of image files (faster loading)

## SEO Considerations

The HTML includes:
- Semantic HTML5 structure
- Descriptive title and meta tags
- Proper heading hierarchy
- Alt text ready for images

To improve SEO:
1. Add `<meta name="description">` tag
2. Add `<meta name="keywords">` tag
3. Include structured data (Schema.org)
4. Optimize images when you add them
5. Add Google Analytics tracking

## Future Enhancements

- [ ] Add database integration for vehicle inventory
- [ ] Implement actual form submission to email/database
- [ ] Add image gallery with lightbox
- [ ] Integrate payment/financing calculator
- [ ] Add blog section
- [ ] Implement appointment booking system
- [ ] Add customer testimonial submission form
- [ ] Integrate with CRM system

## Contact & Support

For questions about customization or deployment, refer to the contact information in the website footer.

---

**Created**: February 2026
**License**: Free to use and modify
**Version**: 1.0
