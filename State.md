```js.{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'tucker roo',
                email: 'tuckeroo@gmail.com',
                reviews: [1,2,3]
            }

            2: {
                id: 2,
                username: 'buttercup',
                email: 'buttercup@butter.com',
                reviews: [1,2,3]
            }
        }

        products: {
            1: {
                id: 1,
                type: 'shorts',
                name: 'T.H.E Short',
                description: 'We engineered these lightweight shorts with a split hem and smooth waistband for agility',
                size: 'S',
                details: 'Sweat-Wicking, Mesh Fabric',
                price: $88,
            }

            2: {
                id: 40,
                type: 'shirt', 
                name: 'Metal Vent Tech Short Sleeve 2.0',
                description: 'The ultimate technical training tee—built to perform sweat after sweat.',
                size: 'S',
                details: 'No-Chafe, Seamless Construction',
                price: $78
            }
        }

        shopping cart: {
            1: {
                id: 1,
                productId: 2,
                userId: 2,
                quantity: 1,
            }

            2: {
                id: 2,
                productId: 3,
                userId: 1,
                quantity: 3
            }
        }

        reviews: {
            1: {
                id: 1,
                userId: 1,
                productId: 2,
                body: 'The best shorts ever',
                rating: 5
            }

            2: {
                id: 2,
                user_id: 3,
                product_id: 40,
                body: 'The best workout shirt,
                rating: 5
            }
        }
    }

    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        chirpForm: ["Chirp body cannot be blank"],
    },
    session: { currentUserId: 25 }
}```