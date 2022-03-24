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
	 
### Landing page(not logged in)
 - “/”
   - GET “/”
   - GET “/sign-up”
   - GET “/login”
   - GET “/brews/:id”
   - GET “/search”

### Landing page(logged in)
 - “/”
 - GET “/”
 - GET “/search”
 - GET “/brews/:id”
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


### Profile Page Nav
   - GET “/profiles/reviews”
   - GET “/profiles/images”
   - GET “/profiles/brews”

### 404 Page
 - “/404-notfound”
   - GET “/404-notfound”