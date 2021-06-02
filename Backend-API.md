# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page app-like feel for the user for specific features.

# Session
#### `api/auth/login`
- **POST** - Creates an existing user's session (`/login`)

#### `api/auth/logout`
- **DELETE** - Deletes the current user's session (`/login`)

#### `api/auth/sign-up`
- **POST** - Creates a new user's session (`/sign-up`)



# Users
#### `api/users`
- **POST** - Creates a user

#### `api/users/:id`
- **GET** - Retrieves a user's profile
- **PATCH** - Updates a user's profile details
- **DELETE** - Deletes a user account

#### `api/users/:id/favorite`
- **GET** - Retrieves all favorite classes in a user's favorite's list

#### `api/users/:id/favorite/:id`
- **DELETE** - Deletes a favorite class in a user's favorite's list



# Search
#### `api/search/gym`
- **GET** - a list of gyms

#### `api/search/classes`
- **GET** - a list of classes



# Class
#### `api/class/:id`
- **GET** - Retrieves a specific class page
- **PATCH** - Updates a class's details (if business user is logged in)
- **DELETE** - Deletes a class (if business user is logged in)


# Gym
#### `api/gym/:id`
- **GET** - Retrieves a specific gym page
- **PATCH** - Updates a gym's details (if business user is logged in)
- **DELETE** - Deletes a gym (if business user is logged in)

# location --- Not sure if I need this yet
#### `api/class/:id/location`
- **GET** - Retrieves a specific class page
#### `api/class/:id/location`
- **GET** - Retrieves a specific class page