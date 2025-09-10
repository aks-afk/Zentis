# HomoDynamics Website

A beautiful, minimalist website for HomoDynamics - a framework for understanding human potential that integrates neuroscience, Zen philosophy, and quantum principles.

## 🏮 Design Philosophy

The website embodies Japanese aesthetics with:
- **Washi paper texture** background
- **Charcoal text** on clean backgrounds
- **Brush stroke effects** for headings
- **Minimalist layout** with intentional spacing
- **Japanese fonts** (Noto Serif JP) combined with elegant serif fonts
- **Subtle animations** and transitions

## 📁 Project Structure

```
homodynamics/
├── index.html              # Main landing page
├── three-domains.html      # The Model page
├── far-framework.html      # FAR Framework page
├── foundations.html        # Scientific foundations
├── _config.yml            # GitHub Pages config
├── wrangler.toml          # Cloudflare Pages config
├── .gitignore             # Git ignore rules
└── README.md              # This file
```

## 🚀 Deployment Options

### Option 1: GitHub Pages (Recommended)

#### Step 1: Create GitHub Repository
1. Go to [GitHub.com](https://github.com) and create a new repository
2. Name it `homodynamics` or `yourname-homodynamics`
3. Initialize with a README (we'll replace it)

#### Step 2: Upload Files
```bash
# Clone your repository
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name

# Copy all files from this project to your repository
cp -r /path/to/stitch_washi_homodynamics/* .

# Edit _config.yml to match your repository
# Change 'yourusername' and 'repository-name' to your actual values
nano _config.yml
```

#### Step 3: Configure GitHub Pages
1. Go to your repository settings
2. Scroll down to "Pages" section
3. Under "Source", select "Deploy from a branch"
4. Select "main" branch and "/ (root)" folder
5. Click "Save"

#### Step 4: Deploy
```bash
# Add, commit, and push your files
git add .
git commit -m "Initial deployment of HomoDynamics website"
git push origin main
```

Your site will be available at: `https://yourusername.github.io/repository-name`

### Option 2: Cloudflare Pages

#### Step 1: Connect Repository
1. Go to [Cloudflare Pages](https://pages.cloudflare.com)
2. Click "Create a project"
3. Connect your GitHub account
4. Select your repository

#### Step 2: Configure Build Settings
- **Build command**: Leave empty (static site)
- **Build output directory**: `./` (root directory)
- **Root directory**: Leave empty

#### Step 3: Deploy
Cloudflare will automatically deploy your site. You'll get a URL like:
`https://your-project-name.pages.dev`

#### Step 4: Custom Domain (Optional)
1. Go to your Cloudflare dashboard
2. Navigate to Pages → your project
3. Go to "Custom domains"
4. Add your domain and follow the DNS instructions

## 🎨 Customization

### Colors
The design uses a carefully selected color palette:
- **Background**: `#FDFBF8` (warm off-white)
- **Text**: `#333` (charcoal)
- **Accent**: `#c10e26` (deep red for brush strokes)
- **Links**: `#1a1a1a` with hover effects

### Fonts
- **Primary**: Cormorant Garamond (elegant serif)
- **Headings**: Noto Serif JP (Japanese characters)
- **Icons**: Material Symbols Outlined

### Animations
- **Fade-in effects** on page load
- **Brush stroke animations** for headings
- **Hover transitions** for interactive elements
- **Enso circle drawing** animation

## 📱 Features

### Responsive Design
- Mobile-first approach
- Tablet and desktop optimized
- Clean typography scaling
- Touch-friendly navigation

### Accessibility
- Semantic HTML structure
- Alt text for images
- Keyboard navigation support
- High contrast ratios

### Performance
- Minimal external dependencies
- Optimized fonts loading
- Efficient CSS with Tailwind
- Fast loading times

## 🔧 Local Development

### Option 1: Simple HTTP Server
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js
npx http-server

# PHP
php -S localhost:8000
```

Visit `http://localhost:8000` to view your site.

### Option 2: Live Server (VS Code)
If using VS Code, install the "Live Server" extension and click "Go Live" in the bottom right.

## 📝 Content Management

### Updating Text
1. Open the HTML file you want to edit
2. Find the content section
3. Update the text between the tags
4. Save and commit changes

### Adding New Pages
1. Create a new HTML file
2. Copy the header and footer from an existing page
3. Add your content in the main section
4. Update navigation links if needed

### Images
- Place images in an `assets/` or `images/` folder
- Use responsive image tags with `srcset`
- Optimize images for web (under 100KB each)

## 🌐 SEO Optimization

The site includes:
- Meta descriptions for each page
- Open Graph tags for social sharing
- Structured data markup
- Clean URL structure
- Fast loading times

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test locally
5. Submit a pull request

## 📄 License

This project is available under the MIT License. Feel free to use it for your own projects.

## 🆘 Support

If you encounter issues:
1. Check the browser console for errors
2. Ensure all files are uploaded correctly
3. Verify your repository settings
4. Check Cloudflare/GitHub Pages status

## 🎯 Future Enhancements

- [ ] Add blog/newsletter section
- [ ] Implement contact form functionality
- [ ] Add search functionality
- [ ] Create mobile app companion
- [ ] Add internationalization (i18n)

---

**Built with intention for HomoDynamics - a framework for human flourishing.** 🏮
