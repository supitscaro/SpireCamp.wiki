## API Routes

### Users
A user can sign up 
 - POST /api/users

### Session
A user can log in or log out
 - POST /api/session
 - GET /api/session
 - DELETE /api/session

### Reviews
A logged in user may be able to add or delete a review on a hosting page
  - POST /api/hostings/:id/review
  - DELETE /api/review/:id

### Hostings
A user can view a hosting post. A user may delete their own hosting
 - GET /api/hostings
 - GET /api/hostings/:id
 - POST /api/hostings/:id
 - DELETE /api/hostings/:id
