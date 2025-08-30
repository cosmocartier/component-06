# Capsules Animated Sticky Cards

A modern web showcase featuring interactive scroll-based animations for architectural design concepts. This application demonstrates advanced GSAP animations, smooth scrolling, and responsive design techniques.

## 🎯 Overview

This project showcases four architectural design concepts through an engaging scroll-based interface:
- **Curved Horizon**: Futuristic residence with bold geometry
- **Glass Haven**: Transparent pavilion design
- **Moss Cube**: Minimalist cube with living moss dome
- **Floating Shelter**: Ethereal structure on grassy islet

## ✨ Features

### Animation Features
- **Sticky Card Layout**: Cards pin to viewport during scroll
- **Marquee Animation**: Horizontal scrolling text on the first card
- **Dynamic Image Transformations**: Real-time scaling and border-radius changes
- **Character-by-Character Text Animations**: Staggered text reveals
- **Smooth Scrolling**: Enhanced scroll experience with Lenis
- **Responsive Design**: Optimized for desktop and mobile devices

### Technical Features
- Modern ES6+ JavaScript with modules
- GSAP (GreenSock) for advanced animations
- Lenis for smooth scrolling
- Vite for fast development and building
- Responsive CSS with modern layout techniques

## 🛠️ Tech Stack

- **Frontend**: Vanilla JavaScript (ES6+)
- **Animation**: GSAP (GreenSock Animation Platform)
- **Smooth Scrolling**: Lenis
- **Build Tool**: Vite
- **Styling**: CSS3 with modern features
- **Fonts**: Inter (Google Fonts)

## 📦 Dependencies

### Core Dependencies
- **gsap**: ^3.13.0 - Advanced animation library
- **lenis**: ^1.3.3 - Smooth scrolling library
- **vite**: ^6.3.5 - Modern build tool and dev server

### GSAP Plugins Used
- **ScrollTrigger**: For scroll-based animations
- **SplitText**: For character-by-character text animations

## 🚀 Getting Started

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd component-06
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` (or the URL shown in your terminal)

### Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally

## 📁 Project Structure

```
component-06/
├── index.html              # Main HTML file
├── styles.css              # Main stylesheet
├── script.js               # Main JavaScript file
├── marquee.js              # Marquee animation module
├── package.json            # Dependencies and scripts
├── vite.config.js          # Vite configuration
└── public/                 # Static assets
    ├── card-img-1.jpg      # Curved Horizon image
    ├── card-img-2.jpg      # Glass Haven image
    ├── card-img-3.jpg      # Moss Cube image
    └── card-img-4.jpg      # Floating Shelter image
```

## 🎨 Animation Breakdown

### Scroll-Based Animations
1. **Card Pinning**: Each card sticks to the viewport during scroll
2. **Image Transformations**: 
   - Scale changes from 0.5 to 1.0
   - Border-radius changes from 400px to 25px
   - Inner image scale adjusts accordingly
3. **Text Animations**: Characters slide in from right with staggered timing
4. **Content Fading**: Smooth opacity transitions for descriptions

### Marquee Animation
- Horizontal scrolling text on the first card
- Infinite loop with smooth transitions
- Configurable speed and spacing

## 🌐 Deployment

### Static Hosting (Recommended)

This application can be deployed to any static hosting service:

#### Netlify
1. Build the project: `npm run build`
2. Deploy the `dist` folder to Netlify
3. Configure build settings if needed

#### Vercel
1. Connect your repository to Vercel
2. Set build command: `npm run build`
3. Set output directory: `dist`
4. Deploy automatically

#### GitHub Pages
1. Build the project: `npm run build`
2. Push the `dist` folder to a `gh-pages` branch
3. Enable GitHub Pages in repository settings

### Server Deployment

#### Using Node.js Server
1. Install a static file server:
   ```bash
   npm install -g serve
   ```

2. Build the project:
   ```bash
   npm run build
   ```

3. Serve the built files:
   ```bash
   serve -s dist -l 3000
   ```

#### Using Nginx
1. Build the project: `npm run build`
2. Copy `dist` contents to your web server directory
3. Configure Nginx to serve static files:

```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /path/to/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

#### Using Apache
1. Build the project: `npm run build`
2. Copy `dist` contents to your web server directory
3. Create `.htaccess` file in the root:

```apache
RewriteEngine On
RewriteBase /
RewriteRule ^index\.html$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.html [L]

# Cache static assets
<IfModule mod_expires.c>
    ExpiresActive on
    ExpiresByType text/css "access plus 1 year"
    ExpiresByType application/javascript "access plus 1 year"
    ExpiresByType image/png "access plus 1 year"
    ExpiresByType image/jpg "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 year"
</IfModule>
```

## 🔧 Configuration

### Vite Configuration
The `vite.config.js` file is configured to:
- Include various image formats in the build
- Copy public directory contents
- Optimize asset file names

### Customization
- **Colors**: Modify CSS variables in `styles.css`
- **Animations**: Adjust timing and easing in `script.js`
- **Content**: Update text and images in `index.html`
- **Marquee**: Configure speed and content in `marquee.js`

## 📱 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 🐛 Troubleshooting

### Common Issues

1. **Animations not working**
   - Ensure GSAP plugins are properly registered
   - Check browser console for errors

2. **Images not loading**
   - Verify image paths in `public` folder
   - Check file permissions on server

3. **Scroll not smooth**
   - Ensure Lenis is properly initialized
   - Check for conflicting scroll libraries

4. **Build errors**
   - Clear `node_modules` and reinstall dependencies
   - Update Node.js to latest LTS version

## 📄 License

This project is licensed under the ISC License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Check the troubleshooting section above
- Review browser console for errors
- Ensure all dependencies are properly installed

---

**Note**: This application is designed for modern browsers and requires JavaScript to be enabled for full functionality.
