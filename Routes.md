### Front-End Routes:
* `/ =>` Home page / Feed
* `/user/:username` => User profile page
* `/signup` => Sign Up
* `/login` => Log In
* `/question/:id` => Question page

### Back-End Routes
```
 Api
   - User [:create, :destroy, :index, :show]
   - Question [:create, :destroy, :edit, :index, :show]
   - Comment [:create, :destroy, :edit, :index, :show]
   - Answer [:create, :destroy, :edit, :index, :show]
```