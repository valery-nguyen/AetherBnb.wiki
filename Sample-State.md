
```
{
  entities: {
    spots: {
      0: {
        id: 0,
        host_id: 5,
        name: "Juicebox",
        description: "It's a big juicebox with a mattress in it",
        img_url: "http://image.jpg",
        lng: 3.00184,
        lat: 15.28304,
        street_address: "2947 Rodeo Dr",
        city: "Los Angeles",
        state: "CA",
        zip: 90018,
        price: 400.00,
        occupancy: 3,
        date: 04282019
       }
    },
    users: {
      7: {
        id: 7,
        handle: “jesse”, 
        description: "he's cool as beans"  
      },
    }
  },
    bookings: {
      0: {
        id: 0,
	user_id: 3,
        spot_id: 9,
        start_date: 5/2/2019,
        end_date: 6/3/2019,
        date: 4/7/2019
      },
    },
    messages: {
      1: {
        id: 1,
	sender_id: 3,
        receiver_id: 6,
        body: “cool beans”,
        title: "re: beans",
        date: 4/7/2019
      },
    },
    reviews: {
      9: {
        id: 9,
	user_id: 3,
        spot_id: 1,
        rating: 5,
        body: “cool beans”,
        title: "re: beans",
        date: 4/7/2019
      },
    },

  ui: {
    loading: true/false,
    active_search {
      active: true,
      start_date: 5/23/19,
      end_date: 5/26/19,
      guest_count: 2,
      price_min: 100,
      price_max: 200
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
    booking: ["That spot is unavailable for that date range"],
    reviews: ["Title field is required"],
    messages: ["Body is required"],
    signup: ["Email is invalid"]
  },
  session: { currentUserId: 1 }
}
```
