# Met Sample State

```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Sauron",
        imageUrl: "middle-earth/users/sauron.jpg",
        spots: [1, 2],
        bookings: [13], 
        reviews: [4]
      },
      2: {
        id: 2,
        username: "Gandalf",
        imageUrl: "middle-earth/users/gandalf.jpg",
        spots: [],
        bookings: [4, 5, 6, 25],
        reviews: [21, 35, 90]
      } 
    },
    spots: {
      1: {
        id: 1,
        name: "Mount Doom",
        imageUrl: "middle-earth/spots/mount_doom.jpg",
        location: "Mordor",
        type: "volcano",
        size: 666,
        price: 1000000,
        description: "Orodruin, Amon Amarth, the Fiery Mountain",
        ownerId: 1
      },
      30: {
        id: 2,
        name: "Shire",
        imageUrl: "middle-earth/spots/shire.jpg",
        location: "Eriador",
        type: "village",
        size: 20,
        price: 500,
        description: "A must-visit to Hobbiton",
        ownerId: 17
      }
    },
    reviews: {
      1: {
        id: 1,
        rating: 4,
        body: "It's too hot here, should've bought more water!"
        reviwerId: 7,
        spotId: 1
      },
      2: {
        id: 2,
        rating: 5,
        body: "Beautiful and idyllic place, people are friendly."
        reviwerId: 23,
        spotId: 2
      }
    },
    bookings: {
      1: {
        id: 1,
        beginDate: 2018-07-04,
        endDate: 2018-07-07,
        guests: 2, 
        bookerId: 3,
        spotId: 1
      },
      2: {
        id: 2,
        beginDate: 2018-12-01,
        endDate: 2019-01-01,
        guests: 1000, 
        bookerId: 1,
        spotId: 3
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    bookingForm: ["Start date cannot be blank"]
  },
  session: { currentUserId: 25 }
}
```