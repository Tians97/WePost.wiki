# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### users
* `POST /api/users` - sign up
* `GET /api/users/:id` - account profile
* `PATCH /api/users/:id` - change user profile
* `DELETE /api/users/:id` - delete user account


### session
* `POST /api/session` - log in
* `GET /api/session` - session show
* `DELETE /api/session` - log out

### categories
* `GET /api/categories/:id` - category show page with stories
* `GET /api/categories` - show all the categories

### stories
* `GET /api/stories` - show the all the stories
* `GET /api/stories/:id` - show the story, and it's likes
* `POST /api/story` - publish a story
* `PATCH /api/stories/:id` - edit a journal (only author could edit)
* `DELETE /api/stories/:id` - remove a journal (only author could delete)

### likes
* `POST /api/likes` - like an story
* `DELETE /api/likes/:id` - unlike an story



