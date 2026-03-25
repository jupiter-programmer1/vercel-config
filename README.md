# Vercel Deployment Configuration
This project uses Vercel for deployment. Below are the configuration files for both the React frontend (client) and Express backend (server).

## React.js (Client Side Deployment)
For a React single-page application (SPA), we use Vercel rewrites to ensure proper routing works on refresh and direct URL access.

### vercel.json
```json
{
    "rewrites":  [
        {
            "source": "/(.*)", 
            "destination": "/"
        }
    ]
}
```

### Explanation:
- Ensures all routes are handled by React Router
- Prevents 404 errors on page refresh
- Redirects all requests to index.html

## Express.js (Server Side Deployment)
For deploying an Express.js backend on Vercel, we configure the server entry point and API routing.

### vercel.json
```json
{
    "version": 2,
    "builds": [
        {
            "src": "./index.js",
            "use": "@vercel/node"
        }
    ],
    "routes": [
        {
            "src": "/(.*)",
            "dest": "/",
            "methods": ["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"]
        }
    ]
}
```

### Explanation:
- Uses `@vercel/node` to run Express on Vercel
- Routes all API requests to `index.js`
- Supports all major HTTP methods
- Enables full backend API functionality

## Notes
- Make sure `index.js` exports your Express app correctly
- Keep frontend and backend in separate deployments if needed
- Always test locally before deploying
- **Important:** `vercel.json` file must be placed in the root directory of its respective project (client or server) for Vercel to detect it correctly
