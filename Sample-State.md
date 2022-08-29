```javascript
{
  entities: {
    products: {
      1: {
        id: 1,
        name: 'Tofu60',
        price: '159',
        color: 'black',
        material: 'aluminum',
        specs:'...',
      }
    },
    users: {
      1: {
        id: 1,
        firstname: "Matt",    
        lastname: "Teh",
        email: "email@email.com",
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 2,
           chirpId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
