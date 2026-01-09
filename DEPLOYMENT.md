# Frontend Deployment Guide

## Environment Variables

Before deploying, you need to set the backend API URL as an environment variable.

### For Vercel:
1. Go to your project settings
2. Navigate to "Environment Variables"
3. Add a new variable:
   - **Name**: `VITE_API_URL`
   - **Value**: `https://your-backend-url.com/api` (replace with your actual backend URL)
   - **Environment**: Production, Preview, Development

### For Netlify:
1. Go to Site settings → Environment variables
2. Add variable:
   - **Key**: `VITE_API_URL`
   - **Value**: `https://your-backend-url.com/api`
   - **Scopes**: Production, Deploy previews, Branch deploys

### For Other Platforms:
Set the environment variable `VITE_API_URL` to your backend API URL (e.g., `https://your-backend-url.com/api`)

## Important Notes:

1. **Backend CORS**: Make sure your backend CORS settings include your frontend URL
2. **API URL Format**: The URL should end with `/api` (e.g., `https://api.example.com/api`)
3. **Build Command**: `npm run build`
4. **Output Directory**: `dist`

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

