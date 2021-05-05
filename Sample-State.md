```js

{
    entities: {
        users: {
            1: {
                id: 1,
                email: "samanthalillydesign@gmail.com",
                firstName: "Samantha",
                lastName: "Lilly"
            },   
            2: {
                id: 1,
                email: "abrewer@gmail.com",
                firstName: "Alix",
                lastName: "Brewer"
            },
        },
        addresses: {
            1: {
                id: 1,
                userId: 1,
                firstName: "Samantha",
                lastName: "Lilly",
                company: "",
                streetNumber: "896",
                streetAddressLine1: "New York Avenue",
                streetAddressLine2: "",
                city: "Brooklyn",
                state: "NY",
                zipCode: "11206",
                phoneNumber: "3043954211",
                country: "USA"
            },
            2: {
                id: 2,
                userId: 2,
                firstName: "Alix",
                lastName: "Brewer",
                company: "",
                streetNumber: "4",
                streetAddressLine1: "Cottage St",
                streetAddressLine2: "",
                city: "Asheville",
                state: "NC",
                zipCode: "28804",
                phoneNumber: "3043954211",
                country: "USA"
            },
        },
        products: {
            1: {
                id: 1,
                category: "plants",
                price: 55.00,
            },
            2: {
                id: 2,
                category: "planters",
                price: 139.00,
            },
        },
        plants: {
            1: {
                id: 1,
                productId: 1,
                name: "sansevieria laurentii",
                type: "sansevieria",
                size: "medium",
                light: "low-light",
                careLevel: "beginners",
                benefits: "air-purifying",
                overview: "Sansevieria is a genus of about 70 species of flowering plants native to Africa, Madagascar and southern Asia.",
                care: "easy, low humidity"
            },
            2: {
                id: 2,
                productId: 9,
                name: "monstera deliciosa",
                type: "monstera",
                size: "large",
                light: "medium-light",
                care_level: "beginners",
                benefits: "air-purifying",
                overview: "Monstera Deliciosa is native to the rain forests of Mexico and Central America.",
                care: "Monstera prefer soil that is consistently moist with a dry out period between waterings."
            },
        },
        planters: {
            1: {
                id: 2,
                productId: 4,
                name: "Wythe 40 Large Planter",
                size: "large",
                color: "white",
                material: "fiberstone",
                overview: "The Wythe is a softer take on the ever-popular cylindrical vessel with a rounded bottom.",
                details: 'Recommended for plants in a 14" grow pot.',
                dimensions: 'Measures 15.7" Wide x 15.7" High. Inside Diameter is 13.7".'
            },
            2: {
                id: 3,
                productId: 8,
                name: "Sutton 15 Self Watering Pot",
                size: "medium",
                color: "terracotta",
                material: "ceramic",
                overview: "The Sutton Self-Watering Planter is a Greenery staff favorite thanks to its versatile charm and pleasing proportions designed specifically for trailing and cascading plants.",
                details: "Each planter includes aeration stones and a sub-irrigation insert.",
                dimensions: 'Measures 6" Wide x 4 3/4" High. Inside Diameter is 5".',
            },
        },
        accessories: {
            1: {
                id: 20,
                productId: 15,
                name: "Watering Globe",
                overview: "Watering globes help keep moisture levels of potted plants consistent.",
                details: "Handblown glass",
                dimensions: '10" x 3"'
            },
            2: {
                id: 22,
                productId: 33,
                name: "Stainless Watering Can",
                overview: "Easy pour and perfect aim with this lightweight and sleek watering can.",
                details: "Made of stainless steel",
                dimensions: '14.2" x 5.2" x 6.9"'
            },
        },
        cart: {
            1: {
                id: 1,
                userId: 1,
                completed: false,
            },
            2: {
                id: 2,
                userId: 2,
                completed: true,
            },
        },
        cartItems: {
            1: {
                id: 2,
                cartId: 1,
                productId: 1,
                quantity: 1
            },
            2: {
                id: 3,
                cartId: 1,
                productId: 2,
                quantity: 1
            },
        },
        orders: {
            1: {
                id: 1,
                userId: 1,
                cartId: 1
            },
            2: {
                id: 2,
                userId: 1,
                cartId: 4
            },
        },
        blog: {
            1: {
                id: 1,
                userId: 1,
                title: "plant paradise",
                body: "check out this beautiful space"
            },
            2: {
                id: 1,
                userId: 2,
                title: "cacti",
                body: "look what happened to my cactus"
            },
        },
        comments: {
            1: {
                id: 1,
                blogId: 1,
                userId: 2,
                body: "looks so cozy!!!"
            },
            2: {
                id: 2,
                blogId: 2,
                userId: 1,
                body: "thats wild, how did that happen?!"
            },
        },
        contacts: {
            1: {
                id: 1,
                name_company: "Green Gardens",
                email: "greeng@gmail.com",
                phoneNumber: "9167829002",
                reference: "yelp",
                body: "I saw you on yelp and would love if you could decorate our office."
            }
            2: {
                id: 2,
                nameCompany: "Rene Norman",
                email: "rnorman@gmail.com",
                phoneNumber: "3043829855",
                reference: "other",
                body: "How do I keep my monstera alive? It doesn't seem to be healthy."
            },
        },
    },
    ui: {
        loading: true/false,
    },
    session: {
        currentUserId: 1,
        currentCartId: 1
    },
    errors: {
        signUp: ["Email or name invalid for signup"],
        login: ["Email address or password invalid"],
        contact: ["Must fill in all forms"],
        delivery: ["Out of local range for delivery"],
        addItem: ["Item is out of stock"]
    },
}

```