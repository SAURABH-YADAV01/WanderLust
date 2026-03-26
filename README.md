# WanderLust

WanderLust is a full-stack travel listing web app built with Node.js, Express, MongoDB, and EJS. Users can browse property-style stays, filter by category, search by title, create their own listings, upload listing images to Cloudinary, view property locations on an interactive map, and leave reviews after logging in.

## Features

- User authentication with Passport and `passport-local-mongoose`
- Create, edit, and delete listings
- Upload listing images with Multer + Cloudinary
- Category-based filtering and title search
- Review system with rating and comments
- Ownership checks for listings and reviews
- Session persistence with MongoDB-backed sessions
- Flash messages for success and error feedback
- Location geocoding and interactive maps using Geoapify + MapLibre

## Tech Stack

- Node.js
- Express
- MongoDB + Mongoose
- EJS + EJS-Mate
- Passport.js
- Joi
- Multer
- Cloudinary
- MapLibre GL
- Geoapify APIs

## Project Structure

```text
MAJORPROJECT/
├── app.js                  # Express app entry point
├── cloudConfig.js          # Cloudinary + Multer storage setup
├── controller/             # Route controller logic
├── init/                   # Seed data and DB initialization script
├── middleware.js           # Auth, validation, and authorization middleware
├── models/                 # Mongoose schemas
├── public/                 # Static CSS and client-side JS
├── routes/                 # Express routers
├── utils/                  # Shared helpers and custom error handling
├── views/                  # EJS templates
├── schema.js               # Joi validation schemas
└── package.json
```

## Environment Variables

Create a `.env` file in the project root with the following keys:

```env
ATLAS_DB=your_mongodb_connection_string
SECRET=your_session_secret
MAP_TOKEN=your_geoapify_api_key
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
NODE_ENV=development
```

## Installation

1. Install dependencies:

```bash
npm install
```

2. Make sure MongoDB Atlas or another MongoDB instance is available through `ATLAS_DB`.

3. Add the required environment variables to `.env`.

4. Start the app:

```bash
node app.js
```

5. Open the app in your browser:

```text
http://localhost:8080
```

## Seed Sample Data

The project includes a seed script in [`init/index.js`](/Users/nitishmac/Documents/Web Development/MAJORPROJECT/init/index.js). It clears the `Listing` collection and inserts sample listings.

Run it with:

```bash
node init/index.js
```

Notes:

- The seed script connects to `mongodb://127.0.0.1:27017/wanderlust`.
- It assigns seeded listings to a hard-coded user id, so that user should exist if you want ownership features to behave correctly in seeded data.

## Main Routes

### Listing Routes

- `GET /listings` - View all listings
- `GET /listings?category=<category>` - Filter listings by category
- `GET /listings?search=<text>` - Search listings by title
- `GET /listings/new` - Show form to create a listing
- `POST /listings` - Create a listing
- `GET /listings/:id` - Show a single listing
- `GET /listings/:id/edit` - Show edit form
- `PUT /listings/:id` - Update a listing
- `DELETE /listings/:id` - Delete a listing

### Review Routes

- `POST /listings/:id/reviews` - Add a review
- `DELETE /listings/:id/reviews/:rid` - Delete a review

### Auth Routes

- `GET /signup` - Signup page
- `POST /signup` - Register a user
- `GET /login` - Login page
- `POST /login` - Authenticate user
- `GET /logout` - Logout user

## Categories

Listings currently support these categories:

- `trending`
- `rooms`
- `iconic-city`
- `mountains`
- `castles`
- `amazing-pools`
- `farms`
- `camping`
- `arctic`
- `domes`
- `boats`

## Data Models

### User

- `email`
- `username` and password fields managed by `passport-local-mongoose`

### Listing

- `title`
- `description`
- `image`
- `price`
- `location`
- `country`
- `category`
- `owner`
- `reviews`
- `geometry`

### Review

- `comment`
- `rating`
- `created_at`
- `author`

## Validation and Authorization

- Joi validates listing and review form data
- Only logged-in users can create listings or reviews
- Only listing owners can edit or delete their listings
- Only review authors can delete their reviews


# Author
Created by Saurabh Yadav
