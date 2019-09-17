```js
{
  entities: {
    customers: {
      1: {
        id: 1,
        email: "maya@aa.io",
        firstName: "Maya",
        passwordDigest: 123456,
        sessionToken: 123456,
        lastName: "Freeman",
        birthday: "09/05/1980",
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      },
      2: {
        id: 2,
        email: "toyin@aa.io",
        passwordDigest: 123456,
        sessionToken: 123456,
        firstName: "Toyin",
        lastName: "Adeyemi"
        birthday: "04/19/1970",
        zipCode: 94541,
        phoneNumber: 2096785555,
        height: '5 6',
        weight: 140,
        bustSize: '45B',
        bodyType: 'Apple',
        jeanSize: 28,
        dressSize: 6
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      }
    },
    products: {
      1: {
        id: 1,
        title: "little blue dress",
        designerId: 78,
        category_id: 4,
        stylist_notes: ‘A textured wool-blend trench coat featuring a notched collar...',
        product_details: ‘60% rayon, 40% wool. Hand wash cold...',
        style_and_fit:‘Model is 5 ft 9 inches and wearing a Small’, 
        season: 'year-round',
        occasion: [date, wedding],
        price: 30,
        color: 'blue',
        formality: 'formal',
        weather: 'warm',
        bodyType: [round, tall, apple],
        sleeves: 'none',
        length: 'midi',
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      },
    },
    categories: {
      1: {
        id: 1,
        name: "dress"
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      },
    },
    items: {
      1: {
        id: 1,
        productId: 56,
        size: 8,
        qty: 10,
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      },
      2: {
        id: 2,
        productId: 56,
        size: 0,
        qty: 10,
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      },
      3: {
        id: 3,
        productId: 19,
        size: 4,
        qty: 6,
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      }
    },
    ShoppingCart: {
      1: {
        id: 1,
        customerId: 1,
        productId: 21,
        startDate: "09/15/2019",
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      },
      2: {
        id: 2,
        customerId: 1,
        productId: 46,
        startDate: "09/15/2019",
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      }
    },
    reviews: {
      1: {
        id: 1,
        customerId: 1,
        productId: 77,
        body: "love this off the shoulder evening gown",
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      },
      2: {
        id: 2,
        customerId: 1,
        productId: 40,
        body: "jumpsuits are in",
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      },
      3: {
        id: 3,
        customerId: 2,
        productId: 77,
        body: "the color was different than online but still  nice",
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      }
    },
    shortlists: {
      1: {
        id: 1,
        customerId: 1,
        shortlistItemId: 3,
        title: 'Work',
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      },
      2: {
        id: 1,
        customerId: 1,
        shortlistItemId: 4
        title: 'Summer',
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
        },
      },
    shortlistItems: {
      7: {
        id: 7,
        shortlistId: 1,
        productId: 77,
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      },
      8: {
        id: 8,
        shortlistId: 1,
        productId:58,
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      },
      9: {
        id: 9,
        shortlistId:2,
        productId: 90,
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      },
    },
    designers: {
      20: {
        id: 20,
        designerName: "J Crew",
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
      },
      21: {
        id: 21,
        designerName: "Isiko Wear",
        createdAt: 9/9/9,
        updatedAt: 10/10/10 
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