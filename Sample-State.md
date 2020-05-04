```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "roy",
        email: "roy@chillabit.com",
        profile: "active storage url"
      },
      2: {
        id: 2,
        username: "jenn",
        email: "jenn@chillabit.com",
        profile: "active storage url"
      },
      3: {
        id: 3
        username: "moss",
        email: "moss@chillabit.com",
        profile: "active storage url"
      },
      4: {
        id: 4,
        username: "harold",
        email: "harold@chillabit.com",
        profile: "active storage url"
      },
      5: {
        id: 5,
        username: "ocha",
        email: "ocha@chillabit.com",
        profile: "active storage url"
      },
      6: {
        id: 6,
        username: "cyberchase",
        email: "cyberchase@chillabit.com",
        profile: "active storage url"
      }
    },

    albums: {
      20: {
        id: 20,
        name: "love story",
        yr: 2017,
        single: false,
        artist_id: 1
      }
    },

    tracks: {
      1: {
        id: 1,
        name: "iridscnt",
        genre: "lofi",
        tags: ["chill", "lofi", "sleepy time"],
        desc: `19 new songs <3
          I have put every drop of my creativity and time into this project.
          Thx for listening I really appreciate you.

          Digital DL:
            ochamusic.bandcamp.com/releases
            
          Merch: teespring.com/stores/ochashop`,
        cover: "active storage url",
        trackUrls: ["active storage url"],
        album_id: 20,
        artist_id: 5
      },
      2: {
        id: 2,
        name: "patience",
        genre: "vaporwave",
        tags: ["win98", "aol", "good-bye"],
        desc: `back to the past`,
        cover: "active storage url",
        trackUrls: ["active storage url"],
        album_id: null,
        artist_id: 6
      },
    },

    genres: {
      -empty for now-
    },

    comments: {
      -empty for now-
    }
  },

  ui: {
    modal: null
  },

  errors: {
    -empty for now-
  }
}
```