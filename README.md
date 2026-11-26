# WanderLust

![Node.js](https://img.shields.io/badge/Node.js-24.x-339933?logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-5.x-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-ODM-880000)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-Media%20Storage-3448C5)
![Mapbox](https://img.shields.io/badge/Mapbox-Maps-000000?logo=mapbox&logoColor=white)

**WanderLust** is a full-stack vacation rental marketplace inspired by modern travel platforms. It enables users to discover listings, create an account, publish stays, manage owned properties, and share ratings and reviews.

The project demonstrates practical use of server-side rendering, RESTful routing, authentication and authorization, ODM-based data modeling, cloud media storage, geocoding, interactive maps, and session management.

> **Project status:** MVP / portfolio application  
> **Architecture:** MVC-style server-rendered web application  
> **License:** ISC

---

## Highlights

- Full listing lifecycle: create, browse, view, edit, and delete
- Secure user registration and login with Passport.js
- Listing-owner and review-author authorization
- Rating and review system for individual properties
- Cloud-hosted listing images through Cloudinary
- Location geocoding with Mapbox
- Interactive Mapbox map on every listing detail page
- MongoDB-backed persistent sessions
- Flash notifications for authentication and CRUD feedback
- Responsive Bootstrap interface with custom styling
- Server-side validation with Joi
- Centralized 404 and application error handling
- Seed data for quickly previewing the marketplace

---

## Minimum Viable Product (MVP)

WanderLust implements a focused MVP that covers the essential marketplace workflow:

| MVP capability | Implementation |
|---|---|
| Discover stays | Public listing index with property cards and category-style filters |
| View stay details | Listing detail page with owner, price, location, reviews, and map |
| Publish a stay | Authenticated listing creation with validated fields and image upload |
| Manage a stay | Owner-only edit and delete operations |
| Create an account | Signup with username, email, and hashed password |
| Sign in and sign out | Passport.js local authentication |
| Review stays | Authenticated 1–5 star ratings and comments |
| Moderate reviews | Author-only review deletion |
| Persist state | MongoDB with Mongoose models and relationships |
| Improve discoverability | Mapbox geocoding and location coordinates |

This MVP intentionally focuses on core marketplace behavior rather than payment processing or booking transactions.

---

## Technology Stack

### Backend

- **Node.js** — JavaScript runtime
- **Express.js 5** — routing and HTTP middleware
- **EJS** — server-side HTML templating
- **EJS-Mate** — reusable layouts and partials
- **MongoDB** — document database
- **Mongoose** — schema validation and ODM
- **Passport.js** — authentication middleware
- **Passport Local** — username/password strategy
- **Passport Local Mongoose** — user registration and password handling
- **Express Session** — session lifecycle
- **Connect Mongo** — MongoDB session store
- **Connect Flash** — temporary success and error messages

### Frontend

- **Bootstrap 5.3** — responsive layout and components
- **Vanilla JavaScript** — client-side validation and UI interactions
- **EJS** — dynamic server-rendered views
- **Custom CSS** — WanderLust branding and listing presentation
- **Font Awesome** — interface icons
- **Google Fonts / Plus Jakarta Sans** — typography

### External Services

- **MongoDB Atlas** — cloud database
- **Cloudinary** — listing image upload and storage
- **Mapbox GL JS** — interactive property maps
- **Mapbox Geocoding API** — location-to-coordinate conversion

### Validation and Utilities

- **Joi** — listing and review request validation
- **Multer** — multipart form and image upload handling
- **Multer Storage Cloudinary** — Cloudinary upload integration
- **Method Override** — PUT and DELETE form support
- **dotenv** — environment variable management

---

## Application Architecture

The application follows an MVC-style structure:

```text
wanderLust/
├── app.js                  # Application bootstrap and global middleware
├── controllers/            # Request handlers and application logic
│   ├── listings.js
│   ├── reviews.js
│   └── users.js
├── models/                 # Mongoose schemas and relationships
│   ├── listing.js
│   ├── review.js
│   └── user.js
├── routes/                 # RESTful route definitions
│   ├── listing.js
│   ├── review.js
│   └── user.js
├── views/                  # EJS layouts, pages, and partials
│   ├── includes/
│   ├── layouts/
│   ├── listings/
│   └── users/
├── public/                 # Static CSS and browser JavaScript
├── utils/                  # Async wrapper and custom errors
├── init/                   # Database seed entry point and sample data
├── middleware.js           # Authentication, authorization, and validation
├── schema.js               # Joi validation schemas
└── cloudConfig.js          # Cloudinary configuration
```

### Data Relationships

- A **User** owns multiple **Listings**
- A **Listing** may contain multiple **Reviews**
- A **Review** belongs to a **User** and a **Listing**
- Deleting a listing removes its associated reviews
- Listing locations include GeoJSON `Point` coordinates

---

## Core Features

### Listings

- Browse all available stays
- View listing title, image, price, description, owner, and location
- Create listings with image uploads
- Edit listing content and replace images
- Delete listings owned by the signed-in user
- Display listings in a responsive card layout

### Authentication

- Register with a username and email
- Authenticate using Passport's local strategy
- Hash and validate passwords through Passport Local Mongoose
- Preserve protected-route destinations and redirect after login
- Store authentication sessions in MongoDB

### Authorization

- Only authenticated users can create listings
- Only listing owners can edit or delete listings
- Only authenticated users can submit reviews
- Only review authors can delete their reviews

### Reviews and Maps

- Submit 1–5 star ratings
- Add written comments
- Display nested review and author information
- Geocode the listing location during creation
- Render the exact coordinate on an interactive Mapbox map

---

## Route Overview

| Method | Route | Access | Purpose |
|---|---|---|---|
| `GET` | `/listings` | Public | List all stays |
| `GET` | `/listings/new` | Authenticated | Render listing form |
| `POST` | `/listings` | Authenticated | Create a listing |
| `GET` | `/listings/:id` | Public | View listing details |
| `GET` | `/listings/:id/edit` | Owner | Render edit form |
| `PUT` | `/listings/:id` | Owner | Update a listing |
| `DELETE` | `/listings/:id` | Owner | Delete a listing |
| `POST` | `/listings/:id/reviews` | Authenticated | Add a review |
| `DELETE` | `/listings/:id/reviews/:reviewId` | Review author | Delete a review |
| `GET` | `/signup` | Public | Render signup form |
| `POST` | `/signup` | Public | Register and authenticate |
| `GET` | `/login` | Public | Render login form |
| `POST` | `/login` | Public | Authenticate |
| `GET` | `/logout` | Authenticated | End the session |

---

## Installation

### Prerequisites

- Node.js **24.13.1** or a compatible recent Node.js release
- npm
- A MongoDB Atlas cluster or a local MongoDB instance
- A Cloudinary account
- A Mapbox account and public access token

### 1. Clone the repository

```bash
git clone https://github.com/ahmed-sufi7/WanderLust.git
cd WanderLust
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
ATLASDB_URL=your_mongodb_connection_string
SECRET=use_a_long_random_session_secret
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
MAP_TOKEN=your_mapbox_public_token
NODE_ENV=development
```

| Variable | Purpose |
|---|---|
| `ATLASDB_URL` | MongoDB connection string |
| `SECRET` | Express session and session-store encryption secret |
| `CLOUD_NAME` | Cloudinary account cloud name |
| `CLOUD_API_KEY` | Cloudinary API key |
| `CLOUD_API_SECRET` | Cloudinary API secret |
| `MAP_TOKEN` | Mapbox public access token |
| `NODE_ENV` | Set to `production` to disable dotenv loading |

> Keep `.env` private. Never commit real credentials or API secrets to source control.

### 4. Start the application

```bash
node app.js
```

Open [http://localhost:8080](http://localhost:8080).

---

## Optional: Seed Sample Listings

A sample database initializer is available in `init/index.js`:

```bash
node init/index.js
```

The initializer connects to the local MongoDB URL and inserts sample listing data.

> Update the hard-coded owner ID and database URL if you use the initializer with a different database or account.

---

## Project Structure and Engineering Practices

- Separation of routes, controllers, middleware, models, and views
- REST-style CRUD routes
- Centralized async error forwarding
- Consistent flash-based user feedback
- `ExpressError` for status-aware HTTP failures
- Joi request validation independent of data models
- Mongoose population for nested users and reviews
- MongoDB cascade cleanup for reviews deleted with listings
- Environment-based service configuration
- Responsive, reusable EJS layouts and partials

---

## Validation and Security

Current protections include:

- HTTP-only session cookies
- MongoDB-backed server sessions
- Passport password registration
- Joi validation for listing and review payloads
- Server-side owner authorization
- Server-side review-author authorization
- Login-required routes

Before production deployment, the application should also add an explicit rate limit, stronger session cookie flags, CSRF protection, security HTTP headers, centralized logging, automated tests, and secrets rotation.

---

## Running Tests

No automated test suite is currently configured. The package includes a placeholder test script:

```bash
npm test
```

For a production-ready roadmap, this project would benefit from unit tests for models and middleware, integration tests for routes and authentication, and end-to-end tests for the listing lifecycle.

---

## Known Product and Technical Limitations

- Search is represented in the navigation UI but is not yet connected to listing filtering
- Category filters are currently visual controls rather than server-side filters
- The tax switch demonstrates total-price UI behavior rather than a pricing engine
- Payment and booking flows are not implemented
- User and review authorization are covered, but there are not yet automated authorization tests
- Sample seed code uses a fixed MongoDB local URL

These boundaries are intentionally documented because they distinguish a deployable MVP from a feature-complete booking platform.

---

## Future Improvements

- Add search and category filtering
- Build a booking and availability calendar
- Integrate secure payment processing
- Add host and guest dashboards
- Add pagination and sorting
- Implement image deletion cleanup
- Add role-based administration
- Introduce automated API and end-to-end test suites
- Containerize with Docker
- Add CI/CD and production monitoring
- Deploy the application to a cloud platform

---

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push the branch
5. Open a pull request

Please keep changes focused and do not commit credentials or environment files.

---

## Author

**Ahmed Raza**

- GitHub: [@ahmed-sufi7](https://github.com/ahmed-sufi7)
- Repository: [WanderLust](https://github.com/ahmed-sufi7/WanderLust)

---

## License

This project is licensed under the **ISC License**.
