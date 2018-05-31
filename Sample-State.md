# Met Sample State

```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Sauron",
        image_url: "middle-earth/users/sauron.jpg",
        spots: [1, 2],
        bookings: [13], 
        reviews: [4]
      },
      2: {
        id: 2,
        username: "Gandalf",
        image_url: "middle-earth/users/gandalf.jpg",
        spots: [],
        bookings: [4, 5, 6, 25],
        reviews: [21, 35, 90]
      } 
    },
    spots: {
      1: {
        id: 1,
        name: "Mount Doom",
        image_url: "middle-earth/spots/mount_doom.jpg",
        location: "Mordor",
        type: "volcano",
        size: 666,
        price: 1000000,
        description: "Orodruin, Amon Amarth, the Fiery Mountain",
        owner_id: 1,
        rating: 4.2
      },
      30: {
        id: 2,
        name: "Shire",
        image_url: "middle-earth/spots/shire.jpg",
        location: "Eriador",
        type: "village",
        size: 20,
        price: 500,
        description: "A must-visit to Hobbiton",
        owner_id: 17,
        rating: 4.8
      }
    },
    reviews: {
      1: {
        id: 1,
        rating: 4,
        body: "It's too hot here, should've bought more water!"
        reviwer_id: 7,
        spot_id: 1
      },
      2: {
        id: 2,
        rating: 5,
        body: "Beautiful and idyllic place, people are friendly."
        reviwer_id: 23,
        spot_id: 2
      }
    },
    bookings: {
      1: {
        id: 1,
        begin_date: 2018-07-04,
        end_date: 2018-07-07,
        guests: 2, 
        booker_id: 3,
        spot_id: 1
      },
      2: {
        id: 2,
        begin_date: 2018-12-01,
        end_date: 2019-01-01,
        guests: 1000, 
        booker_id: 1,
        spot_id: 3
      },
    }
  },
  ui: {
    loading: true/false,
    mobile: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    bookingForm: ["Start date cannot be blank"]
  },
  session: { currentUserId: 25 }
}
```