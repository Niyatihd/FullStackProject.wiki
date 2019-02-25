```js
{ entities: {
    users: {
        2: {
            id: 2,
            username: "luna_lovegood",
            email: "llovegood@hogwarts.com"
        },
        15: {
            id: 15,
            username: "neville_longbottom",
            email: "llongbottom@hogwarts.com"
        }
    },
    projects: {
        1: {
            id: 1,
            authorId: 2,
            name: "poly juice potion",
            type: "potion",

        },
        2: {
            id: 2,
            writerId: 15,
            name: "petronus charm",
            type: "spell",
            imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
            videoUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
        }
    },
    comments: {
        40: {
            id: 40,
            body: "Thanks for tutorial on petronus charm, it was ver helpful",
            authorId: 10,
            projectId: 2,
        },
        44: {
            id: 44,
            body: "Where can we get teatree oil to make poly juice potion?",
            authorId: 17,
            projectId: 1,
        }
    },
    follows: {
        1: {
            id: 1,
            authorId: 5,
            projectId: 2,
        },
        2: {
            id: 2,
            authorId: 18,
            projectId: 1,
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
    userErrors: [],
    sessionErrors: [],
    postErrors: []
 }
}
```


