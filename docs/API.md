# MotoFix API

## Backend

The MotoFix backend uses:

- Node.js
- Express.js
- REST API

## API Base URL

Production backend:

https://motofix-fixed.onrender.com

Local development:

http://localhost:3000

## Main API Areas

### Authentication

- `/api/auth/login`
- `/api/auth/register`
- `/api/auth/google`

### Products

- `/api/products`

### Cart

- `/api/cart`

### Orders

- `/api/orders`

### Addresses

- `/api/addresses`

### Mechanics

- `/api/mechanics`

### Reviews

- `/api/reviews`

### Favorites

- `/api/favorites`

### Admin

- `/api/admin`

## Frontend Rule

Production API requests should use the production Render backend URL.

Do not hardcode localhost URLs in production frontend code.

## Development Rule

Before modifying an API endpoint:

1. Find the corresponding route file.
2. Check the existing request and response format.
3. Preserve existing frontend compatibility.
4. Check authentication requirements.
5. Test the endpoint after making changes.

## Important

The backend is currently being prepared for Firebase Firestore integration.
