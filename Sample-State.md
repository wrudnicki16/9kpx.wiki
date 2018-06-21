```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "wyattrud",
        image_url: "image_url.jpg",
        following_ids: [1,2],
        followed_by_ids: [3,4],
        affection: 22
      }
    }
    photos: {
      1: {
        id: 1,
        user_id: 3,
        likes: 9,
        url: "cool_image_url.jpg",
        title: "Cool Title",
        description: "This is way cool",
        current_user_likes: "true"
      },
      2: {
        ...
      }
    }
  }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    photoForm: ["Photo title cannot be blank"]
  },
  session: {
    id: 22,
    username: "guest",
    img_url: "same_cool_image.jpg"
  }
  
}
```