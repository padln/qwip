# Qwip Website

## GitHub Pages Setup

This website is designed to be hosted on GitHub Pages with a custom domain (qwip.io).

### Setup Instructions

1. **Create GitHub Repository**
   ```bash
   # Create new repo called 'qwip-website' or 'qwip.io'
   git init
   git add .
   git commit -m "Initial website commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/qwip-website.git
   git push -u origin main
   ```

2. **Configure GitHub Pages**
   - Go to repository Settings → Pages
   - Source: "Deploy from a branch"
   - Branch: "main" (root directory)
   - Custom domain: "qwip.io"

3. **Configure Domain (GoDaddy)**
   - In GoDaddy DNS management, add these records:
   ```
   Type: CNAME
   Name: www
   Value: yourusername.github.io
   
   Type: A  
   Name: @
   Value: 185.199.108.153
   Value: 185.199.109.153
   Value: 185.199.110.153
   Value: 185.199.111.153
   ```

4. **Enable HTTPS**
   - GitHub Pages will automatically provision SSL certificate
   - Check "Enforce HTTPS" in repository settings

### Website Features

- **Modern Design**: Framer-inspired aesthetic with smooth animations
- **Responsive**: Mobile-first design that works on all devices
- **Performance**: Optimized for fast loading and smooth interactions
- **SEO Ready**: Meta tags, Open Graph, and Twitter Cards configured
- **Accessibility**: WCAG 2.1 compliant with proper focus states

### File Structure

```
website/
├── index.html          # Main landing page
├── style.css           # Framer-inspired styling
├── script.js           # Interactive functionality
├── CNAME              # Custom domain configuration
└── README.md          # This file
```

### Customization

- **Colors**: Update CSS custom properties in style.css
- **Content**: Modify index.html sections
- **Analytics**: Add tracking code to script.js
- **Images**: Add images to root directory or use external CDN

### Performance Notes

- Uses system fonts (Inter) for fast loading
- Minimal JavaScript for better performance
- Optimized animations with `prefers-reduced-motion` support
- Lazy loading and efficient asset management