# API ROUTES

Dew will use the following API routes to dynamically update the page for the user for specific features.

## Tasks
        A logged in user may create, read, update, or delete a task.
            *POST /api/tasks/:id
            *GET /api/tasks/:id
            *PUT /api/tasks/:id
            *DELETE /api/tasks/:id

## Timer
        A logged in user may create, observe, update or kill a countdown.
            *POST /api/timer/:id
            *GET /api/timer/:id
            *PUT /api/timer/:id
            *DELETE /api/likes/:id