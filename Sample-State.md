```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "email@email.com",
        username: "username",
      },
      2: {
        id: 2,
        email: "email2@email.com",
        username: "username2",
      },
      3: {
        id: 3,
        body: "bluebirds are more like fruit",
        authorId: 11,
      }
    },
    carts: {
      1: {
        id: 1,
        userId: 3,       
      },
      2: {
        id: 2,
        userId: 1, 
      }
    },
    ratings: {
        1: {
           id: 1,
           rating: 4.5,
           body: "Full bodied. Blackberry cassis plum. Oak. Wood smoke.",
           userId: 2,
           wineId: 1,
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```