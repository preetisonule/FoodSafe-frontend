# Frontend Deployment Guide

## Vercel Deployment Settings

### Root Directory
- **Root Directory**: `./` (the `frontend` folder itself, NOT `src`)
- This is where `package.json`, `vite.config.js`, and `index.html` are located

### Build Settings
- **Framework Preset**: Vite
- **Build Command**: `npm run build` (or leave empty, Vercel auto-detects)
- **Output Directory**: `dist`
- **Install Command**: `npm install` (or leave empty, Vercel auto-detects)

### Environment Variables

Before deploying, you need to set the backend API URL as an environment variable:

1. Go to your Vercel project settings
2. Navigate to "Environment Variables"
3. Add a new variable:
   - **Name**: `VITE_API_URL`
   - **Value**: `https://your-backend-url.com/api` (replace with your actual backend URL)
   - **Environment**: Production, Preview, Development

### For Netlify:
1. **Base directory**: `frontend` (if deploying from monorepo root) or leave empty (if deploying frontend folder directly)
2. **Build command**: `npm run build`
3. **Publish directory**: `dist`
4. Go to Site settings → Environment variables
5. Add variable:
   - **Key**: `VITE_API_URL`
   - **Value**: `https://your-backend-url.com/api`
   - **Scopes**: Production, Deploy previews, Branch deploys

### For Other Platforms:
Set the environment variable `VITE_API_URL` to your backend API URL (e.g., `https://your-backend-url.com/api`)

## Important Notes:

1. **Root Directory**: Always use `./` (the frontend folder), NOT `src`
2. **Backend CORS**: Make sure your backend CORS settings include your frontend URL
3. **API URL Format**: The URL should end with `/api` (e.g., `https://api.example.com/api`)
4. **Build Command**: `npm run build`
5. **Output Directory**: `dist`

## Backend CORS Update

Update your backend `src/app.js` CORS configuration to include your frontend URL:

```javascript
app.use(
  cors({
    origin: [
      "http://localhost:5173",  // Vite dev server
      "http://localhost:3000",   // Alternative dev port
      "https://your-frontend-domain.vercel.app",  // Your deployed frontend URL
    ],
    credentials: true
  })
);
```

