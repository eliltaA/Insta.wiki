```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "ella_123",
        name: "Ella",
        bio: "bla bla"
      },
      2: {
        id: 2,
        username: "dina_",
        name: "Dina",
        bio: "bio placeHolder"
      },
      3: {
        id: 3,
        username: "jhonny",
        name: "Jhon",
        bio: "bio placeHolder"
      }
    },
    posts: {
      1: {
        id: 1,
        authorId: "1"
        caption: "Good Vibes"  ,
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
      2: {
        id: 2,
        authorId: "2"
        caption: "Take me back!!",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
      3: {
        id: 3,
        authorId: "3"
        caption: "throwback",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    likes: {
      1: {
        userId: 1,
        commentId: 3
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
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 3 }
}
```