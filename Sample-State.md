```js
{
entities: {
    users: {
        1: {
            id: 1,
            email: "useroneapple@gmail.com",
            first_name: "Apple",
            last_name: "Red"
        },
        2:{
            id: 2,
            email: "usertwobanana@gmail.com",
            first_name: "Banana",
            last_name: "Yellow"
        }
    },
    trails: {
        11: {
            id: 11,
            name: "good trail",
            detail: "this is a good trail",
            state: "CA",
            city: "San Diego",
            photo_id: 21,
            park_id: 31
        },
        12: {
            id: 12,
            name: "another trail",
            detail: "this is another trail",
            state: "CA",
            city: "San Marcos",
            photo_id: 22,
            park_id: 32
        }
    },
    photos: {
        21: {
            id: 21,
            trail_id: 11,
            photo: "sample_photo21.png"
        },
        22: {
            id: 22,
            trail_id: 12,
            photo: "sample_photo22.png"
        }
    },
    parks: {
        31:{
            id: 31,
            name: "sample_park31",
            contact: "123-456-7890",
            detail: "this is sample park 31",
            state: "CA",
            city: "San Jose",
            trail_id: 11
        },
        32:{
            id: 32,
            name: "sample_park32",
            contact: "987-654-3210",
            detail: "this is sample park 32",
            state: "CA",
            city: "San Barbera",
            trail_id: 12
        }
    },
    reviews: {
        41: {
            id: 41,
            user_id: 1,
            trail_id: 11,
            review: "this is sample review 41"
        },
        42: {
            id: 42,
            user_id: 2,
            trail_id: 12,
            review: "this is sample review 42"
        }
    }
},
session: {
    currentUser: 1
},
ui: {
    modalOpen: true
},
errors: {
    userErrors: ["Incorrect username or password" ],
    sessionErrors: ["Password length minimum is 6 characters"],
    postErrors: ["Invaild post"]
}
}

