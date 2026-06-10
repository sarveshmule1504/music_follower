# 🎵 Music Follower - Kalank Project

[![HTML5](https://img.shields.io/badge/HTML5-E34C26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Web Audio API](https://img.shields.io/badge/Web%20Audio%20API-FF6B6B?style=flat-square&logo=sound&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [The Kalank Connection](#the-kalank-connection)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Deployment](#deployment)
- [Usage Guide](#usage-guide)
- [Audio Features](#audio-features)
- [Customization](#customization)
- [Contributing](#contributing)
- [License](#license)
- [Support](#support)

---

## Overview

**Music Follower** is an immersive web-based music player and playlist manager dedicated to celebrating the beautiful soundscapes of Bollywood, with a special spotlight on the iconic **Kalank** soundtrack. This project bridges the gap between cutting-edge web technologies and a profound passion for music, creating an elegant digital experience for music enthusiasts.

### Project Mission

To provide music lovers with a modern, feature-rich platform to discover, organize, and enjoy curated Bollywood tracks—particularly the soulful compositions from the Kalank universe.

### Target Audience

- 🎵 Bollywood music enthusiasts
- 🎧 Fans of Arijit Singh and Indian pop artists
- 💻 Web developers interested in audio web applications
- 🎬 Kalank movie fans and soundtrack collectors

---

## Key Features

| Feature | Description | Status |
|---------|-------------|--------|
| 🎶 **Audio Playback** | Seamless playback of high-quality audio tracks with professional controls | ✅ Complete |
| 📱 **Responsive UI** | Beautiful, intuitive interface optimized for desktop, tablet, and mobile devices | ✅ Complete |
| 🎨 **Thematic Design** | Visual aesthetic inspired by the grandeur and elegance of the Kalank universe | ✅ Complete |
| 📋 **Playlist Management** | Create, organize, and manage custom playlists with ease | ✅ Complete |
| ⏯️ **Playback Controls** | Full control with play, pause, skip, shuffle, and repeat functions | ✅ Complete |
| 🔊 **Volume & Seek** | Precise volume control and timeline seeking for perfect playback | ✅ Complete |
| 🖼️ **Album Art Display** | Dynamic album artwork and track metadata presentation | ✅ Complete |
| ⏱️ **Time Display** | Current time and total duration tracking with progress visualization | ✅ Complete |
| 🎤 **Artist Information** | Curated artist profiles and track metadata | 🔄 In Progress |
| 📊 **Music Analytics** | Track listening history and favorite tracks | 🚀 Planned |
| 🔐 **Local Storage** | Save playlists and preferences locally | 🚀 Planned |
| 🌙 **Dark/Light Themes** | Customizable color schemes and visual modes | 🚀 Planned |

---

## The Kalank Connection

### About the Soundtrack

**Kalank** (2019) is a period drama film featuring one of Bollywood's most celebrated soundtracks. The music, composed by Pritam, showcases versatile compositions that blend classical Indian music with contemporary arrangements.

### Featured Artists

| Artist | Notable Tracks | Signature Style |
|--------|----------------|-----------------|
| **Arijit Singh** | "Main Tera", "Ghar More Pardesiya" | Soulful, romantic vocals |
| **Shreya Ghoshal** | "Ghar More Pardesiya" | Rich, melodic voice |
| **Varun Dhawan** | "First Class" (singer) | Modern pop style |

### Track Categories

1. **Romantic Ballads** - "Main Tera" (Arijit Singh), intimate emotional pieces
2. **Classical Fusion** - Traditional Indian music meets modern production
3. **Upbeat Numbers** - "First Class", vibrant dance tracks
4. **Instrumental Pieces** - Atmospheric and meditative compositions
5. **Duets** - "Ghar More Pardesiya" and collaborative performances

---

## Tech Stack

### Frontend Technologies

| Technology | Purpose | Details |
|------------|---------|---------|
| **HTML5** | Semantic structure | Modern, accessible markup |
| **CSS3** | Styling & animations | Flexbox, Grid, Keyframe animations |
| **JavaScript (ES6+)** | Interactivity & logic | Vanilla JS, no external frameworks |
| **Web Audio API** | Audio processing | Volume, equalizer, visualization |

### Audio Capabilities

- **Format Support:** MP3, WAV, OGG, M4A
- **Streaming:** Progressive download and playback
- **Processing:** Real-time audio analysis and visualization
- **Metadata:** ID3 tag reading and display

### Optional Enhancements

- **Local Storage API** - Persist user preferences
- **Service Workers** - Offline playback capability
- **Canvas API** - Waveform visualization
- **Fetch API** - Dynamic playlist loading

---

## Project Structure

```
music_follower/
├── 📄 README.md                      # Project documentation (this file)
├── 📄 index.html                     # Main application interface
├── 📄 style.css                      # Styling and theme system
├── 📄 script.js                      # Core application logic
│
├── 📁 Kalank project/                # Primary project directory
│   ├── 📄 index.html                # Player interface
│   ├── 📄 style.css                 # UI styling
│   ├── 📄 script.js                 # Player functionality
│   │
│   └── 📁 assets/                   # Media and resources
│       ├── 🎵 audio/                # Audio track files
│       │   ├── main_tera.mp3
│       │   ├── ghar_more.mp3
│       │   ├── first_class.mp3
│       │   └── [more tracks...]
│       │
│       ├── 🖼️ images/               # Album art and UI images
│       │   ├── kalank_poster.jpg
│       │   ├── artist_arijit.jpg
│       │   ├── album_cover.jpg
│       │   └── [more images...]
│       │
│       ├── 🎨 icons/                # UI icons (SVG/PNG)
│       │   ├── play.svg
│       │   ├── pause.svg
│       │   ├── volume.svg
│       │   └── [more icons...]
│       │
│       └── 📋 playlists/            # Playlist data files (JSON)
│           ├── kalank_essentials.json
│           ├── romantic_collection.json
│           └── [more playlists...]
│
├── 📁 docs/                          # Additional documentation
│   ├── 📖 SETUP.md                  # Setup instructions
│   ├── 🎨 DESIGN_SYSTEM.md          # Design guidelines
│   ├── 📖 AUDIO_GUIDE.md            # Audio handling guide
│   └── 🚀 DEPLOYMENT.md             # Deployment guide
│
└── 📁 .github/
    ├── 📝 CONTRIBUTING.md           # Contribution guidelines
    └── 🚨 ISSUE_TEMPLATE/           # Issue templates
```

### File Descriptions

| File | Purpose | Size | Details |
|------|---------|------|---------|
| `index.html` | Main player interface | ~8KB | Application entry point |
| `style.css` | Styling & animations | ~12KB | Kalank-inspired theme |
| `script.js` | Player logic | ~15KB | Audio control and UI |
| `assets/audio/` | Music tracks | Variable | MP3 format recommended |
| `assets/images/` | Album art & UI images | Variable | JPG/PNG optimized |
| `assets/icons/` | UI icons | ~50KB | SVG format preferred |
| `assets/playlists/` | Playlist data | ~20KB | JSON format |

---

## Getting Started

### Prerequisites

- **Web Browser:** Chrome 90+, Firefox 88+, Safari 14+, Edge 90+ (modern browsers with Web Audio API support)
- **Code Editor:** VS Code, Sublime Text, or similar
- **Git:** For version control (optional but recommended)
- **Live Server:** VS Code extension for development (optional)
- **Audio Files:** MP3 or supported audio format

### Local Installation

#### Step 1: Clone the Repository

```bash
# Using HTTPS
git clone https://github.com/sarveshmule1504/music_follower.git
cd music_follower

# OR using SSH
git clone git@github.com:sarveshmule1504/music_follower.git
cd music_follower

# Navigate to the Kalank project
cd "Kalank project"
```

#### Step 2: Verify File Structure

```bash
# On Windows
dir /s

# On macOS/Linux
ls -la

# Should display: index.html, style.css, script.js, assets/ folder
```

#### Step 3: Run the Application

**Option A: Direct Browser (Quickest)**
```bash
# Simply open the index.html file in your browser
# Windows: Right-click index.html → Open with → Choose browser
# macOS: Double-click index.html
# Linux: Open index.html with your default browser
```

**Option B: Live Server in VS Code (Recommended)**
```bash
1. Install "Live Server" extension in VS Code
   - Open VS Code
   - Go to Extensions (Ctrl+Shift+X)
   - Search for "Live Server" by Ritwick Dey
   - Click Install

2. Start Live Server
   - Right-click on index.html
   - Select "Open with Live Server"
   - Browser opens automatically at http://127.0.0.1:5500

3. Auto-reload on file save
   - Edit any file and save (Ctrl+S)
   - Browser automatically refreshes
```

**Option C: Python Simple Server**
```bash
# Navigate to project directory
cd "Kalank project"

# Python 3
python -m http.server 8000

# Open browser to http://localhost:8000
```

**Option D: Node.js HTTP Server**
```bash
# Install http-server globally (if not already installed)
npm install -g http-server

# Start server in project directory
http-server

# Open browser to http://localhost:8080
```

### Initial Setup Checklist

- [ ] Repository cloned successfully
- [ ] All files present (index.html, style.css, script.js)
- [ ] Assets folder with audio/images
- [ ] Browser opens without errors
- [ ] Audio player displays correctly
- [ ] Play button functions
- [ ] Responsive design visible at different screen sizes

---

## Deployment

### GitHub Pages (Free Hosting)

#### Steps

1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "feat: add music follower Kalank project"
   git push origin main
   ```

2. **Enable GitHub Pages**
   - Go to repository Settings
   - Scroll to "Pages" section (left sidebar)
   - Source: Select "Deploy from a branch"
   - Branch: Select "main"
   - Folder: Select "/ (root)"
   - Click "Save"

3. **Access Your Site**
   - Wait 1-2 minutes for deployment
   - Visit: `https://YOUR_USERNAME.github.io/music_follower/Kalank%20project/`
   - Site is now live!

### Vercel Deployment

#### Steps

1. **Connect Repository**
   - Go to [Vercel.com](https://vercel.com)
   - Click "New Project"
   - Select GitHub repository
   - Click "Import"

2. **Configure**
   - Framework Preset: "Other"
   - Root Directory: "./Kalank project"
   - Build Command: (leave empty)
   - Output Directory: "./"

3. **Deploy**
   - Click "Deploy"
   - Access: `https://YOUR_PROJECT.vercel.app`

### Netlify Deployment

#### Steps

1. **Drag & Drop Deploy**
   - Go to [Netlify.com](https://netlify.com)
   - Drag "Kalank project" folder to deploy zone
   - Site goes live instantly

2. **Or Connect Repository**
   - Click "New site from Git"
   - Select GitHub and authorize
   - Choose repository
   - Set publish directory: "Kalank project"
   - Deploy!

---

## Usage Guide

### Playing Music

#### Basic Controls

```
▶️  Play        - Click play button or press Space
⏸️  Pause       - Click pause button or press Space
⏭️  Skip Next   - Click next button or press Right Arrow
⏮️  Skip Prev   - Click previous button or press Left Arrow
🔀 Shuffle     - Click shuffle button to randomize order
🔁 Repeat      - Cycle through: Off → All → One
```

#### Volume Control

```
🔊 Volume Slider    - Drag to adjust volume (0-100%)
🔊 Mute Button      - Toggle mute on/off
Volume Keyboard:
- ↑ / ↓ Keys       - Increase/decrease volume
- M Key            - Toggle mute
```

#### Timeline Navigation

```
📍 Seek Bar         - Click or drag to seek position
⏱️  Time Display     - Shows current time / total duration
Timeline Keyboard:
- ← / → Keys       - Rewind/forward 5 seconds
- Shift + ← / →    - Rewind/forward 10 seconds
```

### Playlist Management

#### Creating a Playlist

```javascript
// Example playlist structure (JSON)
{
  "name": "Kalank Essentials",
  "description": "Best tracks from Kalank",
  "tracks": [
    {
      "id": 1,
      "title": "Main Tera",
      "artist": "Arijit Singh",
      "duration": "6:42",
      "file": "audio/main_tera.mp3",
      "cover": "images/main_tera_cover.jpg"
    },
    {
      "id": 2,
      "title": "Ghar More Pardesiya",
      "artist": "Shreya Ghoshal",
      "duration": "4:15",
      "file": "audio/ghar_more.mp3",
      "cover": "images/ghar_more_cover.jpg"
    }
  ]
}
```

#### Adding Tracks to Playlist

1. Click "Add to Playlist" button on track
2. Select destination playlist or create new
3. Track added successfully

#### Removing Tracks

1. Right-click on track in playlist
2. Select "Remove from Playlist"
3. Track removed instantly

### Featured Playlists

#### Kalank Essentials
- Main Tera (Arijit Singh)
- Ghar More Pardesiya (Shreya Ghoshal)
- First Class (Varun Dhawan)

#### Romantic Collection
- Main Tera variations
- Classical romantic pieces
- Duet compilations

#### Instrumental Vibes
- Background compositions
- Meditation tracks
- Atmospheric pieces

---

## Audio Features

### Playback Capabilities

```javascript
// Audio Format Support
Supported Formats: MP3, WAV, OGG, M4A, FLAC
Bitrate: 128kbps - 320kbps recommended
Sample Rate: 44.1kHz or 48kHz
Channels: Mono, Stereo, Surround (if supported)
```

### Web Audio API Integration

#### Visualizer

```javascript
// Real-time audio visualization
- Frequency spectrum display
- Waveform animation
- Dynamic color changes
- Responsive to audio content
```

#### Equalizer (Future)

```
Bass         : -12dB to +12dB
Mid          : -12dB to +12dB
Treble       : -12dB to +12dB
Presence     : -12dB to +12dB
Presets      : Normal, Bass Boost, Treble Boost, Flat
```

### Audio Metadata

```javascript
// Track information displayed
{
  "title": "Main Tera",
  "artist": "Arijit Singh",
  "album": "Kalank",
  "year": 2019,
  "duration": "6:42",
  "genre": "Bollywood/Romance",
  "composer": "Pritam",
  "lyrics": "[Optional lyrics display]",
  "cover": "[Album artwork URL]"
}
```

---

## Customization

### Theming

#### Color Scheme

Edit `style.css` to update the Kalank-inspired theme:

```css
/* Color Variables */
:root {
  --primary-color: #8B4513;       /* Deep brown (Kalank theme) */
  --secondary-color: #D4AF37;     /* Gold accents */
  --accent-color: #C41E3A;        /* Deep red */
  --background-color: #1A1A1A;    /* Dark background */
  --text-color: #FFFFFF;          /* Light text */
  --text-secondary: #CCCCCC;      /* Dimmed text */
}
```

#### Custom Fonts

```css
/* Typography */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Lato:wght@300;400;700&display=swap');

body {
  font-family: 'Lato', sans-serif;
}

h1, h2, h3 {
  font-family: 'Playfair Display', serif;
  font-weight: 700;
}
```

### Adding New Tracks

#### Step 1: Prepare Audio File

```bash
# Optimize audio file
# Recommended: MP3 format, 192-320kbps, 44.1kHz
# Use online converter: ffmpeg, Audacity, or online tools
ffmpeg -i input.wav -b:a 256k output.mp3
```

#### Step 2: Add to Assets

```bash
# Copy optimized audio to assets/audio/
cp output.mp3 assets/audio/new_track.mp3

# Copy album art to assets/images/
cp cover.jpg assets/images/new_cover.jpg
```

#### Step 3: Update Playlist JSON

```json
{
  "id": 3,
  "title": "New Track Title",
  "artist": "Artist Name",
  "duration": "X:XX",
  "file": "audio/new_track.mp3",
  "cover": "images/new_cover.jpg",
  "album": "Album Name",
  "year": 2024
}
```

#### Step 4: Add to UI

```html
<!-- In index.html, add to playlist -->
<div class="track-item" data-id="3">
  <img class="track-cover" src="images/new_cover.jpg" alt="Album Art">
  <div class="track-info">
    <h3 class="track-title">New Track Title</h3>
    <p class="track-artist">Artist Name</p>
  </div>
  <button class="play-btn">▶</button>
</div>
```

### Responsive Design Customization

```css
/* Mobile-First Approach */

/* Small Devices (320px - 480px) */
@media (max-width: 480px) {
  .player { width: 100%; }
  .playlist { height: 60vh; }
}

/* Tablets (481px - 768px) */
@media (min-width: 481px) and (max-width: 768px) {
  .player-grid { grid-template-columns: 1fr 2fr; }
}

/* Desktops (1025px+) */
@media (min-width: 1025px) {
  .player-grid { grid-template-columns: 1fr 3fr 1fr; }
}
```

---

## Browser Support

### Supported Browsers

| Browser | Version | Support | Notes |
|---------|---------|---------|-------|
| Chrome | 90+ | ✅ Full | Optimal support |
| Firefox | 88+ | ✅ Full | Excellent support |
| Safari | 14+ | ✅ Full | Full compatibility |
| Edge | 90+ | ✅ Full | Chromium-based |
| Opera | 76+ | ✅ Full | Full support |
| Mobile Chrome | Latest | ✅ Full | Mobile optimized |
| Mobile Safari | iOS 12+ | ✅ Full | Full support |

### Feature Compatibility

| Feature | Chrome | Firefox | Safari | Edge |
|---------|--------|---------|--------|------|
| Web Audio API | ✅ | ✅ | ✅ | ✅ |
| HTML5 Audio | ✅ | ✅ | ✅ | ✅ |
| CSS Grid | ✅ | ✅ | ✅ | ✅ |
| Flexbox | ✅ | ✅ | ✅ | ✅ |
| Local Storage | ✅ | ✅ | ✅ | ✅ |

### Testing Checklist

- [ ] Chrome/Chromium (desktop)
- [ ] Firefox (desktop)
- [ ] Safari (macOS)
- [ ] Edge (desktop)
- [ ] iPhone/iPad (mobile)
- [ ] Android devices
- [ ] Tablet view

---

## Contributing

### Contribution Workflow

#### 1. Fork the Repository
```bash
# Click "Fork" button on GitHub
# Creates your own copy
```

#### 2. Clone Your Fork
```bash
git clone https://github.com/YOUR_USERNAME/music_follower.git
cd music_follower
```

#### 3. Create Feature Branch
```bash
git checkout -b feature/amazing-feature

# Branch naming:
# feature/feature-name      - New features
# fix/bug-name             - Bug fixes
# docs/documentation-name  - Documentation
# style/styling-changes    - CSS updates
```

#### 4. Make Changes
```bash
# Edit files
# Test locally
# Verify functionality
```

#### 5. Commit Changes
```bash
git add .
git commit -m "type: description of changes"

# Commit types:
# feat: add new feature
# fix: resolve bug
# docs: update documentation
# style: CSS/design changes
# refactor: code restructuring
```

#### 6. Push to Your Fork
```bash
git push origin feature/amazing-feature
```

#### 7. Create Pull Request
- Go to GitHub repository
- Click "Compare & pull request"
- Add descriptive title and description
- Reference related issues
- Submit PR

### Code Standards

#### HTML Standards
```html
<!-- Use semantic HTML -->
<header><!-- Page header --></header>
<main><!-- Main content --></main>
<section><!-- Thematic grouping --></section>
<article><!-- Self-contained content --></article>

<!-- Meaningful IDs and classes -->
<div id="player-controls" class="controls">

<!-- Always include alt text -->
<img src="cover.jpg" alt="Album cover art">
```

#### CSS Standards
```css
/* Meaningful class names */
.player-controls { /* Good */
}

.pc { /* Avoid */
}

/* Organized by component */
.player { }
.player-btn { }
.player-slider { }

/* Proper formatting */
.class {
  property: value;
  another-property: value;
}
```

#### JavaScript Standards
```javascript
// Meaningful variable names
const currentTrack = {};    // Good
const ct = {};              // Avoid

// Use const by default, let if needed
const PLAYLIST_URL = '/playlists/kalank.json';
let currentIndex = 0;

// Comments for complex logic
// Update UI with current track metadata
function updateTrackDisplay(track) {
  // Implementation
}

// Proper indentation
function playTrack(track) {
  if (audioElement) {
    audioElement.src = track.file;
    audioElement.play();
  }
}
```

### Reporting Issues

Use [GitHub Issues](https://github.com/sarveshmule1504/music_follower/issues) for:
- 🐛 **Bug Reports** - Describe what went wrong
- ✨ **Feature Requests** - Suggest improvements
- 📚 **Documentation** - Suggest clearer docs

#### Issue Template

```markdown
## Description
Brief description of the issue

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Steps to Reproduce
1. Click play button
2. Select a track
3. [etc...]

## Browser/Device
- Browser: Chrome 96.0
- OS: Windows 10/macOS/Linux
- Device: Desktop/Mobile

## Screenshots
[Attach if applicable]
```

---

## License

This project is licensed under the **MIT License** - see [LICENSE](LICENSE) file for details.

### License Summary

✅ **You can:**
- Use commercially
- Modify the code
- Distribute the project
- Use privately

❌ **You cannot:**
- Hold developer liable
- Claim warranty

📝 **You must:**
- Include license notice
- Include copyright notice

---

## Support

### Getting Help

| Channel | Use For |
|---------|---------|
| [GitHub Issues](https://github.com/sarveshmule1504/music_follower/issues) | Bug reports, feature requests |
| [GitHub Discussions](https://github.com/sarveshmule1504/music_follower/discussions) | Questions, general help |
| [GitHub Wiki](https://github.com/sarveshmule1504/music_follower/wiki) | Guides and tutorials |

### Frequently Asked Questions

**Q: How do I add my own music tracks?**
A: See the "Adding New Tracks" section under Customization

**Q: Can I use this for commercial purposes?**
A: Yes, under MIT License. Just include the license notice

**Q: How do I deploy to my own domain?**
A: See Deployment section for GitHub Pages, Vercel, and Netlify

**Q: Can I customize the colors and theme?**
A: Yes! See Customization section for theming guide

**Q: Does it work on mobile devices?**
A: Yes! The design is fully responsive for all devices

**Q: How do I add an equalizer?**
A: See Audio Features section for implementation guide

### Performance Tips

1. **Optimize Audio Files**
   - Compress using FFmpeg or Audacity
   - Use MP3 format (128-256kbps)
   - Maintain 44.1kHz sample rate

2. **Optimize Images**
   - Compress album artwork
   - Use appropriate sizes (300x300px minimum)
   - Consider WebP format

3. **Lazy Loading**
   - Load images on demand
   - Defer non-critical JavaScript
   - Use `loading="lazy"` attribute

4. **Caching**
   - Enable browser caching
   - Use Service Workers for offline support
   - CDN for assets (optional)

---

## Roadmap

### Version 1.0 (Current)
- ✅ Basic music player
- ✅ Playlist management
- ✅ Track controls (play, pause, skip)
- ✅ Volume and seek controls
- ✅ Responsive design
- ✅ Kalank-themed UI

### Version 1.1 (Planned)
- 🔄 Audio visualizer
- 🔄 Equalizer controls
- 🔄 Extended metadata display
- 🔄 Keyboard shortcuts

### Version 2.0 (Future)
- 🚀 Local storage persistence
- 🚀 User accounts and cloud sync
- 🚀 Social sharing features
- 🚀 Advanced analytics
- 🚀 Offline playback
- 🚀 Mobile app version

---

## About the Creator

**Music Follower** is built with passion for:
- 🎵 Bollywood music and culture
- 💻 Modern web technologies
- 🎨 Beautiful UI/UX design
- 🎬 The artistry of Kalank

### Inspired By

- **Arijit Singh** - Legendary vocalist, "Main Tera"
- **Kalank (2019)** - Iconic Bollywood film
- **Pritam** - Masterful music composer
- **Web Audio API** - Amazing audio capabilities

---

## Quick References

### Useful Resources

- [MDN Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
- [HTML5 Audio](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/audio)
- [CSS-Tricks](https://css-tricks.com/)
- [JavaScript Info](https://javascript.info/)
- [Can I Use](https://caniuse.com/) - Browser compatibility

### Tools & Services

- **Code Editor:** [VS Code](https://code.visualstudio.com/)
- **Audio Conversion:** [FFmpeg](https://ffmpeg.org/), [Audacity](https://www.audacityteam.org/)
- **Image Optimization:** [TinyPNG](https://tinypng.com/), [ImageOptim](https://imageoptim.com/)
- **Hosting:** [GitHub Pages](https://pages.github.com/), [Vercel](https://vercel.com/), [Netlify](https://netlify.com/)

---

<div align="center">

### Made with 💜 and 🎵 for Music Lovers

**[GitHub](https://github.com/sarveshmule1504/music_follower)** • **[Issues](https://github.com/sarveshmule1504/music_follower/issues)** • **[Discussions](https://github.com/sarveshmule1504/music_follower/discussions)**

*"Main Tera" - Where code meets melody*

**Last Updated:** June 2026 | **Version:** 1.0.0 | **Status:** Active Development

Celebrating the artistry of Kalank. Honoring Arijit Singh and the beautiful world of Bollywood music. 🎭🎼

</div>
