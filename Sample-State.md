```js
{
  entities: {
    customers: {
      1: {
        id: 1,
        email: "maya@aa.io",
        firstName: "Maya",
        lastName: "Freeman"
        birthday: "09/05/1980"
        reviewIds: [3, 8],
        likesIds: [5,6,7]
      },
      2: {
        id: 2,
        username: "toyin@aa.io",
        firstName: "Toyin",
        lastName: "Adeyemi"
        birthday: "04/19/1970"
        reviewIds: [2, 4],
      }
    },
    products: {
      1: {
        id: 1,
        title: "little blue dress",
        designerId: 78,
        description: "move over black dress there's a new lbd in town",
        imageUrl: "www.runway.dress"
        categoryId: [1,2],
        season: year-round,
        occasion: [date, wedding],
        price: 30,
        color: blue,
        formality: formal,
        weather: warm,
        bodyType: [round, tall, etc],
        sleeves: none,
        length: midi,
      },
    },
    category: {
      1: {
        id: 1,
        category: "dress"
      },
    },
    items: {
      1: {
        id: 1,
        size: 1,
        qty: 10,
        product_id: 1,
      },
      2: {
        id: 2,
        size: 14,
        qty: 10,
        product_id: 1,
      },
      2: {
        id: 3,
        size: 6,
        qty: 10,
        product_id: 2,
      }
    },
    rentalsShoppingCart: {
      1: {
        id: 1,
        customerId: 1,
        productId: 21,
        startDate: "09/15/2019"
      },
      2: {
        id: 2,
        customerId: 1,
        productId: 46,
        startDate: "09/15/2019"
      }
    },
    reviews: {
      1: {
        id: 1,
        productId: 77
        body: "love this off the shoulder evening gown",
        customerId: 1,
      },
      2: {
        id: 1,
        productId: 77,
        body: "jumpsuits are  in",
        customerId: 1,
      },
      3: {
        id: 3,
        productId: 77,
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
    wishlist: {
      1: {
        title: 'Work'
        id: 1,
        productId: 3
        customerId: 1,
      },
      2: {
        title: 'Summer'
        id: 1,
        productId: 3
        customerId: 1,
        },
      }
    designers: {
      20: {
        designerName: "J Crew"
      },
      21: {
        designerName: "Isiko Wear"
      },
        designerName: "Ted Baker"
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```