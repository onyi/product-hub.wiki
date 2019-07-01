```
{
  entitites: {
    users: {
      88: {
        id: 88,
        username: "hellothere",
        email: "hello@world.net",
        productIds: [1,2],
        upvoteProducts: []
      },
      101: {
        id: 101,
        username: "i_am_groot",
        email: "hello@groot.starlord",
        productIds: [],
        upvoteProducts: [1,2]
      }
    },
    products: {
      1: {
        id: 1,
        title: "Spotify",
        header: "A must have app to fullfill your music need",
        description: "Product description content should goes here... Not filling up the entire thing",
        comments: [1]
        upvotes: 123,

      },
      2: {
        titie: "Slack",
        header: "Well, you know what this is already, a creativity tool",
        description: "Product description content should goes here... Not filling up the entire thing",
        comments: [2,6]
        upvotes: 666,
      }
    },
    ProductComments: {
      1: {
        body: "helloworld",
        authorId: 88,
        productId: 1
      },
      2: {
        body: "This is a comment",
        author: 101
      },
      6 : {
        body: "This is a sentence, just an example",
        author: 101
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid credentials!"],
    upvoteOwnerPost: ["You cannot upvote your own product post!"],
    

  },
  session: {
    currentUserId: 88
  }

}

```