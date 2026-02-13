# Digital Marketing Agency Website

A modern, responsive digital marketing agency website built with clean HTML, CSS, and JavaScript. This project is designed for educational purposes and can be easily deployed to GitHub Pages.

## 📋 Features

- **Responsive Design**: Fully responsive layout that works on all devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Elements**: 
  - Sticky navigation with mobile hamburger menu
  - Tabbed content for case studies
  - Animated statistics counters
  - Smooth scrolling navigation
  - Contact forms with validation
- **Service Sections**: 
  - Web Design & Development
  - SEO Services
  - PPC Advertising
  - Email & SMS Marketing
  - Social Media Management
- **Case Studies**: Industry-specific results showcases
- **Testimonials**: Client reviews section
- **Contact Forms**: Multiple contact points for lead generation

## 🚀 Quick Start

### Local Development

1. Clone this repository:
```bash
git clone https://github.com/yourusername/digital-marketing-agency.git
cd digital-marketing-agency
```

2. Open `index.html` in your browser or use a local server:
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js http-server
npx http-server
```

3. Visit `http://localhost:8000` in your browser

### GitHub Pages Deployment

1. **Create a new repository** on GitHub (e.g., `digital-marketing-agency`)

2. **Initialize and push your code**:
```bash
git init
git add .
git commit -m "Initial commit: Digital marketing agency website"
git branch -M main
git remote add origin https://github.com/yourusername/digital-marketing-agency.git
git push -u origin main
```

3. **Enable GitHub Pages**:
   - Go to your repository on GitHub
   - Click **Settings** → **Pages**
   - Under "Source", select **main** branch
   - Click **Save**
   - Your site will be live at: `https://yourusername.github.io/digital-marketing-agency/`

## 📁 Project Structure

```
digital-marketing-agency/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styling
├── js/
│   └── main.js         # Interactive functionality
├── images/             # Image assets (add your own)
└── README.md           # This file
```

## 🎨 Customization Guide

### Changing Colors

Edit the CSS variables in `css/styles.css`:

```css
:root {
    --primary-color: #4A90E2;    /* Main brand color */
    --secondary-color: #50C878;   /* Secondary accent */
    --accent-color: #FF6B6B;      /* Accent highlights */
    /* ... more variables */
}
```

### Adding Your Own Images

1. Create an `images` folder in your project
2. Add your images to this folder
3. Update image sources in `index.html`:
```html
<img src="images/your-image.jpg" alt="Description">
```

### Modifying Content

- **Company Name**: Search and replace "DigitalBoost" in `index.html`
- **Contact Info**: Update phone, email, and address in the contact section
- **Services**: Modify service cards in the services section
- **Case Studies**: Update statistics and client names in the results section
- **Testimonials**: Replace with real client testimonials

### Adding More Pages

Create additional HTML files (e.g., `about.html`, `services.html`):
```html
<!-- about.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>About Us - DigitalBoost</title>
    <link rel="stylesheet" href="css/styles.css">
</head>
<body>
    <!-- Copy navigation from index.html -->
    <!-- Add your content -->
    <!-- Copy footer from index.html -->
    <script src="js/main.js"></script>
</body>
</html>
```

## 🔧 Technical Details

### Technologies Used
- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (ES6+)**: Interactive features
- **Font Awesome**: Icon library (CDN)

### Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

### Performance Optimizations
- Minimal external dependencies
- Optimized CSS with reusable classes
- Efficient JavaScript with event delegation
- Lazy loading for animations

## 📝 Forms Setup

The contact forms currently display an alert on submission. To connect them to a backend:

### Option 1: Formspree (Easy, Free)
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <!-- form fields -->
</form>
```

### Option 2: Netlify Forms
Add `netlify` attribute to forms if hosting on Netlify:
```html
<form name="contact" method="POST" data-netlify="true">
    <!-- form fields -->
</form>
```

### Option 3: Custom Backend
Modify `js/main.js` to send data to your API:
```javascript
fetch('/api/contact', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(formData)
});
```

## 🎓 Educational Use

This project is designed for educational purposes. You can use it to:
- Learn modern web development practices
- Understand responsive design principles
- Practice HTML, CSS, and JavaScript
- Create a portfolio project
- Modify for school assignments

## ⚖️ Copyright & Usage

This is an **original creation** inspired by common digital marketing agency design patterns. It does NOT copy any existing website's code or content.

**You are free to:**
- ✅ Use for educational purposes
- ✅ Modify for your own projects
- ✅ Use as a template for school work
- ✅ Learn from the code structure

**Please:**
- 📝 Replace all content with your own
- 🎨 Customize the design to make it unique
- 👤 Add your own branding
- 📸 Use your own images

## 🐛 Known Issues & Future Enhancements

### To Implement:
- [ ] Add actual image assets
- [ ] Connect forms to a backend service
- [ ] Add blog section
- [ ] Implement portfolio/work showcase with real projects
- [ ] Add more page templates
- [ ] SEO optimization with meta tags
- [ ] Google Analytics integration
- [ ] Cookie consent banner
- [ ] Accessibility improvements (ARIA labels)

## 📞 Support

For questions or issues with this template:
1. Check the code comments in each file
2. Review the customization guide above
3. Search for similar issues online
4. Modify and experiment with the code

## 📄 License

This project is provided as-is for educational purposes. Feel free to use and modify as needed for your school project.

---

**Built for educational purposes | Modern Web Development | 2026**
