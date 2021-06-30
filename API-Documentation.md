# This is a layout of the API routes which will be used for CRUD functionality with the database.

## Users
##### `GET /api/users/:id` -- Returns user data
##### `POST /api/users/login` -- Login user with provided credentials
  * Body: user login data
##### `POST /api/users/signup` -- Generates a new user object and creates a new session
  * Body: initial user data
##### `DELETE /api/users/logout` -- Logout user and delete session

## Projects
##### `GET /api/projects/` -- Returns list of projects
##### `GET /api/projects/:id` -- Returns specific project
##### `POST /api/projects/new` -- Creates new project in db
##### `PUT /api/projects/:id` -- Edits project
##### `DELETE /api/projects/:id` -- Deletes project

## Search
##### `GET /api/search?query=q` -- Returns results of search query