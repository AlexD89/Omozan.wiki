# Sample State

```js
{
    entities: {
        users: {
            1: {
                id: 1,
                name: "John Doe",
                email: "jdoe@gmail.com"
            },
            2: {
                id: 2,
                name: "Sam Doe",
                email: "sdoe@gmail.com"
            }
        },
        products: {
            1: {
                id: 1,
                name: "2020 Apple MacBook Air",
                description: "2020 Apple MacBook Air",
                price: 899.99,
                avaregeScore: 4
            },
            2: {
                id: 2,
                name: "Dell XPS 13 9370",
                description: "Dell XPS 13 9370",
                price: 629.00,
                avaregeScore: 0
            },
            3: {
                id: 3,
                name: "Razer Blade 15",
                description: "Razer Blade 15",
                price: 2999.99,
                avaregeScore: 5
            }
        },
        cartItems: {
            1: {
                id: 1,
                productQty: 1,
                productId: 1,
                buyerId: 1

            },
            2: {
                id: 2,
                productQty: 1,
                productId: 3,
                buyerId: 2

            }
        },
        reviews: {
            1: {
                id: 1,
                title: "My first MacBook",
                body: "Its much better, than I thought it would be",
                score: 4,
                authorId: 1,
                productId: 1
            },
            2: {
                id: 2,
                title: "Best gaming laptop ever",
                body: "I am very happy with this purchase",
                score: 5,
                authorId: 2,
                productId: 3
            }
        }
    },
    session: {
        currentUserId: 1;
    },
    errors: {
        session: [],
        reviews: []
    },
    ui: {
        modal: true/false
    }
}

```