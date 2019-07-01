```
{
  entitites: {
    users: {
      88: {
        id: 88,
        username: "hellothere",
        email: "hello@world.net"
      },
      101: {
        id: 101,
        username: "i_am_groot",
        email: "groot@galaxy.guardian"
      }
    },
    products: {
      1: {
        id: 1,
        title: "Spotify",
        header: "A must have app to fullfill your music need",
        description: "Sportify is a music app to allow user stream music without downloading the file. Wide selection of musics available.",
        upvotes: 123,

      },
      2: {
        id: 2,
        title: "Slack",
        header: "A creativity tool for multiple purposes",
        description: "Office creativity tool to boost production. A handy real-time chat app to fit the need of various situation.",
        upvotes: 666,
      }
    },
    productComments: {
      1: {
        id: 1,
        body: "hello, world!",
        authorId: 88,
        productId: 1
      },
      2: {
        id: 2,
        body: "This is a comment",
        authorId: 101
      },
      3: {
        id: 3,
        body: "Great product! Great idea! This is an example for replying a reply",
        authorId: 88,
        parent_comment_id: 2
      }, 
      6 : {
        id: 6,
        body: "This is a sentence, just an example",
        authorId: 101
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