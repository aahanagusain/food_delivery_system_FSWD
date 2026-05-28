# Smart Canteen Pro

A modern web application for smart canteen management with live navigation features.

## 🚀 Quick Start

```bash
# Install everything
npm run install-all

# Setup environment files
npm run setup

# Start project
npm start
```

That's it! Your app will be running at:
- **Frontend**: http://localhost:5173
- **Backend**: http://localhost:5000

## 📋 Available Commands

| Command | What it does |
|---------|--------------|
| `npm run install-all` | Installs dependencies for root, client & server |
| `npm run setup` | Creates .env file from .env.example |
| `npm start` | Starts both frontend & backend together |
| `npm run client` | Starts only the frontend |
| `npm run server` | Starts only the backend |

## 🏗️ Project Structure

- `client/` - React frontend application with map integration
- `server/` - Node.js backend API
- `.env.example` - Environment variables template

## 🛠️ Technologies Used

- **Frontend**: React, Vite, TailwindCSS, Leaflet.js
- **Backend**: Node.js, Express, MongoDB
- **Maps**: Leaflet.js with OpenStreetMap tiles
- **Build Tools**: Vite, ESLint, Concurrently

## ⚙️ Environment Setup

Environment file is automatically created by `npm run setup`:
- `.env` - Contains all configuration variables

Edit this file to customize your database connection, ports, etc.

## 🗺️ Navigation Features

- Interactive maps showing restaurant locations
- User geolocation detection
- One-click navigation to restaurants
- Real-time route planning with Google Maps integration
