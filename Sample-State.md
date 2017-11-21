```
{
  entities:{
    pictures:{
      1:{
        id: 1,
        image_url: 'http://freepics.com/photos/ssf92942jhndh.jpg',
        owner_id: 2,
        project_id: 1,
        likes: 2456,
        tag_ids: [1,4,5,8,10],
        liked_by_current_user: true
      }
      2:{
        id: 2,
        image_url: 'http://freepics.com/photos/snob200332.jpg',
        owner_id: 2,
        project_id: 1,
        likes: 3455,
        tag_ids: [1,3,6],
        liked_by_current_user: false
      }
      3:{
        id:3,
        image_url: 'http://coolpics.com/setiso/psjjdjd00w2.jpg',
        owner_id: 1,
        project_id: 1,
        likes: 255,
        tag_ids: [1,6],
        liked_by_current_user: false
      }
    }
    users:{
      1:{
        id: 1,
        username: 'Racheal Luis'
        email:'lslls@kmail.com',
        image_url: 'http://pandapic.com/oskk/snsoabnd.jpg',
        designer: true,
        project_ids:[1,2]
      }
    }
    tags:{
      1: {
        id: 1, 
        name: 'Contemporary'
      }
      2: {
        id:2,
        name: 'Traditional'
      }
      3: {
        id: 3,
        name: 'Backplash'
      }
    }
    projects:{
      1:{
        id: 1,
        name: "Yolanda's"
        state: "CA",
        city: "napa",
        picture_ids: [3,4,5,6]
      }
      2:{
        id: 2,
        name: "DownTownSF"
        state: "CA",
        city: "San Francisco",
        picture_ids: [15,16,17,18,20]
      }
    }
  }
  errors: {
    login: ["Incorrect username/password combination"],
    pictureForm: ["At least choose one tag"],
  },
  session: {
    currentUser: {
      id: 17,
      username: "Leo Smith"
      email: "hwwk@hotmail.com",
      image_url: "https://www.pixabay.com/photo/kxksksk.jpg"
    }
  }
}
```