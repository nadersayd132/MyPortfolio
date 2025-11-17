# Backend Developer Portfolio

A professional personal portfolio website for backend developers, built with HTML, CSS, and JavaScript.

## Features

- 🎨 Modern and responsive design
- ⚡ Smooth animations and transitions
- 📱 Mobile-friendly navigation
- 🎯 Interactive skill bars and statistics
- 📧 Contact form
- 🚀 Optimized for performance

## Deployment on Vercel

### Option 1: Deploy via Vercel CLI (Recommended)

1. **Install Vercel CLI** (if not already installed):
   ```bash
   npm i -g vercel
   ```

2. **Login to Vercel**:
   ```bash
   vercel login
   ```

3. **Deploy**:
   ```bash
   vercel
   ```

4. **For production deployment**:
   ```bash
   vercel --prod
   ```

### Option 2: Deploy via GitHub

1. **Push your code to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin <your-github-repo-url>
   git push -u origin main
   ```

2. **Connect to Vercel**:
   - Go to [vercel.com](https://vercel.com)
   - Click "Add New Project"
   - Import your GitHub repository
   - Vercel will auto-detect the settings
   - Click "Deploy"

### Option 3: Deploy via Vercel Dashboard

1. Go to [vercel.com](https://vercel.com)
2. Click "Add New Project"
3. Drag and drop your project folder
4. Vercel will automatically deploy it

## Project Structure

```
.
├── index.html      # Main HTML file
├── styles.css      # Stylesheet
├── script.js       # JavaScript functionality
├── vercel.json     # Vercel configuration
└── README.md       # This file
```

## Customization

1. **Update Personal Information**:
   - Edit `index.html` to change name, title, and description
   - Update social media links
   - Modify contact information

2. **Customize Colors**:
   - Edit CSS variables in `styles.css`:
     ```css
     :root {
       --primary-color: #6366f1;
       --secondary-color: #8b5cf6;
       /* ... */
     }
     ```

3. **Add Your Projects**:
   - Update project cards in the Projects section
   - Add your actual project links

4. **Update Skills**:
   - Modify skill items and progress percentages
   - Add or remove skill categories

## Performance

The site is optimized for:
- Fast loading times
- SEO-friendly structure
- Mobile-first responsive design
- Browser caching (configured in vercel.json)

## License

This project is open source and available for personal use.

