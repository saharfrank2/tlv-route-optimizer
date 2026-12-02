# Project

This is a static single-page interactive urban route and itinerary optimizer for Tel Aviv (solving TSP with time windows) built with vanilla HTML5, CSS3, and JavaScript inside `index.html`.

# Commands
- Local preview server: `python3 -m http.server 8000`
- Check git status: `git status`

# Code Style & Architecture
- Keep everything self-contained inside `index.html` without introducing external build tools, bundlers, or frameworks unless explicitly requested
- Use 2-space indentation for HTML, CSS, and JavaScript
- Preserve both Light Mode and Dark Mode themes, ensuring high text/UI contrast and map compatibility in both modes
- Keep interactive elements (route planner, schedule generator, gallery cards, map pins, and details modal) functional across viewports

# Git & Deployment Workflow
- GitHub Pages deploys automatically from the `main` branch (`https://saharfrank2.github.io/tlv-route-optimizer/`)
- Commit directly to `main` (unless a separate branch is explicitly requested) and push to `origin main` only when asked
