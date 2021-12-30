## Organization for Frontend Components:
- Root
  - App
    - `Nav Bar`
      - `Search Bar`
      - `Log in / Current User`
      - `Cart`
    - [Main Component]

## If not logged in
- `/login`
  - LoginForm
- `/signup`
  - SignupForm

## either
- `/`
  - NavBar
  - FeaturedProducts
- `/products`
  - ProductIndex
- `/products/:id`
  - ProductIndexItem

## If logged in
- `/cart`
  - CartIndex
  - CartIndexItem
- `/review/new`
  - ReviewForm
- `/review/:id/edit`
  - ReviewForm
