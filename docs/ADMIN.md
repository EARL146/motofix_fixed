# MotoFix Admin

## Admin Account

Authorized admin email:

admin@gmail.com

Only an authorized admin account should be able to access the admin dashboard.

## Admin Pages

- `/admin-login.html`
- `/admin.html`

## Admin Features

- Manage products
- Manage orders
- Manage users
- Manage mechanics
- Manage reviews
- View notifications
- Manage shop settings
- View admin messages

## Authentication Rules

The admin dashboard must verify:

- User is logged in
- User role is `admin`
- User email is authorized

Unauthorized users must be redirected to:

`/admin-login.html`

## Security

Do not expose:

- Passwords
- API keys
- Client secrets
- Database passwords
- Firebase service-account private keys

Never put sensitive credentials inside frontend JavaScript.

## Development Rule

Before changing admin functionality:

1. Inspect the existing admin route.
2. Inspect the related frontend page.
3. Preserve existing admin functionality.
4. Verify authentication and authorization.
5. Test both authorized and unauthorized access.
