# WanderGuide — Frontend

Client-side interface for the WanderGuide smart travel guide platform. Built with vanilla HTML, CSS and JavaScript.

## Tech Stack

- **Languages:** HTML5, CSS3, JavaScript (ES6+)
- **Maps:** Leaflet.js + OpenStreetMap
- **Icons:** Font Awesome 6
- **Auth:** JWT stored in localStorage
- **Deployment:** Netlify

## Features

- Responsive design across mobile, tablet and desktop
- JWT authentication with persistent login state
- Interactive destination map with clickable markers (Leaflet.js)
- Real-time search and multi-filter (category, season)
- Near Me feature using browser Geolocation API
- Destination detail pages with embedded maps and reviews
- Star rating system for reviews
- Wishlist with add and remove functionality
- Admin dashboard with destination and user management
- Protected admin routes (client-side role check)

## Pages

| Page | File | Description |
|------|------|-------------|
| Homepage | `index.html` | Hero section, featured destinations, category filters |
| Explore | `pages/explore.html` | Full destination list with map, search and filters |
| Destination | `pages/destination.html` | Detail page with map, reviews, wishlist |
| Wishlist | `pages/wishlist.html` | Saved destinations per user |
| Login | `pages/login.html` | JWT login form |
| Register | `pages/register.html` | New user registration |
| Admin | `pages/admin.html` | Manage destinations and users |

## Project Structure

frontend/
├── index.html
├── css/
│   └── style.css
├── pages/
│   ├── explore.html
│   ├── destination.html
│   ├── wishlist.html
│   ├── login.html
│   ├── register.html
│   └── admin.html
└── images/

## Getting Started

```bash
git clone https://github.com/AyushJha33/wanderguide-frontend
cd wanderguide-frontend
```

Open `index.html` with Live Server in VS Code or any local server.

By default the frontend points to the live backend API:
https://wanderguide-backend-ovlr.onrender.com/api

To use a local backend change the `API` constant in each page:
```js
const API = 'http://localhost:5000/api';
```

## Live Demo
https://jolly-scone-aa1afb.netlify.app

## Author

**Ayush Jha**
