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
  - Session Form
- `/signup`
  - Session Form

## either
- `/`
  - splash page with featured products
- `/products`
  - full list of products
- `/products/:id`
  - show page for product

## If logged in
- `/cart`
  - List of items in cart of the user
- `/review/new`
  - New Review form
- `/review/:id/edit`
  - Edit Review form
