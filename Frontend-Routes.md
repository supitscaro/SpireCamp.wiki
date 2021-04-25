## Frontend Routes

### /

- This page will display the home page, with hostings put into different components based on activities, accommodations, and states.

### /login

- this page will display a log in form
    - GET /login
    - POST /login

### /logout

- will allow the user to log out
    - POST /logout

### /signup

- this page will display a sign up form
    - GET /signup
    - POST /signup

### /hostings

- this page will display a specific hosting.
    - GET /hostings/:id
    - DELETE /hostings/:id

### /users

- this page will display a user's profile page
    - GET /users/:id

### /start-host

- this page will allow a user to start a host
    - GET /start-host
    - POST /start-host