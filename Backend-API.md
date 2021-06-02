# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page app-like feel for the user for specific features.

# Session

### `api/auth/login`
- **POST** - Creates an existing user's session (`/login`)

### `api/auth/logout`
- **DELETE** - Deletes the current user's session (`/login`)

### `api/auth/sign-up`
- **POST** - Creates a new user's session (`/sign-up`)



# Users

### `api/users`
- **POST** - Creates a user

### `api/users/:id`
- **GET** - Retrieves a user's profile
- **PATCH** - Updates a user's profile details
- **DELETE** - Deletes a user account

### `api/users/:id/favorite`
- **GET** - Retrieves all favorite classes in a user's favorite's list

### `api/users/:id/favorite/:id`
- **DELETE** - Deletes a favorite class in a user's favorite's list



# Search

### `api/search/gym`
- **GET** -  a list of gyms

### `api/search/classes`
- **GET** - a list of classes




# Products

#### `api/products/:productId`
- **GET** - Retrieves a specific product
- **PATCH** - Updates a product's details, such as quantity and picture
- **DELETE** - Deletes a product




# Orders
#### `api/users/:id/orders`
- **GET** - Retrieves a user's orders
- **POST** - Creates a new order for a user
