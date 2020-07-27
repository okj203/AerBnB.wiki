```{
  entities: {
    users: {
      10: {
        id: 10,
        username: "user10",
        email: "",
        first_name: "Lucy",
        last_name: "Jung",
        birthday: 00-00-0000,
        password_digest: "",
        session_token: ""
      }
      11: {
        id: 11,
        username: "user11",
        email: "",
        first_name: "Wei",
        last_name: "Liu",
        birthday: 00-00-0000,
        password_digest: "",
        session_token: ""
      }
      12: {
        id: 12,
        username: "user12",
        email: "",
        first_name: "Cathy",
        last_name: "Jung",
        birthday: 00-00-0000,
        password_digest: "",
        session_token: ""
      }
    }

    spots: {
      1: {
        id: 1,
        spot_name: "A",
        location: "New York, US",
        owner_id: 10
      }
      2: {
        id: 2,
        spot_name: "B",
        location: "Seoul, Korea",
        owner_id: 11
      }
      3: {
        id: 3,
        spot_name: "C",
        location: "Beijing, China",
        owner_id: 12
      }
    }

    bookings: {
      1: {
        id: 1,
        spot_id: 1,
        user_id: 10,
        check_in: 00-00-0000,
        check_out: 00-00-0000,
        edit: 00-00-0000,
        cancel: false
      }

      2: {
        id: 2,
        spot_id: 2,
        user_id: 11,
        check_in: 00-00-0000,
        check_out: 00-00-0000,
        edit: 00-00-0000,
        cancel: false
      }

      3: {
        id: 3,
        spot_id: 3,
        user_id: 12,
        check_in: 00-00-0000,
        check_out: 00-00-0000,
        edit: 00-00-0000,
        cancel: false
      }
    }

    reviews: {
      1: {
        id: 1,
        author_id: 10,
        spot_id: 1,
        body: ""
      }

      2: {
        id: 2,
        author_id: 11,
        spot_id: 2,
        body: ""
      }

      3: {
        id: 3,
        author_id: 12,
        spot_id: 3,
        body: ""
      }
    }

    session: { currentUserId: 10 }

    errors: {
      login: ["Incorrect username/password"],
      reviewForm: ["Review body cannot be blank"]
    }
  }
}
