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
        first_name: "Matt",    
        last_name: "Teh",
        email: "email@email.com",
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 2,
           productId: 1
        }
    },
    comments: {
           id: 1,
           userId: 2,
           productId: 1
        }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
