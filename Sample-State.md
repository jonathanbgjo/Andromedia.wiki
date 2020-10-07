```js
{
  entities: {
    Videos: {
      11: {
        id: 11,
        title: "blue_macaw",
	   uploader_id: 11,
	   videoUrl: “????”      
      },
      25: {
        id: 25,
        username: "blue_toucan",
	   uploader_id: 11,
        videoUrl: “???”
      }
    },
    Comments: {
      1: {
        id: 1,
        body: “FSP like blueberries",
        authorId: 11,
	   video_id: 25
      },
      2: {
        id: 2,
        body: “FSP also like blue potatoes",
        authorId: 25,
	   video_id, 25
      },
      3: {
        id: 3,
        body: “FSP are more like fruit",
        authorId: 11,
        video_id: 11
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",      
      },
      25: {
        id: 25,
        username: "blue_toucan",
      }
    },
    Likes: {
      11: {
        id: 11,
        liker_id: 11,
	   video_id: 25     
      },
      25: {
        id: 25,
        liker_id: 6,
	   video_id: 2     
      },
    },
  },
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    comment: [“Comment body cannot be blank"],
    video: [“Video Title/Url/ cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```
