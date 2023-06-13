```js
{
    entities: {
        users: {
            1: {
                id: 1,
                first_name: "John",
                last_name_initial: "D",
                email: "johndoe@example.com"
            },
            2: {
                id: 2,
                first_name: "Jane",
                last_name_initial: "D",
                email: "janedoe@example.com"
            }
        },
        businesses: {
            1: {
                id: 1,
                name: "Italian Place",
                address: "123 Main St, San Francisco, CA",
                latitude: 37.7749,
                longitude: 122.4194,
                category: "Italian",
                reviews: 1
            },
            2: {
                id: 2,
                name: "Sushi Place",
                address: "456 Ocean Ave, San Francisco, CA",
                latitude: 37.7750,
                longitude: 122.4195,
                category: "Japanese",
                reviews: 2
            }
        },
        reviews: {
            1: {
                id: 1,
                body: "Great food!",
                rating: 5,
                user_id: 1,
                business_id: 1,
            },
            2: {
                id: 2,
                body: "Some decent Sushi.",
                rating: 3,
                user_id: 2,
                business_id: 2,
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        businessForm: ["Name cannot be blank"],
    },
    session: { currentUserId: 1 }
}
```