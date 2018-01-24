```users: {
  1: {
    username: 'Dylan',
    id: 1,
    favorites: [1, 3],
    reservations: [1, 4, 5],
    reviews: [2]
  },
  2: {
    username: 'Emma',
    id: 2,
    favorites: [2],
    reservations: [2, 3],
    reviews: [1]
  }
},

restaurants: {
  1: {
    name: 'Davis Sushi',
    id: 1,
    reservations: [1, 3],
    reviews: [1]
  },
  2: {
    name: 'Burgers and Brew',
    id: 2,
    reservations: [2, 4],
    reviews: [2]
  },
  3: {
    name: 'Mikuni',
    id: 3,
    reservations: [5],
    reviews: []
  }
}
reservations: {
  1: {
    id: 1,
    user_id: 1,
    restaurant_id: 1,
    review_id: 2,
    past: true
  },
  2: {
    id: 2,
    user_id: 2,
    restaurant_id: 2,
    review_id: 1,
    past: true
  },
  3: {
    id: 3,
    user_id: 2,
    restaurant_id: 2,
    review_id: nil,
    past: false
  },
  4: {
    id: 4,
    user_id: 1,
    restaurant_id: 2,
    review_id: nil,
    past: true
  },
  5: {
    id: 5,
    user_id: 5,
    restaurant_id: 3,
    review_id: nil,
    past: false
  }
},
reviews: {
  1: {
    id: 1,
    user_id: 2,
    restaurant_id: 2,
    title: "Great Veggie Burger!",
    body: "The veggie burgers here are great."
  },
  2: {
    id: 2,
    user_id: 1,
    restaurant_id: 1,
    title: "Great sushi!",
    body: "All you can eat sushi for a great price!"
  }
}```