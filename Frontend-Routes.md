## Frontend Routes for Petsagram
	 
### Landing page(only not logged in)
 - “/”
   - GET “/”
   - GET “/sign-up”
   - GET “/login”
   - GET “/brews/:id”
   - GET “/search”

### Signup
 - “/sign-up”
   - GET “/”
   - GET “/login”

### Login
 - “/login”
   - GET “/”
   - GET “/sign-up”

### Nav (Not logged in)
 - GET “/”
 - GET “/sign-up”
 - GET “/login”
 - GET “/search”

### Nav (Logged in)
 - GET “/”
 - GET “/profiles/reviews"
 - GET “/search”

### Home
 - “/”
   - GET “/”
  
   - GET “/profile/:user_id"

### Profile Page
 - "/profile/:user_id"
   - GET "/"

### 404 Page
 - “/404-notfound”
   - GET “/404-notfound”