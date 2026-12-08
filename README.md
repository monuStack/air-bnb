# 🏡 Airbnb – Full Stack Property Rental Platform

An Airbnb-inspired full-stack web application that allows users to explore property listings, create and manage their own listings, upload property images, and share reviews.

The application is built using Node.js, Express.js, MongoDB, and EJS, following the MVC (Model-View-Controller) architecture with server-side rendering.

## 🚀 Features

### 👤 User Authentication & Authorization
- User registration and login using Passport.js.
- Secure session-based authentication.
- Protected routes for authenticated users.
- Listing ownership authorization.

###  Property Listing Management
- View all available property listings.
- View detailed information about individual properties.
- Create new property listings.
- Edit and update existing listings.
- Delete property listings.
- Only listing owners can edit or delete their listings.

###  Image Upload & Storage
- Upload property images using Multer.
- Store images in Cloudinary.
- Manage image URLs through cloud storage integration.

###  Reviews & Ratings
- Users can add reviews to property listings.
- Rating and review management.
- Delete associated reviews when a listing is deleted.

###  Interactive Maps
- Display property locations using map integration.
- Store geographical coordinates using GeoJSON Point format.

###  Validation & Error Handling
- Server-side validation using Joi.
- Custom middleware for authentication and authorization.
- Centralized error handling.
- Flash messages for user feedback.

##  Tech Stack

| Category | Technologies |
|---|---|
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Frontend | HTML, CSS, JavaScript, EJS |
| Template Engine | EJS, EJS-Mate |
| Authentication | Passport.js, Passport-Local-Mongoose |
| Image Upload | Multer |
| Cloud Storage | Cloudinary |
| Maps | Mapbox SDK |
| Validation | Joi |
| Session Management | Express-Session, Connect-Mongo |
| Other Tools | Git, GitHub, dotenv, Method-Override |

##  Live Demo

**Live Application:  https://air-bnb-yj24.onrender.com

###  Demo Login Credentials

- Username: demo12
- Password: Demo123@

*You can create your own account to explore the application.*


##  Project Structure

```text
air-bnb/
│
├── controller/          # Application business logic
├── init/                # Database initialization and sample data
├── models/              # Mongoose schemas and models
├── public/              # Static files (CSS, JS, images)
├── routes/              # Express application routes
├── utils/               # Helper functions and custom errors
├── views/               # EJS templates
│   ├── layouts/          # Common page layouts
│   ├── listings/         # Listing pages
│   ├── users/            # Authentication pages
│   └── includes/         # Reusable UI components
│
├── .gitignore
├── app.js                # Main application entry point
├── cloudConfig.js        # Cloudinary configuration
├── middleware.js         # Custom middleware
├── package.json
└── schema.js             # Joi validation schemas
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/monuStack/air-bnb.git
```

### 2. Navigate to Project Directory

```bash
cd air-bnb
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```env
ATLASDB_URL=your_mongodb_connection_string

SECRET=your_session_secret

CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
```

Add any additional map API credentials required by your map integration.

**Important:** Never upload your `.env` file or expose your API keys and database credentials on GitHub.

### 5. Run the Application

```bash
node app.js
```

Open your browser and visit:

```text
http://localhost:8080
```


## 👨‍💻 Developer

**Monu Rajpoot**

GitHub: [@monuStack](https://github.com/monuStack)

---

⭐ If you find this project useful, consider giving it a star!
