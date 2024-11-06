# API Endpoints
[Full Version](https://documenter.getpostman.com/view/21095095/2sAXjJ7ZR2)

Here is the list of 31 API endpoints that describe the various functionalities available in the system. These endpoints are categorized into 4 main sections: Authentication (4 endpoints), Admin operations (12 endpoints), Startup management (7 endpoints), and Investor interactions (8 endpoints). Each endpoint is designed to handle specific tasks within the platform.

## Authentication
- **Create One User** - POST: `/api/v1/auth/register`: Register a new user in the system.
- **Login User** - POST: `/api/v1/auth/login`: Authenticate a user and provide a session token.
- **Refresh Token** - POST: `/api/v1/auth/refresh`: Issue a new access token using a refresh token.
- **Logout User** - POST: `/api/v1/auth/logout`: Log out the user and invalidate the session token.

## Admin Routes
- **Admin Get All Users** - GET: `/api/v1/admin/users`: Retrieve a list of all registered users.
- **Admin Get One User** - GET: `/api/v1/admin/users/{userId}`: Fetch details of a specific user by their ID.
- **Admin Update One User** - PUT: `/api/v1/admin/users/{userId}`: Update information for a specific user.
- **Admin Delete One User** - DELETE: `/api/v1/admin/users/{userId}`: Remove a user from the system.
- **Admin Get All Deals** - GET: `/api/v1/admin/deals`: List all deals available in the system.
- **Admin Get One Deal** - GET: `/api/v1/admin/deals/{dealId}`: Retrieve details of a specific deal.
- **Admin Update One Deal** - PUT: `/api/v1/admin/deals/{dealId}`: Modify an existing deal's information.
- **Admin Delete One Deal** - DELETE: `/api/v1/admin/deals/{dealId}`: Delete a specific deal from the system.
- **Admin Get All Investments** - GET: `/api/v1/admin/investments`: List all investments made in the system.
- **Admin Get One Investment** - GET: `/api/v1/admin/investments/{investmentId}`: Fetch details of a specific investment.
- **Admin Update One Investment** - PUT: `/api/v1/admin/investments/{investmentId}`: Update information for a specific investment.
- **Admin Delete One Investment** - DELETE: `/api/v1/admin/investments/{investmentId}`: Remove an investment from the system.

## Startup Routes
- **Startup Get Profile** - GET: `/api/v1/startups/profile`: Retrieve the profile information of a startup.
- **Startup Update Profile** - PUT: `/api/v1/startups/profile`: Update the profile information of a startup.
- **Startup Create Deal** - POST: `/api/v1/startups/deals`: Create a new deal for the startup.
- **Startup Get All Deals** - GET: `/api/v1/startups/deals`: List all deals created by the startup.
- **Startup Get One Deal** - GET: `/api/v1/startups/deals/{dealId}`: Fetch details of a specific deal created by the startup.
- **Startup Update Deal** - PUT: `/api/v1/startups/deals/{dealId}`: Modify an existing deal's information.
- **Startup Delete Deal** - DELETE: `/api/v1/startups/deals/{dealId}`: Delete a specific deal created by the startup.

## Investor Routes
- **Investor Get Profile** - GET: `/api/v1/investors/profile`: Retrieve the profile information of an investor.
- **Investor Update Profile** - PUT: `/api/v1/investors/profile`: Update the profile information of an investor.
- **Investor Get All Deals** - GET: `/api/v1/investors/deals`: List all deals available to investors.
- **Investor Get One Deal** - GET: `/api/v1/investors/deals/{dealId}`: Fetch details of a specific deal available to investors.
- **Investor Create Investment** - POST: `/api/v1/investors/investments`: Allow an investor to make a new investment.
- **Investor Get All Investments** - GET: `/api/v1/investors/investments`: List all investments made by the investor.
- **Investor Get One Investment** - GET: `/api/v1/investors/investments/{investmentId}`: Retrieve details of a specific investment made by the investor.
- **Investor Request Dataroom** - POST: `/api/v1/investors/deals/{dealId}/request-dataroom`: Allow an investor to request access to a dataroom for a specific deal.