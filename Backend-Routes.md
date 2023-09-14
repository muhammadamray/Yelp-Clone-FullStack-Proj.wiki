### HTML
- **GET /** - Access the Frontend Index served by StaticPagesController.

## API Endpoints
`Users`

- `**GET /api/users**` - Retrieve a list of users.
- `**POST /api/users**` - Create a new user.
- `**GET /api/users/:id**` - Retrieve a specific user by user ID.
- `**DELETE /api/users/:id**` - Delete a specific user by user ID.

`Session`

- `**GET /api/session**` - Restore a session.
- `**POST /api/session**` - Create a new session to log in the user when they provide the correct email and password.
- `**DELETE /api/session**` - Log out the user.

`Businesses`

- `**GET /api/businesses**` - Retrieve a list of businesses.
- `**POST /api/businesses**` - Create a new business.
- `**GET /api/businesses/:id**` - Retrieve a specific business by business ID.

`Reviews`

- `**POST /api/reviews**` - Create a new review with the required parameters of rating and body.
- `**PATCH /api/reviews/:id**` - Update a specific review by review ID.
- `**DELETE /api/reviews/:id**` - Delete a specific review by review ID.
