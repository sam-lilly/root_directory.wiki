## frontend routes

- Root
  - App
    - NavBar
      - Home `/`
      - ShopNyc
      - PlantCare
      - Info
      - Login (if logged out)
      - Logout (if logged in)
      - ShoppingCart
    - [ Main Component ]
      - Collections `/collections`
        - AllPlants `/collections/plants`
          - Product `/collections/plants/:id`
        - AllPots `/collections/planters`
          - Product `/collections/planters/:id`
        - AllAccessories `/collections/accessories`
          - Product `/collections/accessories/:id`
      - Blogs `/blogs`
        - AllPosts `/blogs`
          - Post `/blogs/:post.title`
      - PlantCare `/plantcare`
        - AllPlants `/plantcare`
          - Plant `/plantcare/:plant.name`
      - Account (if logged in) `/account`
          - Addresses `account/addresses`
          - Orders `account/orders`
      - Cart `/cart`
      - Contact `/contact`
    - EmailSignUp
    - FooterNav
      - FooterLinks
    - Footer


* only difference for logged in/ logged out users is when checking out and in account page




## modal

search bar for anything on the site