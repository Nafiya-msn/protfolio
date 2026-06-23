# NAFI DEV - Premium Portfolio Website

![Portfolio Preview](https://img.shields.io/badge/Portfolio-Premium-38BDF8)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

A premium, production-ready Full Stack Developer Portfolio website built with modern web technologies. Features a stunning dark theme with glassmorphism design, smooth animations, and fully responsive layout.

## 🚀 Features

### Design & UI/UX
- **Premium Dark Theme** - Elegant color palette with modern gradients
- **Glassmorphism Cards** - Beautiful frosted glass effect throughout
- **Smooth Animations** - Scroll reveal, typing effect, and hover animations
- **Fully Responsive** - Optimized for mobile, tablet, and desktop
- **Modern Typography** - Inter font family for clean, professional look

### Sections
1. **Sticky Navbar** - With smooth scroll and active link highlighting
2. **Hero Section** - Animated typing effect, stats counter, code window
3. **About Section** - Personal info grid with contact details
4. **Skills Section** - Animated progress bars for 12+ technologies
5. **Projects Section** - Filterable project cards with overlay effects
6. **Journey Timeline** - Visual timeline of development journey
7. **Education Section** - Academic background cards
8. **Achievements Section** - Animated counters with statistics
9. **Resume Section** - Download card for CV
10. **Contact Section** - Modern form with contact details
11. **Footer** - Social links and quick navigation

### Advanced Features
- ✅ Loading screen with animation
- ✅ Typing animation effect
- ✅ Scroll reveal animations
- ✅ Animated counters (Intersection Observer)
- ✅ Skill progress bars animation
- ✅ Project filtering system
- ✅ Smooth scrolling navigation
- ✅ Back-to-top button
- ✅ Mobile hamburger menu
- ✅ Active navigation highlighting
- ✅ Contact form with validation
- ✅ Notification system
- ✅ Parallax effects
- ✅ Keyboard navigation support
- ✅ Accessibility features (ARIA labels, reduced motion)
- ✅ SEO-friendly structure
- ✅ Performance optimized (throttle/debounce)

## 📁 Project Structure

```
Nafi-Dev-Portfolio/
│
├── index.html          # Main HTML file with all sections
├── css/
│   └── style.css       # Premium styling with glassmorphism
├── js/
│   └── script.js       # Interactive functionality
├── images/             # Image assets (add your images here)
├── assets/
│   └── resume.pdf      # Your resume/CV file
└── README.md           # This file
```

## 🛠️ Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with custom properties
- **Bootstrap 5.3.2** - Responsive grid and components
- **Bootstrap Icons 1.11.1** - Icon library
- **Vanilla JavaScript** - No frameworks, pure JS
- **Google Fonts** - Inter & Fira Code

## 🎨 Color Palette

```css
Background:     #0F172A (Dark Blue)
Card:          #1E293B (Lighter Dark Blue)
Primary:       #38BDF8 (Sky Blue)
Accent:        #8B5CF6 (Purple)
Text:          #FFFFFF (White)
```

## 📦 Installation & Setup

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A code editor (VS Code recommended)
- Git (for version control)

### Local Setup

1. **Clone or Download the Repository**
   ```bash
   git clone https://github.com/Nafiya-msn/Nafi-Dev-Portfolio.git
   cd Nafi-Dev-Portfolio
   ```

2. **Add Your Resume**
   - Place your resume PDF in the `assets/` folder
   - Name it `resume.pdf` (or update the link in HTML)

3. **Add Your Images** (Optional)
   - Add project screenshots to the `images/` folder
   - Update image paths in the HTML if needed

4. **Customize Content**
   - Update personal information in `index.html`
   - Modify project details and links
   - Update social media links
   - Customize colors in `css/style.css` (CSS variables)

5. **Open in Browser**
   ```bash
   # Simply open index.html in your browser
   # Or use a local server (recommended)
   
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (if you have http-server installed)
   npx http-server
   
   # Using VS Code Live Server extension
   # Right-click index.html → "Open with Live Server"
   ```

6. **View the Website**
   - Open `http://localhost:8000` in your browser
   - The portfolio should load with all animations and features

## 🚀 Deployment

### Deploy to GitHub Pages

1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Initial portfolio commit"
   git push origin main
   ```

2. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click **Settings** → **Pages**
   - Under **Source**, select your branch (main/master)
   - Select `/root` folder
   - Click **Save**
   - Your site will be live at: `https://nafiya-msn.github.io/Nafi-Dev-Portfolio/`

3. **Custom Domain** (Optional)
   - In Settings → Pages, add your custom domain
   - Update DNS settings with your domain provider

### Deploy to Netlify

1. **Drag & Drop Method**
   - Go to [app.netlify.com](https://app.netlify.com)
   - Sign up/Login
   - Drag your project folder onto the deploy area
   - Your site is live instantly!

2. **Git Integration Method**
   ```bash
   # Install Netlify CLI
   npm install -g netlify-cli
   
   # Deploy
   netlify deploy
   netlify deploy --prod
   ```

3. **Configuration** (Optional)
   - Create `netlify.toml` in root:
   ```toml
   [build]
     publish = "."
     command = "echo 'No build command needed'"
   
   [[redirects]]
     from = "/*"
     to = "/index.html"
     status = 200
   ```

### Deploy to Vercel

1. **Using Vercel CLI**
   ```bash
   # Install Vercel CLI
   npm install -g vercel
   
   # Deploy
   vercel
   vercel --prod
   ```

2. **Using Git Integration**
   - Go to [vercel.com](https://vercel.com)
   - Sign up/Login with GitHub
   - Click **New Project**
   - Import your repository
   - Click **Deploy**
   - Your site is live!

3. **Configuration** (Optional)
   - Create `vercel.json` in root:
   ```json
   {
     "rewrites": [
       { "source": "/(.*)", "destination": "/index.html" }
     ]
   }
   ```

## 🎯 Customization Guide

### Update Personal Information

1. **Hero Section**
   - Edit name, title, and description in `index.html` (lines ~100-150)
   - Update typing animation texts in `js/script.js` (line ~30)

2. **About Section**
   - Update bio and personal details (lines ~200-280)
   - Modify contact information

3. **Skills Section**
   - Add/remove skills in the Skills section (lines ~300-450)
   - Update progress bar values in HTML and CSS

4. **Projects Section**
   - Replace placeholder projects with your own (lines ~500-700)
   - Update project images, descriptions, and links
   - Modify tech tags

5. **Contact Information**
   - Update email, phone, location, and social links
   - Configure contact form (currently shows success message)

### Change Colors

Edit CSS variables in `css/style.css` (lines ~10-30):
```css
:root {
    --bg-primary: #0F172A;      /* Main background */
    --bg-secondary: #1E293B;    /* Card background */
    --primary: #38BDF8;         /* Primary color */
    --accent: #8B5CF6;          /* Accent color */
    --text-primary: #FFFFFF;    /* Main text */
    --text-secondary: #CBD5E1;  /* Secondary text */
}
```

### Add Real Project Images

1. Add images to `images/` folder
2. Update project cards in HTML:
```html
<div class="project-image">
    <img src="images/project1.jpg" alt="Project Name" class="img-fluid">
    <!-- Remove placeholder div -->
</div>
```

## 📱 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ⚠️ IE 11 (not supported - uses modern CSS/JS)

## ⚡ Performance

- **Lazy Loading** - Images load on demand
- **Optimized Animations** - Uses `requestAnimationFrame`
- **Throttled Scroll Events** - Better performance
- **Minimal Dependencies** - Only Bootstrap CDN
- **CSS Variables** - Easy theming and maintenance
- **Responsive Images** - Optimized for all screen sizes

## 🔧 Troubleshooting

### Loading Screen Stuck
- Check browser console for errors
- Ensure all CDN links are accessible
- Clear browser cache and reload

### Animations Not Working
- Verify JavaScript is enabled
- Check if Bootstrap JS is loaded
- Ensure all CSS classes are correct

### Mobile Menu Not Working
- Bootstrap JS must be loaded
- Check for JavaScript errors in console
- Verify data attributes are correct

### Contact Form Not Sending
- Currently shows success message (demo)
- Integrate with EmailJS, Formspree, or backend API
- Update `initContactForm()` function in script.js

## 📝 TODO / Future Enhancements

- [ ] Add actual project screenshots
- [ ] Integrate real contact form (EmailJS/Formspree)
- [ ] Add blog section
- [ ] Implement dark/light theme toggle
- [ ] Add multi-language support
- [ ] Integrate with CMS for dynamic content
- [ ] Add testimonials section
- [ ] Create project detail pages
- [ ] Add analytics (Google Analytics)
- [ ] Implement service worker for PWA

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available for personal and commercial use.

## 👨‍💻 Author

**Nafiya**
- 🌐 Portfolio: [Your Portfolio URL]
- 📧 Email: nafianas98@gmail.com
- 📱 Phone: +91 7994262191
- 💼 LinkedIn: [https://www.linkedin.com/in/nafiya-nafi-8144b1383](https://www.linkedin.com/in/nafiya-nafi-8144b1383)
- 🐙 GitHub: [https://github.com/Nafiya-msn](https://github.com/Nafiya-msn)

## 🙏 Acknowledgments

- [Bootstrap 5](https://getbootstrap.com/) - CSS Framework
- [Bootstrap Icons](https://icons.getbootstrap.com/) - Icon Library
- [Google Fonts](https://fonts.google.com/) - Typography
- Inspiration from modern portfolio designs

## 📞 Support

For support, email nafianas98@gmail.com or connect on LinkedIn.

---

**Built with ❤️ and lots of ☕**

⭐ Star this repo if you found it helpful!