# Keshav Laboratory Website

A modern, responsive website for Keshav Laboratory - providing reliable diagnostic reports for everyday health needs.

## Features

- **Modern Design**: Clean healthcare aesthetic with soft blue and teal accents
- **Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Interactive**: Smooth scrolling, animations, and hover effects
- **Professional**: Trustworthy design for medical services
- **Fast Loading**: Optimized for performance

## Technologies Used

- HTML5
- CSS3 (with modern features like Grid, Flexbox, CSS Variables)
- Vanilla JavaScript
- Font Awesome Icons
- Google Fonts (Inter)
- Google Maps Embed

## Project Structure

```
keshav-laboratory/
├── index.html          # Main HTML file
├── styles.css          # CSS styles
├── script.js           # JavaScript functionality
├── netlify.toml        # Netlify configuration
├── .gitignore          # Git ignore file
└── README.md           # This file
```

## Local Development

1. Clone or download the project
2. Open `index.html` in your browser, or
3. Use a local server:
   ```bash
   python3 -m http.server 8000
   # Then visit http://localhost:8000
   ```

## Deployment Instructions

### Option 1: Netlify Drag & Drop (Easiest)

1. **Visit Netlify**: Go to [netlify.com](https://netlify.com)
2. **Sign Up/Login**: Create account or login
3. **Deploy**: Scroll down to "Deploy manually" section
4. **Drag & Drop**: Drag your entire project folder to the deploy area
5. **Done**: Your site will be live with a random URL like `https://amazing-name-123456.netlify.app`

### Option 2: Netlify Git Integration

1. **Create Git Repository**:
   ```bash
   cd /Users/dhruvsat/Desktop/Personal/keshav-laboratory
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. **Push to GitHub**:
   - Create new repository on GitHub
   - Follow GitHub's instructions to push your code

3. **Connect to Netlify**:
   - Go to [netlify.com](https://netlify.com)
   - Click "New site from Git"
   - Connect your GitHub account
   - Select your repository
   - Deploy settings:
     - Build command: (leave empty)
     - Publish directory: `.` (root)
   - Click "Deploy site"

### Option 3: Netlify CLI

1. **Install Netlify CLI**:
   ```bash
   npm install -g netlify-cli
   ```

2. **Login to Netlify**:
   ```bash
   netlify login
   ```

3. **Deploy**:
   ```bash
   cd /Users/dhruvsat/Desktop/Personal/keshav-laboratory
   netlify deploy --prod --dir .
   ```

## Custom Domain (Optional)

After deployment, you can:
1. Go to your Netlify dashboard
2. Click on your site
3. Go to "Domain settings"
4. Add custom domain (requires domain purchase)

## Free Alternatives to Netlify

- **Vercel**: Similar to Netlify, great for static sites
- **GitHub Pages**: Free hosting for GitHub repositories
- **Firebase Hosting**: Google's hosting platform
- **Surge.sh**: Simple static site hosting

## Contact Information

**Keshav Laboratory**
- Address: 363, Nilkanth Society, near bhagarith-2, but bhavani road, L.H road, Surat
- Phone: +91 99096 98995
- Email: keshavlaboratorylhroad@gmail.com
- WhatsApp: [Chat with us](https://wa.me/919909698995)

**Lab Technician**: Prakarsh R. Zinzala, B.sc (Micro) PGDMLT

## License

© 2026 Keshav Laboratory. All rights reserved.
