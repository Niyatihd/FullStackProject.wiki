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
            writer_id: 2,
            name: "poly juice potion",
            type: "potion",

        },
        2: {
            id: 2,
            writer_id: 15,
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
            author_id: 10,
            project_id: 2,
        },
        44: {
            id: 44,
            body: "Where can we get teatree oil to make poly juice potion?",
            author_id: 17,
            project_id: 1,
        }
    },
    follows: {
        1: {
            id: 1,
            author_id: 5,
            project_id: 2,
        },
        2: {
            id: 2,
            author_id: 18,
            project_id: 1,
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


