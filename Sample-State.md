```javascript
{
  entities: {
    businesses: {
      1: {
        id: 1,
        business_name: "McDonalds",
        user_id: 11,
      },
      2: {
        id: 2,
        business_name: "Burger King",
        user_id: 25,
      },
      3: {
        id: 3,
        business_name: "Cheeseboard",
        user_id: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "Mortons_Kosher_Salt",
        owned_business: [1],        
      },
      25: {
        id: 25,
        username: "McCormiks_Black_Pepper",
      }
    },
 
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Wrong Login Credentials"],
    reviewsForm: ["Reviews must have a body"],
  },
  session: { currentUserId: 22 }
}
```