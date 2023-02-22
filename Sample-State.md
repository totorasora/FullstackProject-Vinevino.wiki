```js
{
  entities: {
    ratings: {
      1: {
         id: 1,
         rating: 4.5,
         body: "Full bodied. Blackberry cassis plum. Oak. Wood smoke.",
         userId: 2,
         wineId: 1
      },
      2: {
         id: 2,
         rating: 4.0,
         body: "Aromatic. Notes of dark fruit, black cherry, cassis, chocolate, vanilla, oak.",
         userId: 1,
         wineId: 5
      }
    },
    wines: {
      1: {
         id: 1,
         name: "Opus One 2010",
         type: "Red",
         grape: "Cabernet Sauvignon"
         region: "California",
         country: "USA",
         price: 899.99,
         year: 2010,
         image: "image_url",
         winery: "Opus One",
         bold: 5,
         tannic: 3,
         sweet: 1,
         acidic: 4
      }
    },
    cartWines: {
       1: {
         id: 1,
         userId: 3,
         wineId: 3,
         quantity: 1,
         price: 35.55       
       },
       2: {
         id: 2,
         userId: 1,
         wineId: 2,
         quantity: 1,
         price: 24       
       }
     },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
    ratingForm: ["Rating score cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```