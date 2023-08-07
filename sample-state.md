```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "ella_123",
        name: "Ella",
      },
      2: {
        id: 2,
        username: "dina_",
        name: "Dina",
      },
      3: {
        id: 3,
        username: "jhonny",
        name: "Jhon",
      }
    },
    posts: {
      1: {
        id: 1,
        authorId: "1"
        caption: "Good Vibes"  
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
      2: {
        id: 2,
        authorId: "2"
        caption: "Take me back to this!!"
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
      3: {
        id: 3,
        authorId: "3"
        caption: "throwback"
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    likes: {
      1: {
        userId: 1,
        postId: 1,
      },
      2: {
        userId: 2,
        postId: 1,
      },
      3: {
        userId: 2,
        postId: 3,
      },
    },
    comments: {
      1: {
        comment: "best wishes!!"
        userId: 1,
        postId: 2,
      },
      2: {
        comment: "congrauglations"
        userId: 2,
        postId: 3,
      },
      3: {
        comment: "Looking great"
        userId: 3,
        postId: 1,
      },
    },
    followings: {
      1: {
        userId: 1,
        followingId: 1,
      },
      2: {
        userId: 2,
        followingId: 1,
      },
      3: {
        userId: 2,
        followingId: 3,
      },
    },

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    post: ["Post cannot be blank"],
    comment: ["Comment cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```