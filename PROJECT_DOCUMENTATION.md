# Major Project Documentation: Wanderlust

## Table of Contents
1. [Project Overview](#project-overview)
2. [Technology Stack](#technology-stack)
3. [Project Structure](#project-structure)
4. [Configuration and Entry Point](#configuration-and-entry-point)
   - [package.json](#packagejson)
   - [app.js](#appjs)
   - [Cloud Configuration](#cloud-configuration)
5. [Database Models](#database-models)
   - [Listing Model & Schema](#listing-model--schema)
   - [Review Model & Schema](#review-model--schema)
   - [User Model & Schema](#user-model--schema)
6. [Routes and Controllers](#routes-and-controllers)
   - [Listings Logic](#listings-logic)
   - [Reviews Logic](#reviews-logic)
   - [Users & Authentication](#users--authentication)
7. [Middleware and Utilities](#middleware-and-utilities)
8. [Frontend (Views)](#frontend-views)
   - [EJS Templates](#ejs-templates)
   - [Map Integration](#map-integration)

---

## Project Overview
This project, **Wanderlust**, is a full-stack web application inspired by Airbnb. It serves as a platform for renting out properties (listings). The core functionalities include:
- **Listings Management**: Users can create, read, update, and delete (CRUD) property listings.
- **Review System**: Users can rate and review properties.
- **Authentication & Authorization**: Secure signup/login using Passport.js. Only the owner can edit/delete their listing.
- **Map Integration**: Visualizing property locations using Mapbox GL JS.
- **Image Handling**: Storing user-uploaded images on Cloudinary.

The application follows the **MVC (Model-View-Controller)** architectural pattern, separating concerns into data (Models), interface (Views), and logic (Controllers).

## Technology Stack
- **Backend Runtime**: Node.js
- **Web Framework**: Express.js
- **Database**: MongoDB (NoSQL) with Mongoose ODM
- **Templating Engine**: EJS (Embedded JavaScript) with `ejs-mate` for layouts
- **Styling**: Bootstrap 5 (CSS framework)
- **Authentication**: Passport.js (Local Strategy)
- **Maps**: Mapbox SDK & GL JS
- **Validation**: Joi (Server-side schema validation)
- **Cloud Storage**: Cloudinary

## Project Structure
- **`controllers/`**: Contains the core business logic for each route.
- **`models/`**: Defines Mongoose schemas and data relationships.
- **`views/`**: Contains HTML templates mixed with EJS logic.
- **`routes/`**: Defines API endpoints and links them to controllers.
- **`utils/`**: Helper functions like `wrapAsync` for error handling and `ExpressError`.
- **`public/`**: Static files: `css/style.css`, `js/map.js`, `js/script.js`.
- **`init/`**: Scripts to seed the database with initial sample data.

---

## Configuration and Entry Point

### package.json
Contains project metadata and dependencies.
- `scripts`: Defines `start` command (`node app.js`).
- `dependencies`: Lists all required libraries like `express`, `mongoose`, `dotenv`, etc.

### app.js
The application server entry point.
1.  **Environment Config**: Loads `.env` file (API keys, secrets) if not in production.
2.  **Database Connection**: Connects to MongoDB using `mongoose.connect(dburl)`.
3.  **Express Setup**:
    - Sets view engine to `ejs`.
    - Configures static folder (`public`).
    - Parse request bodies (`urlencoded`, `json`).
    - Initializes `method-override` to support PUT/DELETE requests from HTML forms.
4.  **Session & Flash**:
    - Uses `express-session` with MongoDB store (`connect-mongo`) for persistent sessions.
    - Uses `connect-flash` to send temporary messages (success/error) between requests.
5.  **Authentication**:
    - Initializes `passport`.
    - Configures `LocalStrategy` using the `User` model.
    - Serializes/Deserializes users to maintain session state.
6.  **Global Locals**: Info available to all templates (e.g., `currUser`, flash messages).
7.  **Routing**: Mounts `/listings`, `/listings/:id/reviews`, and `/` (user) routes.
8.  **Error Handling**:
    - 404 handler for unknown routes.
    - Global error handler renders `error.ejs`.

### Cloud Configuration
File: `cloudConfig.js`
- configures the `cloudinary` SDK with credentials.
- exports a `storage` object (for Multer) to define where and how files are saved (e.g., allowed formats: jpg, png, jpeg).

---

## Database Models

### Listing Model & Schema
File: `models/listings.js`
The schema defines the structure for a property listing.

- **Title**: String, Required.
- **Description**: String.
- **Image**: An object containing:
  - `url`: String link to the image.
  - `filename`: String identifier.
  - *Default Logic*: If no image is provided, a default link is used.
- **Price**: Number, Min 0.
- **Location**: String.
- **Country**: String.
- **Geometry**: GeoJSON format for Mapbox.
  - `type`: Must be 'Point'.
  - `coordinates`: [Longitude, Latitude].
- **Owner**: `ObjectId` ref 'User'. The creator of the listing.
- **Reviews**: Array of `ObjectId` ref 'Review'.

**Middleware**:
- `post('findOneAndDelete')`: When a listing is deleted, this middleware triggers to delete all reviews associated with that listing from the `Review` collection.

### Review Model & Schema
File: `models/review.js`
Stores user feedback.

- **Comment**: String.
- **Rating**: Number (1-5).
- **CreatedAt**: Date (defaults to `Date.now()`).
- **Author**: `ObjectId` ref 'User'.

### User Model & Schema
File: `models/user.js`
- Uses `passport-local-mongoose` plugin.
- **Email**: String, Required.
- **Username, Hash, Salt**: Added automatically by the plugin.

---

## Routes and Controllers

### Listings Logic
**Controller**: `controllers/listings.js`

1.  **Index (`index`)**: Fetches all listings (`Result.find()`) and renders the main page.
2.  **Show (`showListing`)**:
    - Finds a listing by ID.
    - Populates `reviews` (and their `author`) and `owner` to display names.
    - Renders `listings/show.ejs`.
3.  **Create (`createListing`)**:
    - **Geocoding**: Uses Mapbox Geocoding API to convert the location string (e.g., "Goa") into coordinates (lat/long).
    - **Image**: Uses `req.file` (from Multer) to get the Cloudinary URL.
    - **Owner**: Assigns the currently logged-in user (`req.user._id`) as the owner.
    - Saves the new listing.
4.  **Edit/Update**:
    - Checks if the user is the owner.
    - If a new image is uploaded, updates the image path.
    - If location changes, re-fetches coordinates.
5.  **Delete**: Removes the listing (triggering the middleware to remove reviews).

### Reviews Logic
**Controller**: `controllers/reviews.js`

1.  **Create Review**:
    - Finds the listing.
    - Creates a new `Review` object with data from the form.
    - Sets the review's `author` to `req.user._id`.
    - Pushes the review into the listing's `reviews` array.
    - Saves both Listing and Review.
2.  **Delete Review**:
    - Uses `$pull` operator on the Listing to remove the review ID from the array.
    - Deletes the Review document itself.

### Users & Authentication
**Controller**: `controllers/users.js`

1.  **Signup**:
    - `User.register(user, password)` handles password hashing and storage.
    - Automatically logs the user in (`req.login`) after successful registration.
2.  **Login**:
    - `passport.authenticate('local')` validates credentials.
    - Redirects to `res.locals.redirectUrl` (saved by middleware if the user tried to access a protected page).
3.  **Logout**: `req.logout()` terminates the session.

---

## Middleware and Utilities

**`middleware.js`**: Key for protection.
- `isLoggedIn`: Ensures routes (like create/edit) are accessed only by authenticated users.
- `isOwner`: Checks if `currUser._id` equals `listing.owner._id`. Prevents unauthorized edits.
- `isReviewAuthor`: Similar to `isOwner`, but for reviews.
- `validateListing` / `validateReview`: Uses **Joi** schemas (`schema.js`) to validate incoming request bodies serverside. If validation fails, it throws an `ExpressError`.

**Utilities**:
- `wrapAsync`: A higher-order function that wraps async routes. It catches errors (like DB connection failures) and passes them to `next(err)` so the app doesn't crash.

---

## Frontend (Views)

Everything in `views/` is rendered server-side using **EJS**.

### EJS Templates
1.  **Layouts (`layouts/boilerplate.ejs`)**: The skeleton of the site. It includes:
    - `<head>`: Links to Bootstrap CSS, FontAwesome, Mapbox CSS, and custom styles.
    - `<body>`: Includes the Navbar, Flash Messages, the main Content (`<%- body %>`), and Footer.
    - Scripts: Bootstrap JS, Mapbox JS.
2.  **Listings Index (`listings/index.ejs`)**:
    - Loops through `allListings`.
    - Displays a "Card" for each listing with Image, Title, Price (formatted with `toLocaleString("en-IN")`).
3.  **Show Page (`listings/show.ejs`)**:
    - Displays full details: Image, Owner, Description, Price.
    - **Authorization Check**: The "Edit" and "Delete" buttons are wrapped in `<% if(currUser && listing.owner._id.equals(currUser._id)) %>`. They actully only appear for the owner.
    - **Reviews Section**: Displays a form to add reviews (if logged in) and lists existing reviews.
    - **Map Container**: `div id="map"` where the map renders.
4.  **Forms**: Uses Bootstrap classes for styling and `needs-validation` class for client-side validation logic (handled by `public/js/script.js`).

### Map Integration
File: `public/js/map.js`
This script runs in the browser.
1.  **Initialization**:
    - Accesses `mapToken` injected from the server (EJS).
    - Creates a `mapboxgl.Map` instance targeting the `#map` div.
    - Sets `center` to `listing.geometry.coordinates` and `zoom`.
2.  **Marker**:
    - Adds a new Marker at the listing's coordinates.
    -Adds a Popup showing the exact location name on click.
