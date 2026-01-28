# Grace SDA Church Website

A professional, fully responsive Seventh-day Adventist church website built with semantic HTML and clean CSS. No frameworks, no JavaScript—just pure HTML and CSS.

## Features

✨ **Complete Website Sections:**
- Header with church name and mission statement
- Sticky navigation bar with smooth scrolling
- Hero section with large background image
- Service times (Sabbath School, Divine Service, Midweek Prayer)
- Multiple ministry cards with images and descriptions
- About section with SDA beliefs and mission
- Contact information with integrated contact form
- Professional footer

🎨 **Design & Styling:**
- Semantic HTML5 structure
- Modern CSS3 with Flexbox layout
- Professional color scheme (blue, green, white, warm accents)
- Rounded corners and subtle hover effects
- Box shadows for depth
- Smooth transitions and animations
- Professional typography

📱 **Fully Responsive:**
- Mobile-first design approach
- Tablets (768px and below)
- Phones (480px and below)
- Extra small devices (320px and below)
- Print-friendly styles
- Touch-friendly navigation

♿ **Accessibility:**
- Semantic HTML elements (header, nav, section, footer, article)
- Descriptive alt text for all images
- Proper heading hierarchy
- Form labels for accessibility
- Good color contrast

## File Structure

```
SDA/
├── index.html          # Main HTML file
├── styles.css          # All CSS styling
├── images/             # Folder for images
│   ├── hero.jpg        # Main hero section background
│   ├── worship.jpg     # Music ministry image
│   ├── youth.jpg       # Youth ministry image
│   ├── prayer.jpg      # Prayer ministry image
│   ├── children.jpg    # Children's ministry image
│   ├── outreach.jpg    # Community outreach image
│   └── family.jpg      # Family ministry image
└── README.md           # This file
```

## Getting Started

### 1. Add Your Images
Place your church images in the `images/` folder with these names:
- `hero.jpg` - Large worship/church building image (recommended: 1920x1080px)
- `worship.jpg` - Choir or worship scene (recommended: 400x300px)
- `youth.jpg` - Young people in group activities (recommended: 400x300px)
- `prayer.jpg` - Prayer circle or prayer meeting (recommended: 400x300px)
- `children.jpg` - Children in education/activities (recommended: 400x300px)
- `outreach.jpg` - Community service activities (recommended: 400x300px)
- `family.jpg` - Family gathering/fellowship (recommended: 400x300px)

### 2. Customize Content
Edit `index.html` to:
- Replace "Grace SDA Church" with your church name
- Update the mission statement
- Modify service times and descriptions
- Update ministry names and descriptions
- Fill in your actual contact information (address, phone, email)
- Customize the About section with your church's specific beliefs
- Update footer copyright year and information

### 3. Deploy
Simply upload all files to your web hosting:
- All `.html` and `.css` files go to the root directory
- The `images` folder with all images

## Customization Guide

### Colors
Edit the CSS variables in `styles.css` (lines 16-22):
```css
:root {
    --primary-color: #1e3a8a;        /* Deep blue */
    --secondary-color: #059669;      /* Green */
    --accent-color: #f59e0b;         /* Amber/Gold */
    --text-dark: #1f2937;
    --text-light: #6b7280;
    --bg-light: #f9fafb;
    --bg-white: #ffffff;
    --border-color: #e5e7eb;
    --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    --shadow-lg: 0 10px 25px rgba(0, 0, 0, 0.15);
}
```

### Fonts
Update the font-family in body styles (line 35):
```css
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
```

### Service Times
Edit the service cards in the HTML for your specific times and descriptions.

### Social Media Links
Add social media links in the footer or header as needed.

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- **No external dependencies** - loads instantly
- **Minimal CSS** - under 20KB
- **Optimized images** - use compressed JPGs/PNGs
- **Fast initial load** - no JavaScript overhead

## Image Recommendations

For best results:
- **Hero image**: 1920x1200px, JPG format, 200-300KB
- **Ministry cards**: 400x300px, JPG format, 50-100KB each
- **All images**: Use web-optimized formats (JPG or WebP)
- **Alt text**: Always provide descriptive alt text

## Tips for Success

1. **High-quality images**: Use professional church photography
2. **Keep text concise**: Visitors scan quickly—be brief and impactful
3. **Test responsiveness**: Check on actual phones and tablets
4. **Update regularly**: Keep service times and information current
5. **Accessibility**: Ensure images have good alt text
6. **Contact info**: Make it easy to find and obvious

## Hosting Options

- Netlify (free, easy deployment)
- Vercel (free, fast)
- GitHub Pages (free)
- Traditional web hosting (cPanel, etc.)
- Shared hosting services

## Making It Live

1. Purchase a domain (e.g., gracesdachurch.org)
2. Upload files to your hosting
3. Update DNS to point to your host
4. Test all links and forms
5. Set up email forwarding for contact forms

## Notes

- The contact form is a static HTML form. To make it functional, you'll need a backend service or form handler (FormSubmit, Formspree, etc.)
- This is a static website—no database needed
- All styling is inline in the CSS file for easy customization
- No dependencies or build tools required

## License

This template is provided for use by Seventh-day Adventist churches and religious organizations.

---

**Created:** January 2026  
**Updated:** Optimized for real-world church deployment
