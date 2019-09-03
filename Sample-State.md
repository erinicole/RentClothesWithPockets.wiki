```js
{
  entities: {
    customers: {
      1: {
        id: 1,
        email: "maya@aa.io",
        first_name: "Maya",
        last_name: "Freeman"
        birthday: "09/05/1980"
        reviewIds: [3, 8],
        likesIds: [5,6,7]
      },
      2: {
        id: 2,
        username: "toyin@aa.io",
        first_name: "Toyin",
        last_name: "Adeyemi"
        birthday: "04/19/1970"
        reviewIds: [2, 4],
      }
    },
    products: {
      1: {
        id: 1,
        title: "little blue dress",
        designer_id: 78,
        description: "move over black dress there's a new lbd in town"
        image: www.url.here,
        category: [party,  work],
        season: year-round,
        occasion: [date, wedding],
        price: 30,
        color: blue,
        formality: formal,
        weather: warm,
        body-type: [round, tall, etc],
        sleeves: none,
        length: midi,
      },
    },
    rentals/shopping_cart: {
      1: {
        id: 1,
        customer_id: 1,
        product_id: [21,33,46],
        start_date: 09/15/2019"
      }
    },
    reviews: {
      1: {
        id: 1,
        product_id: 77
        body: "love this off the shoulder evening gown",
        customerId: 1,
      },
      2: {
        id: 1,
        product_id: 77,
        body: "jumpsuits are  in",
        customerId: 1,
      },
      3: {
        id: 3,
        product_id: 77,
        body: "the color was different than online but still  nice",
        customerId:2,
      }
    },
    productLikes: {
      7: {
        customerId: 1,
        productId: 77,
      },
      8: {
        customerId: 1,
        productId:58,
      },
      9: {
        customerId: 2,
        productId: 90,
      },
    }
    designers: {
      20: {
        designer_name: "J Crew"
      },
      21: {
        designer_name: "Isiko Wear"
      },
        designer_name: "Ted Baker"
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```