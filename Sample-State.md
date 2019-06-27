```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'joe bumbaca',
        review_ids: [1, 4]
      },
      5: {
        id: 5,
        username: 'giancarlo suds',
        review_ids: [2]
      },
      8: {
        id: 8,
        username: 'michelle wilber',
        review_ids: [3]
      }
    },
    beers: {
      7: {
        id: 7,
        name: "Ballast Point Sculpin",
        style: "IPA",
        abv: 7,
        avg_rating: 5,
        description: "Hints of bright apricot, peach, mango and lemon.",
        review_ids: [1]
      }
      12: {
        id: 12,
        name: "Budweiser",
        style: "American Lager",
        abv: 4,
        avg_rating: 2.0,
        description: "Fizzy yellow beer.",
        review_ids: [2, 4]
      }
      15: {
        id: 15,
        name: "Old Rasputin",
        style: "Imperial Russian Stout",
        abv: 9,
        avg_rating: 4,
        description: "Viscous, heavy, high in alcohol.",
        review_ids: [3]
      }
    },
    reviews: {
      1: {
        id: 1,
        beer_id: 7,
        reviewer_id: 1,
        body: "Classic west coast style IPA!",
        rating: 5
      }
      2: {
        id: 2,
        beer_id: 12,
        reviewer_id: 5,
        body: "It will do in a pinch. . . ",
        rating: 3
      }
      3: {
        id: 3,
        beer_id: 15
        reviewer_id: 8
        body: "Like drinking alcoholic motor oil.",
        rating: 4
      }
      4: {
        id: 4,
        beer_id: 12,
        reviewer_id: 1
        body: "Nope, not ever again. . . ",
        rating: 1
      }
    },
    toasts: {
      1: {
        id: 1,
        review_id: 1,
        toaster_id: 8
      }
      2: {
        id: 2,
        review_id: 3,
        toaster_id: 1
      }
      3: {
        id: 3,
        review_id: 3,
        toaster_id: 5
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid login credentials"],
    reviewForm: ["Review rating cannot be blank"]
  },
  session: {
    currentUserId: 1
  }
}
```