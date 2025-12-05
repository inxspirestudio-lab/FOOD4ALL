# Deployment Instructions

## Building the Application

To build the application for production:

```bash
npm run build
```

This will create a `dist` folder with all the optimized static assets.

## Running in Production

### Option 1: Using Node.js Server

1. Build the app:
   ```bash
   npm run build
   ```

2. Start the server:
   ```bash
   npm start
   ```

The app will be available at http://localhost:3000

### Option 2: Static Hosting

The `dist` folder can be deployed to any static hosting service:
- Netlify
- Vercel
- GitHub Pages
- Firebase Hosting
- AWS S3

### Option 3: Docker (if Docker is available)

Create a Dockerfile:

```dockerfile
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Then build and run:
```bash
docker build -t food4all .
docker run -p 8080:80 food4all
```

## Environment Variables

Currently, the app doesn't require any environment variables. When integrating with a real backend, you might need to add:

- `REACT_APP_API_URL` - Backend API endpoint
- `REACT_APP_MAPS_API_KEY` - Google Maps API key

## Troubleshooting

### Execution Policy Issues (Windows)
If you encounter execution policy errors on Windows:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Missing Dependencies
If modules are missing after deployment:
```bash
npm install
npm run build
```

## Performance Optimization

The Vite build process already optimizes the app, but for further improvements:
- Enable gzip compression on your server
- Use a CDN for static assets
- Implement service workers for offline support