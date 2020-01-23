```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "nani_means_what",
        email: "amanda@hugnkiss.com"
      },
      2: {
        id: 4,
        username: "inconceivable",
        email: "princess@bride.net"
      },
      3: {
        id: 20,
        username: "chewchoochu",
        email: "thomas@aol.com"
      },
      4: {
        id: 69,
        username: "enigmaticP3nGu1nz",
        email: "happyfeet@shinee.io"
      }
    },

    artists: {
      1: {
        id: 1,
        name: "Kazukii"
      },
      9: {
        id: 9,
        name: "Kisnou"
      },
      10: {
        id: 10,
        name: "Andy Leech"
      }
    },

    albums: {
      20: {
        id: 20,
        name: "Need",
        yr: 2017,
        single: true,
        artist_id: 1
      },
      22: {
        id: 22,
        name: "Glow to Last",
        yr: 2018,
        single: false,
        artist_id: 9
      }
      31: {
        id: 31,
        name: "Thinking of You",
        yr: 2017,
        single: true,
        artist_id: 10
      }
    },

    tracks: {
      43: {
        id: 43,
        name: "Need",
        album_id: 20,
        artist_id: 1
      },
      47: {
        id: 47,
        name: "Glow to Last",
        album_id: 22,
        artist_id: 9
      },
      59: {
        id: 59,
        name: "Thinking of You",
        album_id: 31,
        artist_id: 10
      }
    },

    genres: {
      -empty for now-
    },

    comments: {
      -empty for now-
    }
  },

  ui: {
    -empty for now-
  },

  errors: {
    -empty for now-
  }
}
```