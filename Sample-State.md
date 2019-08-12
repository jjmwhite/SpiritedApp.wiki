```
{
  entities: {
    users: {
      3: {
        id: 3,
        first_name: 'Scottie'
        email: 'scotsman123@gmail.co.uk'
        shelvedBottles: [5, 6, 11]
      }
      4: {
        id: 4,
        first_name: 'Sarah'
        email: 'iloveislays@yahoo.com'
        shelvedBottles: [2, 3]
      }
    },

    bottles: {
      1: {
        id: 1,
        name: 'Lagavulin 16',
        description: 'Smokey and rich, with a slightly oily texture, the 16yr is the celebrated signature expression from Lagavulin Distillery.'
        distilleryId: 4, 
        age: 16,
        price: 69.99
        releaseYear: null,
        avgRating: 4,
        photoUrl: 'sample.aws.s3.here'
      }
      2: {
        id: 2,
        name: 'Macallan 12'
        description: 'Bright caramel, fig and vanilla notes. The Macallan's flagship whisky is justly famous and a perfect introduction for new scotch drinkers.'
        distilleryId: 5,
        age: 12,
        price: 58.99
        releaseYear: null,
        avgRating: 3,
        photoUrl: 'sample.aws.s3.here'
      }
      3: {
        id: 3,
        name: 'Laphroig 28'
        description: 'Peat and chewy dark fruits characterize the 2018 edition of Laphaoig's annual limited release, praised as their best yet in the series.'
        distilleryId: 3,
        age: 28,
        price: 650.00,
        releaseYear: 2018,
        avgRating: 5,
        photoUrl: 'sample.aws.s3.here'
      }
    },

    distilleries: {
      4: {
        id: 4,
        name: 'Lagavulin',
        regionId: 2,
        description: 'Founded in 1816, Lagavulin is known for it\'s remarkably smooth Islay malts, thanks to a slow distillation process and long barrel rest times.',
        photoUrl: 'sample.aws.s3.here'
      }
      5: {
        id: 5
        name: 'Macallan'
        regionId: 1
        description: 'One of the most popular Scotch distilleries in the world, famed for maturing their signature line of whiskies in sherry casks.',
        photoUrl: 'sample.aws.s3.here'
      }
    },

    regions: {
      1: {
        id: 1,
        name: Speyside,
        distilleryIds: [5, 6]
      }
      2: {
        id: 2,
        name: Islay,
        distilleryIds: [2, 3, 4]
      }
    },

    ratings: {
      1: {
        user_id: 1,
        bottle_id: 4,
        rating: 5,
        review: 'One of my favorite whiskeys! Bold and smokey and incredibly smooth.'
      }
      2: {
        user_id: 6,
        bottle_id: 2,
        rating: 3,
        review: 'A scotch cabinet staple -- I keep it around for visitors so I don't have to share the *really* good stuff.'
      }
    }
  },

  ui: {
    sessionModal: true/false,
    search: { 
      1: {id: 1, name: 'Lagavulin 16'}, 
      3: {id: 3, name: 'Laphroaig 10'} 
    }
  },

  errors: {
    session: ['Invalid username or password'],
    bottles,
    ratings,
    search
  },

  session: {
    currentUserId: 17
  }
}
```