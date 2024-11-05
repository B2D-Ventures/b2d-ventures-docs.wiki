# API Endpoints
[Full Version](https://documenter.getpostman.com/view/21095095/2sAXjJ7ZR2)

## Authentication
- Create One User - POST: `/api/v1/auth/register`
- Login User - POST: `/api/v1/auth/login`
- Refresh Token - POST: `/api/v1/auth/refresh`
- Logout User - POST: `/api/v1/auth/logout`

## Admin Routes
- Admin Get All Users - GET: `/api/v1/admin/users`
- Admin Get One User - GET: `/api/v1/admin/users/{userId}`
- Admin Update One User - PUT: `/api/v1/admin/users/{userId}`
- Admin Delete One User - DELETE: `/api/v1/admin/users/{userId}`
- Admin Get All Deals - GET: `/api/v1/admin/deals`
- Admin Get One Deal - GET: `/api/v1/admin/deals/{dealId}`
- Admin Update One Deal - PUT: `/api/v1/admin/deals/{dealId}`
- Admin Delete One Deal - DELETE: `/api/v1/admin/deals/{dealId}`
- Admin Get All Investments - GET: `/api/v1/admin/investments`
- Admin Get One Investment - GET: `/api/v1/admin/investments/{investmentId}`
- Admin Update One Investment - PUT: `/api/v1/admin/investments/{investmentId}`
- Admin Delete One Investment - DELETE: `/api/v1/admin/investments/{investmentId}`

## Startup Routes
- Startup Get Profile - GET: `/api/v1/startups/profile`
- Startup Update Profile - PUT: `/api/v1/startups/profile`
- Startup Create Deal - POST: `/api/v1/startups/deals`
- Startup Get All Deals - GET: `/api/v1/startups/deals`
- Startup Get One Deal - GET: `/api/v1/startups/deals/{dealId}`
- Startup Update Deal - PUT: `/api/v1/startups/deals/{dealId}`
- Startup Delete Deal - DELETE: `/api/v1/startups/deals/{dealId}`

## Investor Routes
- Investor Get Profile - GET: `/api/v1/investors/profile`
- Investor Update Profile - PUT: `/api/v1/investors/profile`
- Investor Get All Deals - GET: `/api/v1/investors/deals`
- Investor Get One Deal - GET: `/api/v1/investors/deals/{dealId}`
- Investor Create Investment - POST: `/api/v1/investors/investments`
- Investor Get All Investments - GET: `/api/v1/investors/investments`
- Investor Get One Investment - GET: `/api/v1/investors/investments/{investmentId}`
- Investor Request Dataroom - POST: `/api/v1/investors/deals/{dealId}/request-dataroom`