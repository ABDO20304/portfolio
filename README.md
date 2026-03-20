# Portfolio Website - Professional Web Developer

A modern, responsive portfolio website built with HTML, CSS, and JavaScript featuring a dark theme with neon glow effects.

## 🚀 Features

### Design & Theme
- **Dark Theme**: Modern dark background with vibrant orange/pink glow effects
- **Neon Borders & Shadows**: Glowing borders and shadow effects throughout
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Google Fonts**: Poppins font for modern typography

### Sections
1. **Navigation Bar**
   - Sticky navigation with blur effect
   - Smooth scroll to sections
   - Mobile responsive hamburger menu
   - Active link highlighting

2. **Hero Section**
   - Large title with gradient text effect
   - Professional subtitle and description
   - Call-to-action buttons (Hire Me, Contact)
   - Social media icons with hover effects
   - Circular profile image with glow animation

3. **About Section**
   - Professional introduction
   - Skills showcase with animated badges
   - Clean typography and layout

4. **Services Section**
   - Three service cards:
     - UI/UX Design
     - Frontend Development
     - Backend Development
   - Hover effects with scale and glow
   - Icon-based design

5. **Projects Section**
   - Grid layout with 3 columns
   - Project cards with images
   - Hover animations
   - "Review Project" buttons

6. **Contact Section**
   - Contact information display
   - Functional contact form
   - Form validation
   - Success/error notifications

### Animations & Effects
- **Smooth Scrolling**: Seamless navigation between sections
- **Hover Animations**: Interactive elements with scale and glow effects
- **Text Animations**: Typing effect for hero title
- **Scroll Animations**: Fade-in effects on scroll
- **Parallax Effects**: Subtle parallax scrolling
- **Loading Animations**: Staggered fade-in for elements

### Responsive Design
- **Mobile First**: Optimized for all screen sizes
- **Tablet Support**: Responsive grid layouts
- **Touch Friendly**: Mobile-optimized interactions
- **Flexible Typography**: Scalable font sizes

## 🛠️ Technologies Used

### Frontend
- **HTML5**: Semantic markup structure
- **CSS3**: 
  - Flexbox and Grid layouts
  - CSS animations and transitions
  - Custom properties (variables)
  - Media queries for responsiveness
- **JavaScript (ES6+)**:
  - DOM manipulation
  - Event handling
  - Form validation
  - Intersection Observer API
  - Smooth scrolling

### External Libraries
- **Font Awesome**: Social media and UI icons
- **Google Fonts**: Poppins typography

## 📁 File Structure

```
portfolio-website/
├── index.html          # Main HTML file
├── styles.css          # Complete CSS styling
├── script.js           # JavaScript functionality
└── README.md           # Project documentation
```

## 🎨 Color Scheme

```css
:root {
    --primary-color: #ff6b6b;      /* Orange/Pink primary */
    --secondary-color: #4ecdc4;    /* Teal accent */
    --accent-color: #45b7d1;       /* Blue accent */
    --dark-bg: #0a0a0a;            /* Main background */
    --dark-secondary: #1a1a1a;     /* Secondary background */
    --dark-tertiary: #2a2a2a;      /* Tertiary background */
    --text-primary: #ffffff;        /* Main text */
    --text-secondary: #b0b0b0;     /* Secondary text */
    --glow-color: #ff6b6b;         /* Glow effect color */
    --border-color: #333333;       /* Border color */
}
```

## 🔧 Customization

### Personal Information
1. **Name**: Replace `[Your Name]` in the hero section
2. **Profile Image**: Update the image source in the hero section
3. **Contact Info**: Update email, phone, and location in contact section
4. **Social Links**: Update href attributes for social media icons

### Projects
1. **Project Images**: Replace placeholder images with actual project screenshots
2. **Project Details**: Update titles, descriptions, and links
3. **Add/Remove Projects**: Modify the projects grid as needed

### Styling
1. **Colors**: Modify CSS variables in the `:root` selector
2. **Fonts**: Change Google Fonts import and font-family
3. **Animations**: Adjust timing functions and durations
4. **Layout**: Modify grid and flexbox properties

## 📱 Responsive Breakpoints

```css
/* Mobile */
@media (max-width: 768px) { ... }

/* Small Mobile */
@media (max-width: 480px) { ... }
```

## 🚀 Getting Started

1. **Download** the files to your local machine
2. **Open** `index.html` in your web browser
3. **Customize** the content as needed
4. **Deploy** to your hosting service

## 🌐 Deployment

### Static Hosting Options
- **Netlify**: Drag and drop deployment
- **Vercel**: Git-based deployment
- **GitHub Pages**: Free hosting for repositories
- **Firebase Hosting**: Google's hosting solution

### Deployment Steps
1. Upload files to your hosting provider
2. Ensure all file paths are correct
3. Test all links and functionality
4. Update domain settings if needed

## 🔍 Browser Support

- **Chrome**: Full support
- **Firefox**: Full support
- **Safari**: Full support
- **Edge**: Full support
- **Mobile Browsers**: iOS Safari, Chrome Mobile

## ⚡ Performance Features

- **Optimized Images**: Lazy loading for project images
- **Minified Code**: Clean, efficient CSS and JavaScript
- **Debounced Events**: Optimized scroll and resize handlers
- **CSS Animations**: Hardware-accelerated animations
- **Semantic HTML**: SEO-friendly markup

## 🎯 Key Features Explained

### Glow Effects
The website features neon glow effects using CSS box-shadow:
```css
box-shadow: 0 0 50px rgba(255, 107, 107, 0.5),
            0 0 100px rgba(255, 107, 107, 0.3);
```

### Smooth Scrolling
JavaScript implementation for smooth section navigation:
```javascript
window.scrollTo({
    top: offsetTop,
    behavior: 'smooth'
});
```

### Form Validation
Client-side validation with visual feedback:
- Email format validation
- Required field checking
- Success/error notifications

### Mobile Menu
Responsive hamburger menu with smooth transitions:
- CSS transforms for menu animation
- JavaScript event handling
- Touch-friendly interface

## 🔄 Future Enhancements

- **Blog Section**: Add a blog or articles section
- **Testimonials**: Client testimonials carousel
- **Dark/Light Mode**: Toggle between themes
- **Loading States**: Skeleton loaders for better UX
- **Micro-interactions**: Additional hover and click effects
- **SEO Optimization**: Meta tags and structured data

## 📞 Support

For questions or support regarding this template, please refer to the code comments or reach out through the contact form in the template.

---

**Note**: This is a frontend-only template. For the contact form to send emails, you'll need to integrate with a backend service or use a service like Formspree, Netlify Forms, or EmailJS.
