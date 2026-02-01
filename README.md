# Healing Frequency Generator

A beautiful web application that generates therapeutic sound frequencies for wellness and meditation.

## Files Included

- `index.html` - Main HTML file with all dependencies
- `healing_frequency_generator.jsx` - React component with the app logic
- `README.md` - This file

## How to Deploy to GitHub Pages

### Option 1: Simple Upload (Recommended)

1. Create a new repository on GitHub
2. Go to your repository settings
3. Navigate to "Pages" in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Select your main branch and `/ (root)` folder
6. Click Save
7. Upload these files to your repository:
   - `index.html`
   - `healing_frequency_generator.jsx`
   - `README.md` (optional)

### Option 2: Using Git Commands

```bash
# Initialize git in your project folder
git init

# Add all files
git add .

# Commit the files
git commit -m "Initial commit: Healing Frequency Generator"

# Add your GitHub repository as remote
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Then enable GitHub Pages in your repository settings.

## Local Testing

To test locally, simply open `index.html` in your web browser. All dependencies are loaded from CDNs, so no build process is needed!

## Features

- 10 different healing frequencies (174 Hz - 963 Hz)
- Real-time audio generation using Web Audio API
- Volume control and mute functionality
- Beautiful gradient UI with Tailwind CSS
- Responsive design for mobile and desktop

## Technologies Used

- React 18
- Tailwind CSS
- Web Audio API
- Lucide Icons (inline SVG)

## Browser Compatibility

Works in all modern browsers that support the Web Audio API:
- Chrome/Edge
- Firefox
- Safari
- Opera

## Notes

- Use headphones for the best experience
- Start with low volume and adjust as needed
- Audio requires user interaction to start (click the play button)
