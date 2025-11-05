# Responsive Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript. This template is perfect for developers and designers looking to showcase their work and skills.

## Features

- **Responsive Design**: Fully responsive layout that works seamlessly on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean and professional design with smooth animations and transitions
- **Interactive Navigation**: Sticky navigation bar with smooth scrolling and mobile menu toggle
- **Multiple Sections**:
  - Hero section with call-to-action buttons
  - About section with personal introduction
  - Projects showcase with grid layout
  - Skills section categorized by expertise
  - Contact form with validation
  - Social media links
- **Performance Optimized**: Lightweight and fast-loading
- **Easy to Customize**: Well-structured code with CSS variables for easy theming

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- JavaScript (ES6+)

## Getting Started

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```

2. Open `index.html` in your browser to view the website

3. Customize the content:
   - Update personal information in `index.html`
   - Modify colors and styles in `styles.css` (check CSS variables in `:root`)
   - Add your own projects and skills
   - Replace placeholder images with your own

## Customization Guide

### Changing Colors

Edit the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    --text-color: #1f2937;
    /* ... more variables */
}
```

### Adding Projects

Add new project cards in the projects section of `index.html`:

```html
<div class="project-card">
    <div class="project-image">
        <div class="image-placeholder">Project Name</div>
    </div>
    <div class="project-content">
        <h3>Your Project</h3>
        <p>Project description</p>
        <div class="project-tags">
            <span class="tag">Technology 1</span>
            <span class="tag">Technology 2</span>
        </div>
        <div class="project-links">
            <a href="#" class="project-link">View Demo</a>
            <a href="#" class="project-link">View Code</a>
        </div>
    </div>
</div>
```

### Updating Skills

Edit the skills section in `index.html` to match your expertise.

## File Structure

```
├── index.html          # Main HTML file
├── styles.css          # Stylesheet with responsive design
├── script.js           # JavaScript for interactivity
└── README.md          # Project documentation
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Future Enhancements

- Add backend integration for contact form
- Implement dark mode toggle
- Add blog section
- Include project filtering by technology
- Add animations library (AOS, GSAP)
- Add testimonials section

## License

This project is open source and available under the MIT License.

## Contact

Feel free to reach out if you have any questions or suggestions!

---

Made with care for developers and designers.
