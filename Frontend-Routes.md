## Frontend Routes for Brew

### Nav (Not logged in)
 - GET “/”
 - GET “/sign-up”
 - GET “/login”
 - GET “/search”

### Nav (Logged in)
 - GET “/”
 - GET “/search”
 - GET “/brews/new”
 - GET “/profiles/reviews"

### Signup
 - “/sign-up”
   - GET “/”
   - GET “/login”

### Login
 - “/login”
   - GET “/”
   - GET “/sign-up”
	 
### Landing page
 - “/”
   - GET “/brews/:id”


### Brewery Page
 - “/brew/:id”
   - GET “/”
   - GET “/brews/:id/images”

### Image All Page
 - “/brew/:id/images”
   - GET “/”
   - GET “/brews/:id”

### Profile Page Nav(must be logged in)
   - GET “/profiles/reviews”
   - GET “/profiles/images”
   - GET “/profiles/brews”

### Search Page
 - “/search”
   - GET “/brews/:id”

### 404 Page
 - “/404-notfound”
   - GET “/404-notfound”